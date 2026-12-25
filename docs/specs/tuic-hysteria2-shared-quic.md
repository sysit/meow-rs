# TUIC / Hysteria2 shared QUIC plumbing (analysis)

Status: **analysis only — not implemented**. Based on `main` at `e8020e8e`
(after TUIC v5 was merged in `7e0f3215` and idle-connection reclamation in
`e8020e8e`).

The first TUIC review suggested sharing `DuplexStream`, `DriverSocket`, and
`seed_roots` with Hysteria2 as a follow-up PR. That follow-up has not landed;
both modules still carry independent copies. This note records the concrete
duplication so a downstream branch can consolidate it first and upstream it
once the shape is proven.

`crates/meow-proxy/src/tasked_duplex.rs` is a different abstraction (memory
duplex endpoint for VMess/VLESS record relays) and is not part of this work.

## Duplicated components

Line numbers are from the `main` commit above.

| Component | TUIC | Hysteria2 | Notes |
| --- | --- | --- | --- |
| `DuplexStream` | `tuic/tcp.rs:51-297` | `hysteria2/tcp.rs:20-201` | ~180 lines duplicated: channel bridge, read leftovers, 64 KiB write budget, 16 KiB chunks, `PollSender`/`PollSemaphore`, drop notify. TUIC adds `DuplexFin` (`tuic/tcp.rs:17-48`) and queued `Cmd::Shutdown`; Hysteria2 still shuts down via `AtomicBool` + notify. Error strings differ. |
| `DriverSocket` | `tuic/driver.rs:344-388` | `hysteria2/driver.rs:372-430` | Identical Raw socket / injected `PacketConnSocket` recv and send paths (~45 lines). |
| `ReadItem` | `tuic/driver.rs:105` | `hysteria2/driver.rs:92` | Also `trusttunnel/protocol/http3/driver.rs:182`. |
| `WriteChunk` | `tuic/driver.rs:213` | `hysteria2/driver.rs:295` | Also `trusttunnel/protocol/http3/driver.rs:202`. |
| `StreamState` core | `tuic/driver.rs:219` | `hysteria2/driver.rs:275` | Shared fields: outbound queue, capacity semaphore, connected reply, failure, shutdown flag, pending inbound/eof flags. Hysteria2 adds fast-open/response parsing; TUIC needs no response stripping. |
| `flush_pending` | `tuic/driver.rs:1572` | `hysteria2/driver.rs:1097` | Near-identical; also `trusttunnel/protocol/http3/driver.rs:897`. |
| `cleanup_streams` | `tuic/driver.rs:1602` | `hysteria2/driver.rs:1288` | Identical stream retirement and QUIC stream shutdown logic. |
| `pump_writes` | `tuic/driver.rs:1267` | `hysteria2/driver.rs:953` | Same core loop; Hysteria2 adds obfs/hop/ACK hooks, TUIC has uni-stream/Quiesce paths. TrustTunnel HTTP/3 has its own variant (`:801`). |
| `flush_send` | `tuic/driver.rs:1819` | `hysteria2/driver.rs:1312` | Same quiche-send-to-socket loop; Hysteria2 adds obfs/port-hopping/purge, both filter transient UDP send errors via `dialer::is_transient_udp_send_error`. TrustTunnel variant at `:1046`. |
| `mem_total` | `tuic/tls.rs:39` | `hysteria2/tls.rs:89` | Literally identical (`/proc/meminfo`, cached). |
| `Windows` / `resolve_windows` | `tuic/tls.rs:23` | `hysteria2/tls.rs:53` | Same constants (8/20/16/24/4 MiB) and RAM scaling (`MemTotal / 16`, clamped 4..=24 MiB). Hysteria2 supports configured `ReceiveWindows`; TUIC uses fixed defaults. |
| `seed_roots` | `tuic/tls.rs:58` | `hysteria2/tls.rs:260` | Same Mozilla roots + optional IP verify pin; Hysteria2 adds `extra_roots` and certificate pin handling. |
| `parse_ip_literal` | `tuic/client.rs:504` | `hysteria2/tls.rs:107` | Same bracketed-IPv6 stripping and IP parse. |
| `build_quiche_config` | `tuic/tls.rs:76` | `hysteria2/tls.rs:128` | Same TLS context, ALPN, flow-control windows, DATAGRAM queues, stream limits, congestion controller, PMTU discovery, early-data enable skeleton. Hysteria2 has pins/extra roots/configurable windows. |
| `remember` | `tuic/client.rs:428` | `hysteria2/client.rs:434` | Identical errno-preserving error accumulation. |
| `resolve_server_host` | `tuic/client.rs:408` | `hysteria2/client.rs:488` | Same `resolve_host_all` + errno-vs-resolve classification; TUIC adds `server_ip` override. |
| `dial_server_association` | `tuic/client.rs:605` | `hysteria2/client.rs:459` | Same `dial_udp_with_name_fallback` wrapper / error mapping; protocol label and `server_ip` differ. |
| `ServerTarget::parse` | `tuic/client.rs:27-73` | `hysteria2/client.rs:645-678` | Same host:port + bracketed IPv6 validation shape; error wording differs. |
| Pool scaffolding | `tuic/client.rs:83-400` | `hysteria2/client.rs:51-345` | Same `Slot` alias, generation bump/reset with deferred cleanup, slot scan, prepare-outside-lock, never-overwrite-live-handle. Protocol-specific bits: TUIC `SessionTicket` peer affinity/0-RTT; Hysteria2 idle-close retry/AckCoalesce/port-hop/fast-open. |
| Idle-close / teardown | `tuic/driver.rs:43-49,421-428,564-911` | `hysteria2/driver.rs:214-218,467-471,585-849` | `#1265` duplicated the same state machine: `is_idle`, `IDLE_TIMER_PARKED` (86400 s), `TEARDOWN_FLUSH_TIMEOUT` (200/100 ms), `closed.store` + `cmd_rx.close`, graceful `CONNECTION_CLOSE(idle)`, bounded flush, pool retry on idle close. |
| Adapter wrappers | `tuic_adapter.rs:277-341` | `hysteria2_adapter.rs:245-335` | `TuicConn` / `Hy2Conn` both wrap `std::sync::Mutex<Pin<Box<DuplexStream>>>` with the same `AsyncRead`/`AsyncWrite`/`ProxyConn` forwarding (~50 lines). |
| Error mapping | `tuic_adapter.rs:270` | `hysteria2_adapter.rs:238` | Same shape (`Error::Io` passthrough, everything else → `MeowError::Proxy` with protocol context). |
| Server addr / metadata target | `tuic_adapter.rs:184,254` | `hysteria2_adapter.rs:211,218` | Similar `format_server_addr`/`hy2_server_addr` and `target_from_metadata`, with different target types. |

