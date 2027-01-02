![ResumableUploadKit](assets/gumroad-cover-1280x720.png)

# ResumableUploadKit

**Large uploads that survive the network — and the app being killed.**

Every app that lets a user push more than a thumbnail upwards meets the same failures. A
2 GB scan drops at 87 % over hospital Wi-Fi. A video upload is interrupted by a phone call
and restarts from zero. A late callback from the old session lands after the user already
pressed Pause and flips the row back to "complete". The app is killed in the background with
three parts in flight and comes back with a manifest that says all of them succeeded. A
pre-signed URL expires mid-upload and every remaining part fails with 403.

`ResumableUploadKit` is the layer that gets those right, once: an actor-isolated coordinator
with generation and attempt tokens that reject stale async results, streaming `FileHandle`
part reads that never load a whole file into memory, per-part and whole-file SHA-256 (plus
optional MD5 for `Content-MD5` and CRC-32), an adaptive chunk sizer bounded by the server's
limits, a dual-slot crash-safe manifest store, a real `URLSession` transport (foreground and
background) next to a 100 % reproducible mock, a connectivity monitor that is only ever a
hint, a throttled snapshot stream — and the pure-UIKit progress center that renders it all.

Pure Swift · UIKit · iOS 15+ · Foundation + CryptoKit + Network only · no third-party
dependencies · no SwiftUI · Swift strict-concurrency clean, warnings as errors

**[English](README.md) · [中文](README_ZH.md)**

---

## Demo — see it run first

The download ships **`Examples/ResumableUploadDemo`**, a complete UIKit demo app with its own
Xcode project (`ResumableUploadDemo.xcodeproj`, 9 Swift sources, no storyboard), powered by
the in-memory mock transport — no server, no network, no API key:

- a live **queue overview** bound to the real coordinator: banner, filters, self-sizing
  rows, row buttons and bulk actions;
- a **chunk visualizer** driven by `AdaptiveChunkSizer`: move throughput or network class
  and watch the part layout redraw within the policy and server bounds;
- a **fault injector** for offline, 429 `Retry-After`, HTTP 503, checksum mismatch, expired
  pre-signed URLs and held callbacks that arrive after the fact;
- a **settings** screen with language, appearance and a Dynamic Type preview.

Open `Examples/ResumableUploadDemo/ResumableUploadDemo.xcodeproj` in Xcode, pick an iPhone
simulator, press Run.

> **Honest note.** The demo project ships as source; it is **not** compiled by the CI run —
> the 301 tests and the benchmarks below cover the Swift package, executed on the iOS
> Simulator. `assets/04-ui-mockup.png` is a labelled component-spec **illustration**, not a
> simulator screenshot.

## Why it is not a loop around `URLSession.uploadTask`

A single `uploadTask` is enough for one small file on a stable network. The hard part of a
resumable upload is not the request; it is **recovery**: knowing which parts the server
actually has, which callback still belongs to the current run, and what the manifest on disk
may truthfully claim after a crash.

| Naive upload loop | ResumableUploadKit |
|---|---|
| A late part callback from before Pause/Resume overwrites the new attempt | Every run bumps a monotonic `generation`; every part claim carries a fresh token. Results that do not match both are dropped and counted (`staleResultCount`) |
| A 4 GB file is read once into `Data` to hash it | `FileChunkReader` streams with `FileHandle` in bounded buffers; parts are read by offset at upload time |
| App killed mid-upload → a manifest that says "all uploaded" or "start over" | Dual-slot manifests with SHA-256 envelopes: temp file → `fsync` → `rename`; the newest valid slot wins, a torn slot falls back to its twin, both corrupt → quarantined, never trusted |
| Restart re-uploads everything | `fetchServerParts` reconciles on resume: confirmed parts keep their ETag, locally-"uploaded" parts the server lost go back to pending |
| Expired pre-signed URL → 403 on every remaining part | 403/404/410 on a part is classified as `presignedURLExpired`; the coordinator asks the endpoint to re-sign, persists the new URL and retries — bounded per part attempt, not counted against the retry budget |
| `Retry-After: Wed, 21 Oct 2015 07:28:00 GMT` unhandled → hot retry loop | Delta-seconds and all three HTTP-date formats parsed, clamped to `maxRetryAfter`; backoff is exponential with jitter |
| Two completion paths race and the server receives `complete` twice | Completion is single-flight per task; confirmed parts are always sent ascending, whatever order they finished in |
| 30 state updates a second redraw the whole list | Snapshots are forced on state changes and throttled on progress; subscribers get newest-first buffering on an `AsyncStream` |
| 0-byte and single-part files fall off the edges | 0 B → zero parts → `completeUpload` with an empty list; 1 B → one part; exact multiples → no trailing empty part |

