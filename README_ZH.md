![ResumableUploadKit](assets/gumroad-cover-1280x720.png)

# ResumableUploadKit

**经得起断网——也经得起 App 被杀掉——的大文件上传引擎。**

只要 App 让用户上传超过一张缩略图的东西，就会遇到同样的问题：2 GB 的医疗影像在 Wi-Fi 传了 87% 时掉线；视频上传被来电打断后从零开始；旧会话的晚到回调在用户按下暂停之后才回来，把那一行又改成了“已完成”；App 在后台被杀时还有三个分片在途，重启后清单却写着它们全都成功；预签名 URL 在上传中途过期，剩下每个分片都 403。

`ResumableUploadKit` 把这些一次做对：actor 隔离的协调器用 `generation` 与分片令牌拒绝陈旧的异步结果；基于 `FileHandle` 的流式分片读取绝不把整个大文件载入内存；分片级与整文件 SHA-256（外加可选的 `Content-MD5` 与 CRC-32）；受服务器上下限约束的自适应分片策略；双槽位、防撕裂的崩溃恢复清单；真实的前台/后台 `URLSession` 传输层旁边配一个 100% 可复现的 Mock；只当提示用的网络监听；限频的快照流——以及把它们全部呈现出来的纯 UIKit 进度中心。

纯 Swift · UIKit · iOS 15+ · 仅 Foundation + CryptoKit + Network · 零第三方依赖 · 零 SwiftUI · 严格并发 + 警告即错误全绿

**[English](README.md) · [中文](README_ZH.md)**

---

## 演示 —— 先跑一遍

购买后压缩包里带 **`Examples/ResumableUploadDemo`**：完整的 UIKit 演示 App，自带 Xcode 工程（`ResumableUploadDemo.xcodeproj`，9 个 Swift 源文件，无 storyboard），由内存 Mock 传输层驱动——不需要服务器、不需要网络、不需要 API Key：

- 绑定真实协调器的**队列总览**：横幅、筛选、自适应行高列表、行内按钮与批量操作；
- 由 `AdaptiveChunkSizer` 驱动的**分片可视化**：拖动吞吐或切换网络类型，看分片布局在策略与服务器边界内重绘；
- **故障注入器**：断网、429 `Retry-After`、HTTP 503、校验和不匹配、预签名 URL 过期，以及卡住后晚到的回调；
- **设置页**：语言、外观与 Dynamic Type 预览。

用 Xcode 打开 `Examples/ResumableUploadDemo/ResumableUploadDemo.xcodeproj`，选一台 iPhone 模拟器，点 Run。

> **诚实说明。** 演示工程随源码提供，**没有**在 CI 中编译——下面的 301 个测试与基准针对 Swift 包，在 iOS 模拟器上执行。`assets/04-ui-mockup.png` 是明确标注的组件规范**示意图**，不是模拟器截图。

## 为什么它不是一个包着 `URLSession.uploadTask` 的循环

一个 `uploadTask` 足以应付稳定网络上的单个小文件。断点续传真正难的不是请求，而是**恢复**：搞清楚服务器上到底有哪些分片、哪个回调还属于当前这一轮、崩溃之后磁盘上的清单有资格声称什么。

| 朴素上传循环 | ResumableUploadKit |
|---|---|
| 暂停/继续之前发出的晚到分片回调覆盖新的一轮 | 每一轮都递增单调的 `generation`，每次认领分片都带新令牌；两者对不上的结果一律丢弃并计数（`staleResultCount`） |
| 为了算哈希把 4 GB 文件整个读进 `Data` | `FileChunkReader` 用 `FileHandle` + 有界缓冲区流式读取；分片在上传时按 offset 现读 |
| App 中途被杀 → 清单要么说“全都传完了”要么“从头再来” | 双槽位清单 + SHA-256 信封：临时文件 → `fsync` → `rename`；序号最高且校验通过的槽位胜出，撕裂的槽位回退到孪生槽，两个都坏 → 隔离，绝不采信 |
| 重启后全部重传 | 恢复时 `fetchServerParts` 对账：已确认分片保留 ETag，本地写着“已传”但服务器上没有的分片退回待传 |
| 预签名 URL 过期 → 剩下分片全部 403 | 分片上的 403/404/410 归类为 `presignedURLExpired`，协调器请求重新签发、持久化新 URL 并立即重试——每个分片尝试有上限，且不占用重试预算 |
| 不处理 `Retry-After: Wed, 21 Oct 2015 07:28:00 GMT` → 热重试 | 秒数与三种 HTTP-date 格式全解析并夹紧到 `maxRetryAfter`；退避是指数级 + jitter |
| 两条完成路径竞争，服务器收到两次 `complete` | 完成调用按任务单飞；已确认分片无论完成顺序如何，始终按序号升序提交 |
| 一秒 30 次状态更新导致整表重绘 | 状态变化强制发布、进度更新限频；订阅者拿到带最新优先缓冲的 `AsyncStream` |
| 0 字节与单分片文件掉进边角 | 0 B → 0 个分片 → `completeUpload` 传空列表；1 B → 1 个分片；恰好整除 → 不产生尾部空分片 |