Already shared and not candidates for this refactor: `dialer.rs`
`is_transient_udp_recv_error`/`send_error` and `PacketConnSocket`,
`meow_common::per_packet_payload_budget_error`, `PoisonOnIncomplete`,
`meow_transport::tls::mozilla_roots` / `distrust::verify_callback`, and
`crate::uot` (shared by TUIC UoT v2 and AnyTLS, not Hysteria2).

## Protocol-specific code to keep separate

- Hysteria2: Salamander obfs, port hopping, QUIC auth, ACK coalescing,
  HTTP/3 masquerade, `fast_open`, `auth.rs`, `udp.rs` `UdpMessage` framing.
- TUIC: RFC 5705 exporter auth, TUIC frames and UDP fragment reassembly,
  three UDP relay modes (`native` DATAGRAM, `quic` uni streams, and
  `udp-over-stream` UoT v2), `SessionTicket` peer affinity / 0-RTT, scoped
  Quiesce barriers, `TuicUotPacketConn` / `UotControls`.
- TrustTunnel HTTP/3 has its own `StreamState`/`pump_writes`/`flush_send`
  variant; it is a third consumer for the generic pump helpers, not for the
  TUIC/Hysteria2-specific driver state.

## Suggested follow-up shape

Place shared pieces in an internal module under `crates/meow-proxy/src/`
(for example `quic_common/` or `quiche_common/`). Do not create a new crate
just for this.

Suggested order:

1. `DuplexStream` (reviewer-requested; keep protocol shutdown command behind
   a generic/trait or unify on a shared `Cmd` superset; make sure TUIC's
   `DuplexFin`/quiesce semantics survive).
2. `DriverSocket` plus `flush_pending`/`cleanup_streams` and the common
   `StreamState`/`WriteChunk`/`ReadItem` types.
3. TLS utilities: `mem_total`, `Windows`/`resolve_windows` with optional
   configured windows, `seed_roots` with optional extra roots, and
   `parse_ip_literal`; only then consider a parameterized
   `build_quiche_config`.
4. Client helpers: `remember`, `resolve_server_host`/`ServerTarget::parse`
   (address/error helpers) and `dial_server_association` with protocol label.
5. `pump_writes`/`flush_send` generic loop over protocol hooks; evaluate
   TrustTunnel HTTP/3 as a third consumer before committing to a trait shape.
6. Idle-close/teardown scaffolding and adapter `Mutex<Pin<Box<DuplexStream>>>`
   wrapper last; keep the full driver event loops separate.

Validation for any consolidation: TUIC `tuic` feature tests
(`cargo test -p meow-proxy --no-default-features --features tuic --lib --test
tuic_zero_rtt_rejection`), Hysteria2 tests, `--all-features` clippy, and the
real `sing-box` TUIC E2E suite; keep the `minimal` feature tree free of
`quiche`.