## What is inside

**Core.** `UploadState` (`queued`, `preflighting`, `uploading`, `paused`, `waitingForNetwork`,
`verifying`, `retrying`, `completed`, `failed`, `cancelled`) with a strict
`canTransition(from:to:)` table, `UploadDescriptor`, `UploadPartState` (`pending` /
`inFlight` / `uploaded` / `failed` with ETag, checksum, attempts), `PartChecksum`
(`sha256Hex`, `md5Base64`, `crc32`), `UploadTaskModel`, `UploadConfiguration` (every value
clamped at construction) and typed errors with retryability flags.

**Streaming I/O.** `FileChunkReader` reads any byte range by offset from its own `FileHandle`
(never a whole-file buffer), computes per-part `PartChecksum` (SHA-256 via CryptoKit, MD5
for `Content-MD5`, CRC-32 in a table loop) and a streaming whole-file SHA-256 with progress.
`DiskSpaceProvider` + `MockDiskSpaceProvider` preflight
`max(minimumFreeDiskBytes, fileSize + safetyMargin)`.

**Adaptive chunk sizer.** `AdaptiveChunkSizer` merges the local policy bounds with the
server's `minPartSize` / `maxPartSize` (floor = max of both minima; ceiling lowered by the
server maximum — if the server maximum sits below the floor the floor wins), aligns to a
granularity, caps per network class (cellular 2 MB, Wi-Fi 4 MB, wired 8 MB, offline 256 KB)
and moves towards `throughput × targetPartDuration` by at most ×2 up / ×0.5 down per
confirmed sample. A session's part layout is fixed once initiated; adapted sizes are used
for new sessions.

**Crash-safe persistence.** `FileUploadStore` writes each manifest twice (slots 0 and 1,
alternating sequence numbers) through a temp file, `fsync`, POSIX `rename` and a directory
`fsync`. Every envelope carries the SHA-256 of its payload. On load: highest valid sequence
wins, an invalid sibling is removed and counted (`repairedSlots`), both corrupt → renamed
`.manifest.corrupt.*` and reported in `quarantinedTaskIDs`, in-flight parts come back as
pending, confirmed parts keep their ETag. `cleanupOrphans(olderThan:)` removes stale
temp/corrupt files and manifests of terminal tasks. Completed tasks delete their manifest by
default.

**Transport boundary.** `UploadTransport` protocol: `initiateUpload`, `uploadPart`,
`completeUpload`, `abortUpload`, `fetchServerParts`, `refreshPresignedURL`.

- `URLSessionUploadTransport` — real networking. `JSONUploadEndpoint` maps to
  `POST {base}/uploads`, `PUT partURL`, `POST …/complete`, `DELETE …/uploads/{id}`,
  `GET …/parts`; headers include `Content-MD5`, `x-checksum-sha256`, `x-checksum-crc32`,
  `x-part-index`, `x-part-offset`, `x-total-bytes`, `x-attempt-id`. Supports a background
  `URLSessionConfiguration.background(withIdentifier:)` (file-backed uploads) with
  `reconnectBackgroundSession(identifier:delegate:delegateQueue:)` for relaunch, a pluggable
  `represigner`, and classifies `408/429/500/502/503/504`, `Retry-After` (seconds or
  HTTP-date), `401/403` and expired-URL `403/404/410` through the pure, unit-tested
  `HTTPUploadResponseClassifier`.
- `MockUploadTransport` — a deterministic in-memory server for tests and the demo: injected
  offline, queued per-operation failures, checksum mismatches, permanent or one-shot
  pre-signed expiry with refresh, gates that hold a part or completion callback (optionally
  after the part already landed on the server) to reproduce lost/late callbacks, optional
  simulated throughput, server min/max part sizes; rich call counters and recorded requests.