## 内含功能

**核心。** 带严格 `canTransition(from:to:)` 迁移表的 `UploadState`（`queued`、`preflighting`、`uploading`、`paused`、`waitingForNetwork`、`verifying`、`retrying`、`completed`、`failed`、`cancelled`）、`UploadDescriptor`、`UploadPartState`（`pending` / `inFlight` / `uploaded` / `failed`，带 ETag、校验和、尝试次数）、`PartChecksum`（`sha256Hex`、`md5Base64`、`crc32`）、`UploadTaskModel`、构造时逐项夹紧的 `UploadConfiguration`，以及带可重试标志的类型化错误。

**流式 I/O。** `FileChunkReader` 每次读取都用自己的 `FileHandle` 按 offset 读任意字节范围（绝不整包载入），计算分片 `PartChecksum`（CryptoKit SHA-256、用于 `Content-MD5` 的 MD5、查表法 CRC-32）以及带进度回调的整文件流式 SHA-256。`DiskSpaceProvider` + `MockDiskSpaceProvider` 预检 `max(minimumFreeDiskBytes, fileSize + safetyMargin)`。

**自适应分片。** `AdaptiveChunkSizer` 合并本地策略边界与服务器的 `minPartSize` / `maxPartSize`（下限取两者最大；上限被服务器最大值压低——若服务器最大值低于下限则下限胜出），按粒度对齐，按网络类型封顶（蜂窝 2 MB、Wi-Fi 4 MB、有线 8 MB、离线 256 KB），每收到一个已确认样本最多放大 ×2 / 缩小 ×0.5，向 `吞吐 × targetPartDuration` 平滑靠拢。会话一旦发起，分片布局即固定；适应后的尺寸用于新会话。

**防崩溃持久化。** `FileUploadStore` 对每个任务写两份清单（槽位 0/1 交替，序号递增）：临时文件 → `fsync` → POSIX `rename` → 目录 `fsync`。每个信封携带 payload 的 SHA-256。加载时：序号最高且有效者胜出，同任务另一个坏槽位被删除并计入 `repairedSlots`，两个都坏 → 改名为 `.manifest.corrupt.*` 并列入 `quarantinedTaskIDs`；在途分片恢复为待传，已确认分片保留 ETag。`cleanupOrphans(olderThan:)` 清理过期临时/隔离文件与终态任务的清单。已完成任务默认删除清单。

**传输层抽象。** `UploadTransport` 协议：`initiateUpload`、`uploadPart`、`completeUpload`、`abortUpload`、`fetchServerParts`、`refreshPresignedURL`。

- `URLSessionUploadTransport`——真实网络实现。`JSONUploadEndpoint` 映射 `POST {base}/uploads`、`PUT partURL`、`POST …/complete`、`DELETE …/uploads/{id}`、`GET …/parts`；请求头含 `Content-MD5`、`x-checksum-sha256`、`x-checksum-crc32`、`x-part-index`、`x-part-offset`、`x-total-bytes`、`x-attempt-id`。支持后台 `URLSessionConfiguration.background(withIdentifier:)`（文件上传）与重启后的 `reconnectBackgroundSession(identifier:delegate:delegateQueue:)`、可插拔 `represigner`，并通过纯函数 `HTTPUploadResponseClassifier` 归类 `408/429/500/502/503/504`、`Retry-After`（秒或 HTTP-date）、`401/403` 以及过期 URL 的 `403/404/410`（该纯函数有单测）。
- `MockUploadTransport`——供测试与演示使用的确定性内存服务器：可注入断网、按操作排队的一次性失败、校验和不匹配、永久或一次性预签名过期与续签、卡住分片或完成回调的门闩（可选让分片先落到服务器再卡住，以复现“回调丢失但已落地”）、可选模拟吞吐、服务器分片上下限，以及丰富的调用计数与请求记录。

