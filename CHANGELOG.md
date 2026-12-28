# Changelog — ResumableUploadKit

Public summary for the showcase repository. The full changelog ships inside the commercial
archive.

## [1.0.0] — 2026-12-27

First public release. Verified on Codemagic `mac_mini_m2` (Apple M2) / Xcode 27.2 /
iOS Simulator with `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`: **301 tests, 0 failures, 0 Swift warnings, 0 errors**
(build `6b3145a8c0bb1338eccc7446`, commit `996e41e12396485a9128deff57f1c2cee81b2e17`,
≈ 234 s end-to-end, test suite 101.2 s).

### Highlights

- **`UploadCoordinator` (actor)** — lifecycle state machine (`queued`, `preflighting`,
  `uploading`, `paused`, `waitingForNetwork`, `verifying`, `retrying`, `completed`, `failed`,
  `cancelled`) with a strict transition table, global and per-task concurrency caps, priority
  queue, `pause` / `resume` / `cancel(abortRemote:)` / `retry` / `pauseAll` / `resumeAll` /
  `retryAllFailed`, `recoverFromStore()`, `snapshot()` and a throttled `snapshots()`
  `AsyncStream`, plus `diagnostics()`.
- **Stale-result (ABA) rejection** — every run bumps a monotonic `generation`; every part
  claim carries a fresh token; results that do not match both are dropped and counted.
- **Streaming I/O** — `FileChunkReader` reads any byte range through its own `FileHandle`;
  `PartChecksum` computes SHA-256 (CryptoKit), MD5 base64 (`Content-MD5`) and CRC-32 per
  part; streaming whole-file SHA-256 with progress; disk-space preflight with floor and
  safety margin.
- **Adaptive chunk sizer** — merges local policy with server `minPartSize` / `maxPartSize`,
  aligns, caps per network class (cellular / Wi-Fi / wired / offline), adapts by at most ×2
  up / ×0.5 down per confirmed sample; 0-byte, single-byte, exact-multiple and non-multiple
  layouts covered.
- **Crash-safe manifests** — dual-slot alternating writes, temp file → `fsync` → `rename` →
  directory `fsync`, SHA-256 envelope, torn-slot fallback, both-corrupt quarantine, in-flight
  normalisation, orphan cleanup; completed tasks delete their manifest by default.
- **Transport boundary** — `UploadTransport` protocol; `URLSessionUploadTransport` with
  foreground and background `URLSessionConfiguration.background(withIdentifier:)`
  (file-backed uploads + `reconnectBackgroundSession`) and a pluggable re-signer;
  `JSONUploadEndpoint`; pure `HTTPUploadResponseClassifier` and `RetryAfterParser`
  (delta-seconds and all three HTTP-date formats, clamped); `MockUploadTransport` with every
  fault-injection knob (offline, queued failures, checksum mismatch, pre-signed expiry,
  part/completion gates, simulated throughput, server limits).
- **Connectivity** — `ConnectivityMonitor` protocol, `NWPathConnectivityMonitor`,
  `MockConnectivityMonitor`; losing the path parks running tasks in `waitingForNetwork` and
  brings them back when it returns.
- **UIKit progress center (no SwiftUI)** — `UploadRowView`, `UploadProgressCell`,
  `UploadSummaryBannerView`, `UploadQueueViewController` (All / Active / Issues / Done
  filter, empty state, Pause all / Resume all / Retry failed, coordinator binding),
  `UploadCenterTheme`, English + Simplified Chinese strings. Dark Mode, Dynamic Type,
  multiline labels, RTL, VoiceOver.
- **Demo app** — `Examples/ResumableUploadDemo`, 9 Swift sources, own Xcode project
  (four screens, not compiled in CI).
- **Tests** — 14 files (13 test files + shared support), **301 XCTest cases**, including
  four `XCTMetric` benchmarks (Debug `-Onone` simulator build):
  chunk read + SHA-256 3.40 s; manifest persist + recover 340.0 ms; concurrent mock uploads
  72.0 ms; rate/ETA + throttled snapshot building 82.0 ms.
- **Docs** — English and Simplified Chinese README files, CHANGELOG, commercial licence.