**Connectivity.** `ConnectivityMonitor` protocol (`currentStatus()`, `updates()` stream,
`networkClass`): `NWPathConnectivityMonitor` (path-level hint only — every request keeps its
own backoff) and `MockConnectivityMonitor` for deterministic tests. Losing the path parks
running tasks in `waitingForNetwork`, and restores them to the queue when it returns; queued
tasks do not start while offline.

**Scheduler core — `UploadCoordinator` (actor).** Global `maxConcurrentTasks`, per-task
`maxConcurrentPartsPerTask`, a priority queue (priority → enqueue time → id), `enqueue`,
`recoverFromStore`, `pause`, `resume`, `cancel(id:abortRemote:)`, `retry`, `pauseAll`,
`resumeAll`, `retryAllFailed`, `setPriority(_:for:)`, `remove`, `snapshot()`, `snapshots()`
(`AsyncStream<UploadCenterSnapshot>`, newest-8 buffering) and `diagnostics()`. Every `await`
is re-validated against the generation and the part token; in-flight parts are reverted to
pending on pause/cancel/offline; retries use jittered exponential backoff with the server's
`Retry-After` taking precedence; rate and ETA come from an EMA estimator
(`ProgressRateEstimator`), snapshots from `SnapshotThrottle`.

**UIKit progress center, no SwiftUI.** All `@MainActor`, Dark Mode through dynamic
light/dark colour pairs, Dynamic Type with `adjustsFontForContentSizeCategory`, multiline
labels (no hard-coded truncation heights), RTL and VoiceOver labels/identifiers:

- **`UploadRowView`** — title, state badge, `sent / total · x of y parts`, progress bar,
  rate / ETA (`1.4 MB/s · 1:35 left`), error or `sha256 …` detail, and the
  Pause / Resume / Retry / Cancel buttons that apply (≥ 44 pt tall; stacked vertically at
  accessibility text sizes). Every button is wired through a closure; the row never talks to
  the coordinator.
- **`UploadProgressCell`** — self-sizing `UITableViewCell` hosting a row, clears its
  closures on reuse.
- **`UploadSummaryBannerView`** — total progress, "N active, N retrying, N failed", and the
  offline strip.
- **`UploadQueueViewController`** — banner, four-way segmented filter (All / Active / Issues
  / Done), `UITableView` with automatic row height, empty state and Pause all / Resume all /
  Retry failed. `init(coordinator:strings:)` binds to `snapshots()`; `init(snapshot:strings:)`
  renders a static snapshot. `UploadStrings.english` and `.simplifiedChinese` ship in the
  box; `UploadFormat` formats bytes, rates and durations.

**Demo, tests, benchmarks.** `Examples/ResumableUploadDemo` is a complete UIKit demo with
its own Xcode project generated by `tool/make_demo_project.py` (9 Swift sources, no
storyboard): Queue overview, Chunk visualizer, Fault injector, Settings & theme. The XCTest
suite (14 files — 13 test files + shared support — 301 test cases) covers the transition
table, checksum vectors (SHA-256 / MD5 / CRC-32), streaming reads for 0 B…300 KB, adaptive
sizing and layout edges, `Retry-After` parsing and clamping, HTTP and `URLError`
classification, the mock transport contract, dual-slot persistence, torn-slot repair,
tampered payload detection, quarantine, orphan cleanup, coordinator happy paths, preflight
failures, pause/resume/cancel/retry races, ABA rejection, single-flight completion,
out-of-order parts, concurrency caps, priority ordering, connectivity transitions, crash
recovery from manifests, snapshot semantics, every UIKit component (Dynamic Type, dark mode,
RTL, VoiceOver), and four `XCTMetric` benchmarks.

![Architecture and recovery path](assets/02-architecture.png)

*`assets/02-architecture.png` — coordinator, boundaries and the recovery path after Pause, a
dropped connection or the app being killed.*

![Progress center — component spec illustration](assets/04-ui-mockup.png)

*`assets/04-ui-mockup.png` — labelled component-spec illustration, not a simulator
screenshot.*

## Quick start