**网络监听。** `ConnectivityMonitor` 协议（`currentStatus()`、`updates()` 流、`networkClass`）：`NWPathConnectivityMonitor`（只作路径级提示——每个请求仍保留自己的退避）与用于确定性测试的 `MockConnectivityMonitor`。失去路径时运行中的任务进入 `waitingForNetwork`，恢复后回到队列；离线期间排队任务不会启动。

**调度核心 `UploadCoordinator`（actor）。** 全局 `maxConcurrentTasks`、单任务 `maxConcurrentPartsPerTask`、优先级队列（优先级 → 入队时间 → id），以及 `enqueue`、`recoverFromStore`、`pause`、`resume`、`cancel(id:abortRemote:)`、`retry`、`pauseAll`、`resumeAll`、`retryAllFailed`、`setPriority(_:for:)`、`remove`、`snapshot()`、`snapshots()`（`AsyncStream<UploadCenterSnapshot>`，保留最新 8 帧）与 `diagnostics()`。每个 `await` 之后都重新校验 `generation` 与分片令牌；暂停/取消/断网时在途分片退回待传；重试为带 jitter 的指数退避且服务器 `Retry-After` 优先；速率与 ETA 来自 EMA 估计器（`ProgressRateEstimator`），快照由 `SnapshotThrottle` 限频。

**UIKit 进度中心，零 SwiftUI。** 全部 `@MainActor`，深浅色动态配色，Dynamic Type（`adjustsFontForContentSizeCategory`），多行标签不硬编码截断高度，支持 RTL 与 VoiceOver：

- **`UploadRowView`**——标题、状态角标、`已传 / 总量 · 第 x/y 片`、进度条、速率 / ETA（`1.4 MB/s · 剩余 1:35`）、错误或 `sha256 …` 详情，以及 Pause / Resume / Retry / Cancel 按钮（高 ≥ 44 pt，辅助功能大字号下纵向堆叠）。按钮全部走闭包，行视图从不直接接触协调器。
- **`UploadProgressCell`**——承载行视图的自适应高度 `UITableViewCell`，复用时清空闭包。
- **`UploadSummaryBannerView`**——总进度、“N 个进行中，N 个重试中，N 个失败”与断网提示条。
- **`UploadQueueViewController`**——横幅、四段筛选（全部 / 进行中 / 需处理 / 已完成）、自动行高 `UITableView`、空状态以及全部暂停 / 全部继续 / 重试失败项。`init(coordinator:strings:)` 绑定 `snapshots()`；`init(snapshot:strings:)` 渲染静态快照。内置 `UploadStrings.english` 与 `.simplifiedChinese`；`UploadFormat` 负责字节、速率与时长格式化。

**Demo、测试与基准。** `Examples/ResumableUploadDemo` 是由 `tool/make_demo_project.py` 生成独立 Xcode 工程的完整 UIKit 演示（9 个 Swift 源文件、无 storyboard）：队列总览、分片可视化、故障注入器、设置与主题。XCTest 套件（14 个文件——13 个测试文件 + 公共支持——301 个测试用例）覆盖迁移表、校验和向量（SHA-256 / MD5 / CRC-32）、0 B～300 KB 的流式读取、自适应分片与布局边界、`Retry-After` 解析与夹紧、HTTP 与 `URLError` 归类、Mock 传输契约、双槽位持久化、撕裂槽位修复、篡改载荷检测、隔离、孤儿清理、协调器正常路径、预检失败、暂停/继续/取消/重试竞争、ABA 拒绝、单飞完成、乱序分片、并发上限、优先级排序、网络状态迁移、清单崩溃恢复、快照语义、全部 UIKit 组件（Dynamic Type、深色模式、RTL、VoiceOver），以及 4 组 `XCTMetric` 基准。

![架构与恢复路径](assets/02-architecture.png)

*`assets/02-architecture.png` —— 协调器、各边界，以及暂停、掉线或 App 被杀之后的恢复路径。*

![进度中心 —— 组件规范示意图](assets/04-ui-mockup.png)

*`assets/04-ui-mockup.png` —— 明确标注的组件规范示意图，不是模拟器截图。*

## 快速开始