```swift
import ResumableUploadKit

// 1. Where the files are and what your server speaks.
let endpoint = JSONUploadEndpoint(baseURL: URL(string: "https://api.example.com/v1")!)
let transport = URLSessionUploadTransport(endpoint: endpoint)

// 2. One coordinator for the app.
let store = try FileUploadStore(directoryURL: try FileUploadStore.defaultDirectory())
let coordinator = UploadCoordinator(
    configuration: UploadConfiguration(maxConcurrentTasks: 3, maxConcurrentPartsPerTask: 2),
    transport: transport,
    store: store,
    connectivity: NWPathConnectivityMonitor()
)
// Bring back anything that was queued, paused or in flight when the app last ended.
let recovered = await coordinator.recoverFromStore()

// 3. Enqueue a file. The size is read from disk; expectedSHA256 is optional.
let descriptor = UploadDescriptor(sourceURL: videoURL, contentType: "video/mp4")
let id = await coordinator.enqueue(descriptor)

// 4. Drop in the progress center.
let center = UploadQueueViewController(coordinator: coordinator)
```

### Driving it without any network

```swift
let transport = MockUploadTransport()
let connectivity = MockConnectivityMonitor(status: .satisfied, networkClass: .wifi)
let coordinator = UploadCoordinator(configuration: .testing(), transport: transport, connectivity: connectivity)

let id = await coordinator.enqueue(UploadDescriptor(sourceURL: fileURL, totalBytes: Int64(size)))

transport.holdNextPartUploads(part: 1, count: 1, landOnServer: true) // lose a callback after it landed
transport.expireNextPartUploads(1)                                     // force the re-sign path
transport.setChecksumFailures(part: 2, count: 1)                      // server rejects the first digest
transport.failNext(1, with: .rateLimited(retryAfter: 2), on: .uploadPart)

await coordinator.pause(id)      // in-flight parts go back to pending, late results are dropped
await coordinator.resume(id)     // fetchServerParts reconciles what really landed on the server
await coordinator.retry(id)      // or retryAllFailed()
```

## Verified on Codemagic M2 / Xcode 27.2

Compiled and tested on Codemagic `mac_mini_m2` (Apple M2) with Xcode 27.2 on the iOS
Simulator, under `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`:

- **Executed 301 tests, 0 failures** — 0 Swift warnings, 0 errors.
- Build `6b3145a8c0bb1338eccc7446` (commit `996e41e12396485a9128deff57f1c2cee81b2e17`),
  2026-12-27 17:06:57 → 17:10:51 UTC (≈ 234 s end-to-end; test suite 101.2 s, 104.7 s wall).