```swift
import ResumableUploadKit

// 1. 文件放哪、服务器说什么。
let endpoint = JSONUploadEndpoint(baseURL: URL(string: "https://api.example.com/v1")!)
let transport = URLSessionUploadTransport(endpoint: endpoint)

// 2. 全 App 一个协调器。
let store = try FileUploadStore(directoryURL: try FileUploadStore.defaultDirectory())
let coordinator = UploadCoordinator(
    configuration: UploadConfiguration(maxConcurrentTasks: 3, maxConcurrentPartsPerTask: 2),
    transport: transport,
    store: store,
    connectivity: NWPathConnectivityMonitor()
)
// 把上次退出时排队、暂停或在途的任务接回来。
let recovered = await coordinator.recoverFromStore()

// 3. 入队一个文件。大小从磁盘读取；expectedSHA256 可选。
let descriptor = UploadDescriptor(sourceURL: videoURL, contentType: "video/mp4")
let id = await coordinator.enqueue(descriptor)

// 4. 嵌入进度中心。
let center = UploadQueueViewController(coordinator: coordinator)
```

### 不碰网络也能驱动

```swift
let transport = MockUploadTransport()
let connectivity = MockConnectivityMonitor(status: .satisfied, networkClass: .wifi)
let coordinator = UploadCoordinator(configuration: .testing(), transport: transport, connectivity: connectivity)

let id = await coordinator.enqueue(UploadDescriptor(sourceURL: fileURL, totalBytes: Int64(size)))

transport.holdNextPartUploads(part: 1, count: 1, landOnServer: true) // 分片已落地但回调丢失
transport.expireNextPartUploads(1)                                     // 强制走续签路径
transport.setChecksumFailures(part: 2, count: 1)                      // 服务器拒绝第一次摘要
transport.failNext(1, with: .rateLimited(retryAfter: 2), on: .uploadPart)

await coordinator.pause(id)      // 在途分片退回待传，晚到结果被丢弃
await coordinator.resume(id)     // fetchServerParts 对账服务器真实状态
await coordinator.retry(id)      // 或 retryAllFailed()
```

## 在 Codemagic M2 / Xcode 27.2 上验证

在 Codemagic `mac_mini_m2`（Apple M2）上用 Xcode 27.2 于 iOS 模拟器编译并测试，开启 `SWIFT_STRICT_CONCURRENCY=complete` 与 `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`：

- **执行 301 个测试，0 失败**——0 条 Swift 警告，0 个错误。
- 构建 `6b3145a8c0bb1338eccc7446`（commit `996e41e12396485a9128deff57f1c2cee81b2e17`），2026-12-27 17:06:57 → 17:10:51 UTC（端到端约 234 s；测试套件 101.2 s，含启动 104.7 s）。
- 同一次运行中测得的 `XCTMetric` 基准（每组 5 次迭代，原始值见压缩包内 `marketing/metrics.json`）：

| 基准 | 负载 | 均值（RSD） | 5 次原始迭代 | 峰值内存 |
|---|---|---|---|---|
| 分片读取 + SHA-256 | 16 × 256 KiB 分片（SHA-256 + MD5 + CRC-32）+ 整文件 SHA-256 流 | **3.40 s**（42.1%） | 3.642 s / 2.061 s / 4.945 s / 4.895 s / 1.457 s | 40.5 MB |
| 清单持久化 + 恢复 | 10 次双槽位 fsync 保存 → 64 分片清单全量加载 | **340.0 ms**（61.8%） | 393.3 ms / 99.1 ms / 587.5 ms / 528.6 ms / 90.2 ms | 28.7 MB |
| 并发 Mock 分片上传 | 4 个任务 × 8 个分片经协调器（4 任务、每任务 2 片） | **72.0 ms**（44.4%） | 42.1 ms / 67.3 ms / 100.0 ms / 33.5 ms / 115.2 ms | 27.1 MB |
| 速率 / ETA + 限频 | 600 个 tick × 24 任务，50 ms 快照限频 | **82.0 ms**（142.1%） | 313.5 ms / 45.6 ms / 22.7 ms / 10.7 ms / 16.9 ms | 28.7 MB |

这些是 Debug（`-Onone`）模拟器数字，偏保守——CRC-32 查表循环在 Release 下大约快一个数量级。27–40 MB 的峰值内存是 XCTest 运行进程的基线占用，不是套件的工作集：流式读取器的缓冲区只受 `hashBufferSize`（默认 512 KB）约束，与文件大小无关。每次运行的波动主要来自第一次迭代的模拟器预热，所以原始迭代值一并列出。

![实测，而非估算](assets/03-benchmarks.png)

## 已知边界（诚实说明）