- `XCTMetric` benchmarks measured in that same run (5 iterations each, raw values in the
  archive's `marketing/metrics.json`):

| Benchmark | Workload | Mean (RSD) | 5 raw iterations | Peak memory |
|---|---|---|---|---|
| Chunk read + SHA-256 | 16 × 256 KiB parts (SHA-256 + MD5 + CRC-32) + whole-file SHA-256 stream | **3.40 s** (42.1%) | 3.642 s / 2.061 s / 4.945 s / 4.895 s / 1.457 s | 40.5 MB |
| Manifest persist + recover | 10 × dual-slot fsync save → load-all of a 64-part manifest | **340.0 ms** (61.8%) | 393.3 ms / 99.1 ms / 587.5 ms / 528.6 ms / 90.2 ms | 28.7 MB |
| Concurrent mock uploads | 4 tasks × 8 parts through the coordinator (4 tasks, 2 parts each) | **72.0 ms** (44.4%) | 42.1 ms / 67.3 ms / 100.0 ms / 33.5 ms / 115.2 ms | 27.1 MB |
| Rate / ETA + throttle | 600 ticks × 24 tasks, 50 ms snapshot throttle | **82.0 ms** (142.1%) | 313.5 ms / 45.6 ms / 22.7 ms / 10.7 ms / 16.9 ms | 28.7 MB |

Measured on a Debug (`-Onone`) simulator build, so these are conservative — the CRC-32 table
loop in particular runs roughly an order of magnitude faster in Release. The 27–40 MB
peak-memory rows are the XCTest runner's baseline process footprint, not the kit's working
set: the streaming reader's buffer is bounded by `hashBufferSize` (512 KB default) regardless
of file size. Run-to-run variance is dominated by the first-iteration simulator warm-up,
which is why the raw iterations are listed next to the mean.

![Measured, not estimated](assets/03-benchmarks.png)

## Honest boundaries

- **The real transport is compile-verified, not integration-tested against a live server.**
  `URLSessionUploadTransport`, `JSONUploadEndpoint`, `HTTPUploadResponseClassifier` and the
  background-session reconnect factory compile under strict concurrency with warnings as
  errors, and every decision they delegate to (status classification, `Retry-After`, expiry,
  backoff, reconciliation) is unit-tested on the mock path — but the `URLSession` path itself,
  including background relaunch events, is not exercised end-to-end in CI. Treat the
  request/response DTO shapes as the contract to match on your backend.
- **The demo project is not compiled in CI.** `Examples/ResumableUploadDemo` has its own
  generated `.xcodeproj` for you to run locally; only the Swift package, its tests and the
  benchmark suite were compiled and executed on Codemagic.
- **Adaptive sizing fixes a session's layout once initiated.** The server binds part count
  and size to the upload session; `AdaptiveChunkSizer` adapts the part size for new sessions.
- **Server limits win in one documented direction.** If a server advertises `maxPartSize`
  below the combined floor, the floor is used.
- **Manifests are written by one process** and contain the upload ID and session URL
  (inside your app container; completed or cancelled tasks delete theirs by default).
- **The source file is expected to stay put between enqueue and completion**; preflight
  checks existence, exact size and (when enabled) the whole-file SHA-256.
- **Benchmarks are Debug simulator numbers** from the CI machine, not device numbers.

## Verified Tests & Fixed-Bug Log

- **Test suite — 301 XCTest cases: 301 passed, 0 skipped, 0 failing.** Codemagic `mac_mini_m2`, Xcode 27.2, iOS Simulator, build `6b3145a8c0bb1338eccc7446` (commit `996e41e`), strict concurrency + warnings as errors — 0 Swift warnings.
- **Real bugs found after the suite was green: 4** — diagnostics · retry · concurrency.
- **From the bug log (quoted from the audit record):**

> completionCallCount only incremented after the retry loop returned, so diagnostics read 0 while an upload was in flight; isRetryable silently missed .httpStatus; the queue controller never pushed its first snapshot into the summary banner.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 2,133 tests and 45 real bugs across the ten Swift/UIKit kits (December 2026 audit).

## Known Limitations / Out of Scope

- **Kit-specific technical boundaries are listed under Honest boundaries above** (the real transport is compile-verified but not integration-tested against a live server, demo not compiled in CI, adaptive sizing fixed per session, server limits, single-process manifests, source file must stay put, Debug simulator benchmarks).
- **This repository is the showcase, not the product.** It contains README, licence, diagrams and screenshots; the full Swift package source, the 301-test XCTest suite and `Examples/ResumableUploadDemo` ship in the paid ZIP. No `.swift` files live here.
- **Stack:** pure Swift / UIKit, iOS 15+, Swift 5.9+; Foundation + CryptoKit + Network only — no SwiftUI, no third-party dependencies.
- **No upload backend is included:** you provide a server that matches the `UploadTransport` / `JSONUploadEndpoint` contract (initiate, upload part, complete, abort, fetch parts, re-sign), with the matching headers and status responses.
- **Simulator numbers only:** every test and `XCTMetric` figure was produced on the iOS Simulator (Debug `-Onone` build on the CI machine), not on a physical device.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the full Swift package source, the 301-test XCTest suite, `Examples/ResumableUploadDemo` (9 Swift sources, its own Xcode project), the English + Chinese README, `CHANGELOG.md` and the commercial licence. This repository shows the architecture, screenshots and benchmark tables — there is no source code here.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the source in an unlimited number of apps you build or build for clients, modify it and ship compiled apps closed source. Reselling or redistributing the source is not allowed. Full terms: `LICENSE.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Swift/UIKit kits for **$19.90** in the [Swift/UIKit 10-in-1 Bundle](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit-bundle) (vs $29.00 individually · save $9.10 / 31% · 2,133 tests: 2,130 passed, 3 skipped, 0 failures, 0 warnings · 30-day refund).

## Get it

Full source, the test suite, the demo app and the English + Chinese documentation are on
Gumroad — one-time purchase, commercial licence, 30-day refund:

**[ResumableUploadKit for iOS — Resumable Background Upload Engine + UIKit Progress Center](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit)** — **$2.90**

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every
number measured by `XCTMetric` on real Apple tooling; `$2.90` each on Gumroad, the first
three also on Codester at `$15`:

| Kit | What it is | Buy |
|---|---|---|
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **ResumableUploadKit** *(this kit)* | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).

## Licence

Commercial licence, one-time purchase. See [`LICENSE.md`](LICENSE.md). Not open source;
redistribution of the source is not permitted.