- **真实传输层只经过严格编译验证，未对真实服务器做集成测试。** `URLSessionUploadTransport`、`JSONUploadEndpoint`、`HTTPUploadResponseClassifier` 与后台会话重连工厂都在严格并发 + 警告即错误下编译通过，它们委托出去的每个决策（状态归类、`Retry-After`、过期、退避、对账）都在 Mock 路径上有单测——但 `URLSession` 路径本身（包括后台重启事件）在 CI 中没有端到端测试。请求/响应 DTO 形状即为你后端需要对齐的契约。
- **Demo 工程不在 CI 中编译。** `Examples/ResumableUploadDemo` 有自己生成的 `.xcodeproj` 供本地运行；Codemagic 上实际编译并执行的是 Swift 包、测试与基准套件。
- **自适应分片在会话发起后布局固定。** 服务器把分片数量与大小绑定在会话上；`AdaptiveChunkSizer` 为**新会话**调整分片大小。
- **服务器上下限只有一个方向会胜出。** 若服务器声明的 `maxPartSize` 低于合并下限，则采用下限。
- **清单假定由一个进程写入**，并包含上传 ID 与会话 URL（位于 App 容器内；已完成或已取消的任务默认删除自己的清单）。
- **源文件从入队到完成期间应保持不变**；预检会检查存在性、精确大小与（启用时的）整文件 SHA-256。
- **基准数字来自 CI 机器上的 Debug 模拟器构建**，不是真机数字。

## 已验证测试与已修 Bug 日志

- **测试套件 —— 301 项测试：通过 301、跳过 0、失败 0。** Codemagic `mac_mini_m2`、Xcode 27.2、iOS 模拟器、build `6b3145a8c0bb1338eccc7446`（commit `996e41e`）、严格并发 + 警告即错误 —— 0 条 Swift 警告。
- **测试全绿之后才抓出并修掉的真 Bug：4 个** —— 诊断 · 重试 · 并发。
- **Bug 日志摘录（据审计记录译出）：**

> completionCallCount 只在重试循环返回之后才自增，所以上传进行中诊断读到的始终是 0；isRetryable 悄悄漏判了 .httpStatus；队列控制器从未把第一份快照推进摘要横幅。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Swift/UIKit 套件合计 2,133 项测试、45 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本套件自身的技术边界已在上文「已知边界（诚实说明）」一节列出**（真实传输层只过编译、未对真实服务器做集成测试；演示工程不在 CI 编译；自适应分片在会话内固定；服务端上限优先；清单单进程写入；源文件需保持在原位；Debug 模拟器基准）。
- **本仓库是展示页，不是商品本身。** 这里只有 README、授权、架构图与截图；完整 Swift 包源码、301 项 XCTest 套件与 `Examples/ResumableUploadDemo` 都在付费压缩包里。本仓没有任何 `.swift` 文件。
- **技术栈：** 纯 Swift / UIKit，iOS 15+，Swift 5.9+；仅 Foundation + CryptoKit + Network —— 零 SwiftUI、零第三方依赖。
- **不含上传后端：** 你需要提供符合 `UploadTransport` / `JSONUploadEndpoint` 契约的服务器（initiate、upload part、complete、abort、fetch parts、re-sign），以及对应的请求头与状态码响应。
- **只有模拟器数字：** 所有测试与 `XCTMetric` 数据都产自 iOS 模拟器（CI 机器的 Debug `-Onone` 构建），不是真机数据。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整 Swift 包源码、301 项 XCTest 套件、`Examples/ResumableUploadDemo`（9 个 Swift 源文件，自带 Xcode 工程）、中英文 README、`CHANGELOG.md` 与商业授权。本仓库展示的是架构、截图与基准表 —— 没有源码。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自营 App 或为客户构建的 App，可修改并以编译后的闭源 App 发布；不得转售或再分发源码。完整条款见 `LICENSE.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Swift/UIKit 10-in-1 全家桶](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit-bundle)：十款一起 **$19.90**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试：2,130 通过、3 跳过、0 失败、0 警告 · 30 天退款）。

## 获取

完整源码、测试套件、演示 App 与中英文文档在 Gumroad 上，一次买断，商业授权，30 天退款保证：

**[ResumableUploadKit for iOS — Resumable Background Upload Engine + UIKit Progress Center](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit)** —— **$2.90**

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由真实 Apple 工具链上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
|---|---|---|
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **VoiceSessionKit** | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **ResumableUploadKit**（本套件） | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-resumable-upload-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。

## 授权

商业授权，一次性买断，详见 [`LICENSE.md`](LICENSE.md)。非开源，禁止再分发源码。
