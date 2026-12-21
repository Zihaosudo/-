# OpenSkydive 二次开发指南

> 面向想改这份源码的人。基于 `Nexting-ai/open-skydive` 的 `main` 分支（2026-12-16 快照，版本 0.8.7）。
> 源码快照位置：`C:\Users\12968\WorkBuddy\2026-12-10-22-58-08\open-skydive`
> 上游文档：`README.zh-CN.md`、`docs/ARCHITECTURE.zh-CN.md`、`docs/agent.md`

**先给结论**：可以改，源码完整、MIT 许可、零第三方依赖。但它是纯 macOS 原生应用（Swift 6 + SwiftUI/AppKit，最低 macOS 14），**这台 Windows 机器只能改代码和读代码，编译、运行、真机调试必须在 Mac 上做**（或交给 GitHub Actions 的 macOS runner）。

---

## 目录

1. [能做什么、不能做什么](#1-能做什么不能做什么)
2. [五分钟上手（在 Mac 上）](#2-五分钟上手在-mac-上)
3. [代码地图](#3-代码地图)
4. [七种常见修改](#4-七种常见修改)
5. [改代码要守的约定](#5-改代码要守的约定)
6. [验证与测试清单](#6-验证与测试清单)
7. [没有 Mac：用 GitHub Actions 构建](#7-没有-mac用-github-actions-构建)
8. [常见坑与注意事项](#8-常见坑与注意事项)

---

## 1. 能做什么、不能做什么

| 事项 | 现在（Windows） | 说明 |
|---|---|---|
| 读源码、搜代码、做架构分析 | 可以 | 源码快照 205 个文本文件已在工作区 |
| 改 Swift 代码、改文案、改脚本 | 可以 | 直接用编辑器改，改完我给你 review |
| 跑 Swift 单元测试 | 不行 | 需要 macOS + Swift 6 工具链 |
| 编译 `.app`、启动界面、真机点击 | 不行 | 依赖 ScreenCaptureKit、Apple Vision、辅助功能、AppKit |
| 云端构建 `.app` | 可以 | GitHub Actions `macos-15` runner，见第 7 节 |

> 为什么不能交叉编译：项目直接调用 `ScreenCaptureKit`（截屏）、`Vision`（OCR）、`Accessibility API/CGEvent`（点击输入）、`Speech/AVFoundation`（听写）、`SwiftUI/AppKit`（界面），这些都是 macOS 专有框架，Swift 在 Windows 上也没有 macOS SDK。
>
> 当前目录是通过 jsDelivr 拉的**文本源码快照**，不含 `Assets/` 图标、`docs/` 图片动图，也没有 `.git` 历史。要真正编译，请在 Mac 上重新 `git clone https://github.com/Nexting-ai/open-skydive.git`。

---

## 2. 五分钟上手（在 Mac 上）

### 环境

- macOS 14 或更高
- Xcode 16（带 Swift 6 与 macOS SDK），或至少装好 Command Line Tools
- 不需要 `swift package resolve`：`Package.swift` 里没有任何第三方依赖

### 构建与运行（上游官方命令）

```bash
git clone https://github.com/Nexting-ai/open-skydive.git
cd open-skydive
Support/build-app
open .build/OpenSkydive.app
```

`Support/build-app` 做四件事：`swift build -c release` → 生成 `.build/OpenSkydive.app/Contents/{MacOS,Resources}` → `Support/build-icon` 从 `Assets/OpenSkydive.png` 生成 `.icns` → `codesign --force --sign -`（ad-hoc 本机签名）并 `codesign --verify --strict`。

### 跑测试

```bash
Support/swift-local test                              # 全部 35 个测试文件
Support/swift-local test --filter LiveLoopTests       # 只跑某个测试类
```

`Support/swift-local` 是 `swift` 的包装：把 `HOME`、缓存、模块缓存、临时目录全部指到 `.build/local/`，并加上 `--disable-keychain --disable-netrc`，避免污染你的全局 SwiftPM 状态。**在项目里始终用它，不要直接 `swift build`。**

### Support 脚本速查

| 脚本 | 用途 |
|---|---|
| `Support/build-app` | 编译并打包 `.build/OpenSkydive.app` |
| `Support/swift-local` | 隔离环境下的 `swift build/test/run` |
| `Support/build-icon` | 从 `Assets/OpenSkydive.png` 生成图标并拷进 `.app` |
| `Support/test-window` | 起一个一次性测试窗口，用于「实时协作」真机演练 |
| `Support/check-live` | 本地回环 Python 服务，验证确认前不输入、确认后写入「你好 Mac」 |
| `Support/check-agent` | 对打包后的应用实际做一遍 MCP 握手、工具发现、拒绝与停止 |
| `Support/check-claude` / `Support/check-codex` | 分别用真实 Claude Code / Codex CLI 验接入（Codex 会用真实额度） |
| `Support/start-agent.command` | 以 MCP stdio 模式启动（`OpenSkydive --mcp`） |

---

## 3. 代码地图

### 3.1 两个 target

`Package.swift` 里只有两个目标，边界很清楚：

| Target | 目录 | 行数 | 职责 |
|---|---|---:|---|
| `AssistantCore` | `Sources/AssistantCore` | 5,786 | 纯逻辑与状态机：`LiveLoop`、`TaskLoop`、`ChatPlanner`、`DesktopPolicy`、`AgentAccess`、`Realtime*`、`Voice*`、本地口令与 OCR 定位。**不 import AppKit / SwiftUI**，只依赖 Foundation、CoreGraphics、Vision、AVFoundation 等 |
| `OpenSkydive`（可执行） | `Sources/OpenSkydive` | 9,367 | 应用外壳：窗口与 SwiftUI 视图、系统权限、麦克风、`MacDesktop`（真实输入）、MCP 服务 `AgentServer`、模型设置 `ModelSettings` |
| `AssistantCoreTests` | `Tests/AssistantCoreTests` | 4,986（35 个文件） | 用假设备/假时钟覆盖核心逻辑的 XCTest |

**所以：能被单测覆盖的逻辑放 `AssistantCore`；只有必须碰 AppKit/窗口/系统 API 的才放 `OpenSkydive`。**

### 3.2 关键文件（从哪里读起）

| 文件 | 行数 | 作用 |
|---|---:|---|
| `Sources/OpenSkydive/Entry.swift` | 305 | 入口。`--mcp` 进 MCP 模式；否则起 `NSApplication`，建悬浮条 `PillPanel`、菜单、⌘1 工作区 / ⌘, 设置、Esc 停止 |
| `Sources/OpenSkydive/AgentServer.swift` | 944 | **MCP 服务器**（stdio JSON-RPC）。`tools/list` 在 286 行，`tools/call` 分发在 290–343 行，`call()` 在 351 行，工具声明在 741–766 行 |
| `Sources/OpenSkydive/ModelSettings.swift` | 1,141 | 模型与语音设置。`Brain` 枚举（62 行起）、`Preset` 结构（54 行）、`presets` 列表（148–170 行）、环境变量初始化（120–137 行） |
| `Sources/OpenSkydive/MacDesktop.swift` | — | 实现 `LiveDevice`：辅助功能核对目标、发鼠标/键盘事件 |
| `Sources/OpenSkydive/GuideSession.swift` / `LiveSession.swift` | — | 屏幕采集（ScreenCaptureKit）、JPEG + 192×108 灰度小图、帧过期与画面变化检测（`LiveSession.swift:112` 处 120 秒时限） |
| `Sources/OpenSkydive/WorkspaceView.swift` | 302 | 工作区 4 个页签（77 行 `tab` 状态；实时演练 / 本机指路 / 实时协作 / 任务助手） |
| `Sources/OpenSkydive/BarSurface.swift` / `FloatingBar.swift` / `LiveView.swift` | 642 / 474 / 554 | 悬浮条、悬浮窗交互、实时协作界面 |
| `Sources/OpenSkydive/Dictation.swift` | 609 | 本机语音识别（`Speech` 框架） |
| `Sources/AssistantCore/LiveLoop.swift` | 594 | **实时协作状态机**：空闲→听指令→定位/等模型→预览→确认→执行→观察；本机口令在 385–429 行 |
| `Sources/AssistantCore/TaskLoop.swift` | 217 | 任务助手逐帧循环；`maxActions = 6` 在其 37 行 |
| `Sources/AssistantCore/ChatPlanner.swift` | — | 调视觉模型的 HTTP 客户端（Chat Completions）；URL 校验在 20–35 行，系统提示词在 44 行起 |
| `Sources/AssistantCore/LocalGuidance.swift` | 46 | Apple Vision OCR 封装 `TextRegion` / `LocalTextReader.read()` |
| `Sources/AssistantCore/QuickLaunch.swift` | — | 「打开浏览器/微信…」的本机白名单，枚举在 4–26 行 |
| `Sources/AssistantCore/DesktopPolicy.swift` | 101 | 动作白名单与参数解析（63 行起），live 模式还支持 `press` / `set_checked` / `follow` |
| `Sources/AssistantCore/AgentAccess.swift` | 367 | 外部 Agent 会话授权、ticket、`perform` / `enqueueChecked` |
| `Sources/AssistantCore/VisualTracker.swift` / `VoiceBindings.swift` / `ContinuousTurns.swift` | — | 控件定位、可点名控件（`VoiceBindings.limit = 16`）、连续语音改口 |
| `Sources/AssistantCore/Localization.swift` | 24 | `L(_:_:)` 本地化函数（5 行） |
| `Support/Info.plist` | 25 | Bundle 名、ID、版本、最低系统版本、麦克风/语音权限说明 |
| `Support/Localization/*.lproj/Localizable.strings` | — | 12 种语言文案，`zh-Hans` 是简体中文 |

### 3.3 三条主流程

**A. 实时协作（语音/文字 → 本机口令或视觉模型 → 确认 → 执行）**

```text
麦克风/输入框
  → LiveLoop.submit()（LiveLoop.swift:371 附近；"停止/取消/stop" → stop()）
  → 本机口令走 local()（385）：输入… / 指向… / 点击…
     或视觉模型走 freeze() → sendFrozen() → ChatPlanner（SSE 流式）→ Planning 解析
  → LiveLoop.propose(action) 生成预览（phase = .ready）
  → 用户点确认 → 检查画面未变、帧未过期（30 秒）→ MacDesktop 执行
  → 等待画面变化（变化 ≥ 阈值）→ 提示核对结果 / 超时回 ready
```

**B. 外部 Agent 通过 MCP（stdio）**

```text
Agent 客户端（Codex/Claude Code/自写）启动 `OpenSkydive --mcp`
  → initialize → tools/list → tools/call
  → AgentServer.call()（AgentServer.swift:351）
      opensky_demo     离线演练，不碰屏幕（370）
      opensky_status   查连接编号与状态，不返回屏幕（357）
      opensky_listen   等用户从浮窗发一条文字（378）
      opensky_start    申请一次会话，mode=preview|control（391）
      opensky_observe  同意后返回一帧 JPEG + 一次性 frame_id（413）
      opensky_act      在 frame_id 上 click / type（live 下还有 press/set_checked/follow）（418）
      opensky_stop     立即停止并撤销授权（295）
  → 授权与执行最终落到 AgentAccess / DesktopPolicy / MacDesktop
```

**C. 模型路径**

```text
ModelSettings.brain: agent / codex / local / cloud / realtime / vision / text
  ├─ vision / text / cloud → ChatPlanner 调 chat/completions（或流式）
  ├─ realtime → RealtimeSocket / RealtimeConversation（wss，音频直连）
  ├─ local → LocalOmni / LocalSession（本机端点，如 llama.cpp）
  └─ agent → 不自己调模型，把文字交给 Codex/Claude Code 等会话
```

---

## 4. 七种常见修改

> 通用流程：**改前先留基线**（在 Mac 上 `git switch -c my-feature`；在本目录可先 `git init && git add -A && git commit -m baseline`）→ 找到入口文件 → 小步修改 → 跑测试 → `Support/build-app` 实机验证。

### 4.1 改界面文案 / 加语言

**位置**

- 所有用户可见字符串都通过 `L("...")` 取：`Sources/AssistantCore/Localization.swift:5`
- 译文在 `Support/Localization/<语言>.lproj/Localizable.strings`，格式是 `"英文 key" = "译文";`
- 语言目录：`en`、`zh-Hans`、`zh-Hant`、`ja`、`ko`、`de`、`es`、`fr`、`pt-BR` 等 12 套

**步骤**

1. 改中文：在 `Support/Localization/zh-Hans.lproj/Localizable.strings` 里改对应条目。例：

   ```text
   "Local commands include “指向 File”, “点击 Search” and “输入 Hello”. Use a model for other tasks."
     = "本机支持「指向 文件」「点击 搜索」「输入 你好」。其他任务可切换到模型。";
   ```

2. 如果新增了一条 `L("New text")`，在 `en.lproj` 和 `zh-Hans.lproj` 都加对应条目；其他语言不加以英文 key 兜底（能跑，不报错）。
3. 加新语言：复制 `en.lproj` 为 `xx.lproj`（含 `Localizable.strings` 与 `InfoPlist.strings`），翻译；`Support/build-app` 里的 `cp -R Support/Localization/*.lproj` 会自动带上。

**注意**

- `%@` 占位符的个数必须和 `L("...", arg1, arg2)` 的参数个数一致，否则 `L()` 直接返回 key 原文（`Localization.swift:9`）。
- 代码注释里的中文不受影响，无需翻译。

**验证**：`Support/build-app && open .build/OpenSkydive.app`，在应用内切中文看效果。

---

### 4.2 接入自己的模型 / 换接口

**位置**

- `Sources/OpenSkydive/ModelSettings.swift`
  - `Preset` 结构：54–59 行（`name` / `url` / `model`）
  - `Brain` 枚举：62 行前（`agent/local/cloud/realtime/vision/text/codex`）
  - 预设列表：`presets` 148–170 行、`transcriptionPresets` 172–177 行
  - 应用预设：`apply(_:speech:)` 179 行
  - 环境变量注入：`init()` 120–137 行
- 请求与提示词：`Sources/AssistantCore/ChatPlanner.swift`

**三种改法（从轻到重）**

1. **不改代码，启动时用环境变量**（只对 cloud 生效）：

   ```bash
   OPENSKY_CLOUD_PROVIDER=我的服务 \
   OPENSKY_CLOUD_ENDPOINT=https://my-host/v1/chat/completions \
   OPENSKY_CLOUD_MODEL=my-vl-model \
   open .build/OpenSkydive.app
   ```

   见 `ModelSettings.swift:125-134`：三个变量都非空时，自动进入 `cloud` 模式并把该预设插到首位。

2. **改默认预设**：在 `presets` 的 `.cloud`（153–160 行）或 `.vision, .text`（163–168 行）数组里增删 `Preset(name:url:model:)`。列表第一项会在切换 Brain 时被 `apply(presets.first)` 自动选中（65 行）。转写接口同理改 `transcriptionPresets`（172–177 行）。

   例：加一条自建网关

   ```swift
   case .vision, .text:
       return [
           Preset(name: "自建网关", url: "https://my-host/v1/chat/completions", model: "qwen-vl-max"),
           Preset(name: "OpenAI", url: "https://api.openai.com/v1/chat/completions", model: "gpt-4.1-mini"),
           Preset(name: "Ollama", url: "http://127.0.0.1:11434/v1/chat/completions", model: "")
       ]
   ```

3. **改请求格式 / 解析协议**：接口必须是 OpenAI Chat Completions 兼容（发 `messages` 里的 `text` + `image_url` data URI）。校验规则在 `ChatPlanner.swift:20-35`：只允许 `https://`，或 `http://localhost|127.0.0.1|[::1]`；URL 不能带用户名密码、query、fragment。系统提示词在 `ChatPlanner.swift:44` 的 `instructions`，模型只允许返回三种 JSON：`{"action":"click","x":..,"y":..}`、`{"action":"type","text":".."}`、`{"action":"done","text":".."}`。

**注意**

- `ModelSettings` 的注释写明 **settings 只保存在内存**：token、endpoint 不落盘，切换目的地会撤销凭据和真实输入授权（`ModelSettings.swift:7-10`、`85`）。这是安全设计，不要随意改成写入 `UserDefaults`。
- 改模型输出协议时，必须同步改 `Sources/AssistantCore/Planning.swift` 里的解析/校验（`x/y` 必须 `[0,1]`、`text` 最多 120 个 UTF-16 单元等）。
- `Info.plist` 的 `NSAllowsLocalNetworking` 已为 `true`，本机 http 服务可用；外网域名必须 https。

**验证**：`Support/swift-local test`；再 `Support/build-app`，在「模型」页填入 endpoint、模型名、token，用「任务助手」先跑离线模拟，再用测试窗口看真实一帧。

---

### 4.3 加 / 改 MCP 工具

**位置**

- 工具声明：`Sources/OpenSkydive/AgentServer.swift:741-766`（`private static var tools`），辅助函数 `tool(_:_:_:_:)` 在 742 行，自动加 `opensky_` 前缀并拼 JSON Schema（744 行）
- 工具实现分发：`AgentServer.swift:351` 的 `call(_:_:)`，`switch name` 从 356 行开始
- 语音会话时的裁剪版：`managedTools(live:)` 697–739 行（去掉 `opensky_listen`，并按 live 状态扩展 `start/status/act` 的 schema）
- 入口参数校验模式参考 `opensky_start`：391–399 行（类型、长度 ≤ 180、无控制字符、参数个数精确）
- 失败返回统一抛 `AssistantError("...")`，外层 `Task` 会转成 `isError` 响应（333–340 行）

**步骤**

1. 在 `tools` 数组里加一项，例如一个只读的「查询当前状态摘要」工具：

   ```swift
   tool("info", "Return a short static capability summary. No screen or input access.",
        ["section": ["type": "string", "enum": ["version", "modes"]] as Object], ["section"]),
   ```

2. 在 `call()` 里加分支，先做严格入参校验：

   ```swift
   case "opensky_info":
       guard args.count == 1, let section = args["section"] as? String,
             ["version", "modes"].contains(section) else {
           throw AssistantError("Expected section: version or modes.")
       }
       return Self.text(section == "version" ? "0.8.7" : "preview, control")
   ```

3. 如果工具会碰屏幕/键鼠：**不要自己直接调 `MacDesktop`**。参考 `opensky_observe`（413–417）拿 `controller.access` 与 ticket；参考 `opensky_act`（418 行起）走 `controller` / `AgentAccess` / `DesktopPolicy` 的同意与执行流程；并遵守 `lastTool` 映射（293 行）加上中文状态文案，让浮窗能看到「正在做什么」。
4. 如果语音会话下也应暴露，检查 `managedTools`：默认它只是过滤掉 `listen`，新工具会自动包含；若需要限制参数则在这里改 schema。
5. 没有授权副作用的演示类工具，参考 `opensky_demo`（370–377），并在声明上标 `annotations: readOnlyHint`（747–749 行）。

**注意**

- `additionalProperties: false` 只约束客户端，**服务端仍要自己校验**（`opensky_start` 的 `args.count == ...` 就是例子）。
- `name` 以 `opensky_` 开头不要重复加；`tools` 是 `private static var`，每次调用重新计算，重启进程即可生效。
- `lastTool`、状态文案目前是中文硬编码映射（293 行），加工具时顺手补一条。
- 外部客户端可能缓存 `tools/list`，改完让客户端重连或重启 MCP 进程。

**验证**：`Support/build-app` 后在项目目录跑 `Support/check-agent`；再手动确认 `opensky_info` 出现在 `tools/list`。也可以在 Claude Code 里配置本机 MCP 服务后测。

---

### 4.4 加本机语音口令 / 打开新 App

**位置**

- 口令入口：`Sources/AssistantCore/LiveLoop.swift:385` `local()`
  - `输入<文字>`：389–395 行
  - `指向<文字>` / `点击<文字>`：396–427 行（OCR 唯一匹配 → 取文字框中心 → 坐标转成左上角比例 → 生成预览/点击建议）
  - 停止词：373 行 `["停止", "stop", "取消"]`
- 「打开某某」本机直开白名单：`Sources/AssistantCore/QuickLaunch.swift:4-26`（枚举 `browser/safari/chrome/edge/firefox/finder/notes/calendar/calculator/settings/wechat` 与 bundleID），识别逻辑在 `QuickLaunch.spoken(_:)` 与 `parse(_:)`
- 若动作是新的类型（不只是复用 click/type）：还要改
  - `Sources/AssistantCore/Planning.swift`（`Action` 枚举、`validate()`、JSON 解析）
  - `Sources/AssistantCore/DesktopPolicy.swift`（动作白名单与参数，63 行起）
  - `Sources/AssistantCore/AgentAccess.swift` / `MacDesktop.swift`（真正发 CGEvent / AX 操作）
  - `Support/Target.swift` 与 `Playground.swift`（离线演练窗口支持该动作，才能像官方那样演示）

**步骤（只加一个复用 click 的口令：`点一下 xxx` 等价于 `点击 xxx`）**

1. 在 `local()` 里，把判定扩展成多种前缀：

   ```swift
   let clickPrefixes = ["点击", "点一下", "点"]   // 长的放前面
   let pointOnly = goal.hasPrefix("指向")
   guard pointOnly || clickPrefixes.contains(where: { goal.hasPrefix($0) }) else { ... }
   let verb = pointOnly ? "指向" : (clickPrefixes.first { goal.hasPrefix($0) } ?? "点击")
   let label = String(goal.dropFirst(verb.count)).trimmingCharacters(...)
   ```

2. 如果同时要更新错误文案里的示例，改 `L("Local commands include …")` 并同步 12 个 `Localizable.strings`（至少 en、zh-Hans）。
3. 在 `Tests/AssistantCoreTests/LiveLoopTests.swift` 里补一个用例，用假设备验证新前缀能生成 `.click(position)`。

**加「打开某 App」**

1. 在 `QuickLaunch` 枚举加 case（如 `vscode`），在 `bundleID` 的 `switch` 里加 `"com.microsoft.VSCode"`。
2. 在 `QuickLaunch.spoken/parse` 里补中文别名，例如「code」「vscode」「VS Code」。
3. 测试里补白名单与否定用例（不能把任意文字当路径/shell 执行，这是 QuickLaunch 注释强调的安全边界）。

**注意**

- `指向` 只画标记、不点击；`点击` 走 `propose(.click(position))` 进入确认流程，不要把 `指向` 改成直接点。
- OCR 只识别中英文（`LocalGuidance.swift:37`：`recognitionLanguages = ["zh-Hans", "en-US"]`），要识别其他语言改这里。
- 文本必须**唯一匹配**才动，多个匹配会报错，不要为了"好用"放宽成取第一个。

**验证**：`Support/swift-local test --filter LiveLoopTests`；再 `Support/swift-local test --filter VisualGuideTests`；真机跑 `Support/test-window` + 应用内「实时协作」。

---

### 4.5 改权限、步数和时限

**位置**

| 想改 | 位置 | 当前值 |
|---|---|---|
| 任务助手步数上限 | `Sources/AssistantCore/TaskLoop.swift:37` | `maxActions = 6` |
| 实时协作单次会话时长 | `Sources/OpenSkydive/LiveSession.swift:112` | 120 秒 |
| 截图/帧有效期 | `LiveLoop` / `LiveSample` 相关逻辑（搜 `expired`、`30`） | 30 秒 |
| 等待新帧/超时 | `Sources/AssistantCore/TaskLoop.swift:95` 附近 | 正常超时保留 |
| 动作类型与参数白名单 | `Sources/AssistantCore/DesktopPolicy.swift:63` 起 | click/type + live 的 press/set_checked/follow |
| 可点名控件数量 | `Sources/AssistantCore/VoiceBindings.swift:7` | `limit = 16` |
| 语音改口稳定等待 | `Sources/AssistantCore/VoiceTurns.swift` | 350 毫秒 |
| 允许点击/打字 | `ModelSettings.allowClick` / `allowType`、`InputScope`（`ModelSettings.swift:19-21`） | 默认都允许 |

**原则**：这些数字是安全模型的一部分。放大步数/时长/帧有效期意味着"一次授权能做的事更多、更久"，改之前确认你接受这个风险，并同步更新 `LiveView.swift:171/445` 的界面提示文案和 `docs/ARCHITECTURE.zh-CN.md`。

**验证**：`Support/swift-local test`（`TaskLoopTests`、`LiveLoopTests`、`DesktopPolicyTests` 会覆盖很多边界）；改完用界面提示确认文案一致。

---

### 4.6 改界面（悬浮条 / 工作区 / 设置）

**位置**

- `Sources/OpenSkydive/Entry.swift`：窗口创建、菜单位置、快捷键、显示条件（`--background`、`--settings`、`--agent-settings`、`--permissions`）
- `Sources/OpenSkydive/WorkspaceView.swift:77` 起：4 个页签的 `tab` 状态与切换（`tab == 0` 实时演练、`1` 本机指路、`2` 实时协作、`3` 任务助手），页签按钮在 117 行附近
- `Sources/OpenSkydive/BarSurface.swift`、`FloatingBar.swift`：悬浮条本体与交互
- `Sources/OpenSkydive/LiveView.swift`：实时协作界面（含 171 行和 445 行的模型自动执行说明）
- `Sources/OpenSkydive/ModelSettings.swift:218` 起：设置窗口的页面切换（agent / model）
- 通用样式：`WorkspaceView.swift` 顶部 `enum Sky`、`SkyButton`、`SkyComposer`——改按钮样式优先动这里

**步骤**

1. 改现有文字：走 4.1 的本地化，不要直接把中文写死在视图里。
2. 加按钮/视图：在对应 `View` 里加 SwiftUI 组件，状态放 `@State`/`@Observable` 类（`ModelSettings` 就是 `@Observable`）。
3. 加新页签：同时改 `tab` 编号分支和页签标题数组（`WorkspaceView` 117 行附近），并检查底部/顶部文案与辅助功能标签。
4. 改动跨文件时注意：`OpenSkydive` target 可以用 `AssistantCore` 的 `public` API，反过来不行（`AssistantCore` 不依赖 `OpenSkydive`）。

**验证**：`Support/swift-local build --product OpenSkydive`（或直接 `Support/build-app`）后启动看效果；UI 逻辑没有单测，靠实机点一遍 + 原有测试不回归。

---

### 4.7 改名、换图标、改签名

**位置**

- `Support/Info.plist`：`CFBundleName`（7 行）、`CFBundleDisplayName`（8 行）、`CFBundleIdentifier`（9 行，现为 `org.openskydive.desktop`）、`CFBundleShortVersionString`（13 行，0.8.7）、`CFBundleVersion`（14 行，20）、`CFBundleExecutable`（10 行）、麦克风/语音权限说明（18–19 行）
- `Support/build-app`：输出写死 `app="$PWD/.build/OpenSkydive.app"`，拷贝的可执行文件是 `$bin/OpenSkydive`，图标/本地化在 `Support/build-icon` 与 `cp -R Support/Localization/*.lproj`
- `Package.swift`：`products` 里的可执行名 `OpenSkydive`
- `Assets/OpenSkydive.png`（图标源图，未随文本快照下载）

**步骤**

1. 只换显示名（菜单栏/关于里看起来不同）：改 `CFBundleName` 与 `CFBundleDisplayName` 即可。
2. 完全改名（`.app` 名、二进制名）：需要同步改 `Package.swift` 的 `product/target` 名（或只改 `Support/build-app` 的 `app` 路径与 `cp` 源名）；**同时改 `CFBundleIdentifier`**，否则 macOS 会沿用旧应用的身份、辅助功能和屏幕录制授权会错乱。
3. 换图标：替换 `Assets/OpenSkydive.png` 为新的正方形 PNG，重新 `Support/build-app`（`build-icon` 用 `sips` 生成 16–512 及 @2x 尺寸）。
4. 正式分发签名：`OPENSKY_SIGN_IDENTITY="Developer ID Application: xxx" Support/build-app`（脚本用 `${OPENSKY_SIGN_IDENTITY:--}`，不设就是 ad-hoc）。

**注意**

- 改了 Bundle ID 后系统权限（屏幕录制、辅助功能、麦克风）需要重新授权。
- 上游 README 明确声明这是独立开源项目、与 OpenAI 无隶属关系；改名换壳时别使用 OpenAI 的商标/素材，也保留 MIT 许可声明（`LICENSE`）。

---

## 5. 改代码要守的约定

1. **分层**：逻辑放 `AssistantCore`（不 import AppKit/SwiftUI，已核实 37 个文件里没有任何 UI 框架 import），界面/系统权限放 `OpenSkydive`。这样新逻辑才能被 `Support/swift-local test` 覆盖。
2. **所有用户可见字符串用 `L()`**：直接写中文只会在中文环境正常，其他语言会露出中文；且不符合现有风格。
3. **取消安全**：凡是 `Task` 里的异步步骤，都要像 `AgentServer.swift:321-341` 那样在关键点 `try Task.checkCancellation()`；状态机的"迟到回复不能生效"靠 `generation` / `requestID` 比对（`LiveLoop.swift` 中的 `invalidate()`），不要绕过它直接改 UI 状态。
4. **权限默认不降级**：不新增自动上传屏幕/音频；不把 token 写入磁盘；不把"预览"变成"自动执行"。现有模型是：用户确认 + 帧未过期 + 画面未变 + 焦点/目标应用核对（`MacDesktop`），缺一不可。
5. **服务端校验**：MCP 工具和视觉模型输出都不能只靠 JSON Schema / 提示词，服务端要手动 `guard`（`AgentServer.swift:391-399`、`Planning.swift` 是最佳模板）。
6. **测试跟随**：在 `Tests/AssistantCoreTests/` 加用例；文件命名 `XxxTests.swift`，用项目里已有的假设备/假时钟写法，不依赖真实屏幕。
7. **不引第三方包**：`Package.swift` 目前零依赖，保持零依赖能避免 `swift-local` 的离线参数（`--disable-automatic-resolution`）失效。
8. **注释风格**：现有代码注释多为英文、短句、解释"为什么"；新增代码尽量随大流，别写大段流水账。

---

## 6. 验证与测试清单

| 你改了什么 | 最少要跑什么 |
|---|---|
| 任意 `AssistantCore` 逻辑 | `Support/swift-local test`（或 `--filter 对应Tests`） |
| 文案 / 本地化 | `Support/build-app` → 打开应用切换中文/英文 |
| 模型接口 / 预设 | `Support/build-app` → 设置页选预设/填信息 → 任务助手离线模拟 → 测试窗口实拍一帧 |
| MCP 工具 / schema | `Support/build-app` → `Support/check-agent`；外部客户端重连后 `tools/list` 能看到 |
| 本机语音口令 | `Support/swift-local test --filter LiveLoopTests` → `Support/test-window` + 实时协作 |
| 权限 / 步数 / 时限 | 对应 `TaskLoopTests` / `LiveLoopTests` / `DesktopPolicyTests` + 界面文案核对 |
| 界面 | `Support/build-app` 实机点一遍，并确认 Esc 停止、⌘1/⌘0 切窗仍正常 |
| 整个包 | `Support/swift-local test && Support/build-app && Support/check-live` |

---

## 7. 没有 Mac：用 GitHub Actions 构建

把仓库推到 GitHub 后，加一个 `.github/workflows/macos-build.yml` 即可云端出包（runner 自带 Xcode 16 / Swift 6）：

```yaml
name: macOS build

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  build:
    runs-on: macos-15
    steps:
      - uses: actions/checkout@v4
      - name: Show Swift version
        run: swift --version
      - name: Run tests
        run: Support/swift-local test
      - name: Build app
        run: Support/build-app
      - name: Zip app
        run: ditto -c -k --keepParent .build/OpenSkydive.app OpenSkydive-app.zip
      - uses: actions/upload-artifact@v4
        with:
          name: OpenSkydive-app
          path: OpenSkydive-app.zip
```

下载解压后首次打开若被 Gatekeeper 拦住（未公证的 ad-hoc 签名）：

```bash
xattr -dr com.apple.quarantine OpenSkydive.app
open OpenSkydive.app
```

> 注意：Actions 也需要 `chmod +x` 脚本（仓库里 `Support/build-app` 等本来就有执行位，clone 后应保留；若丢失执行 `chmod +x Support/build-app Support/swift-local Support/build-icon`）。签名证书需要另配 Secrets，仅自用的话 ad-hoc 足够。

---

## 8. 常见坑与注意事项

- **别直接 `swift build`**：用 `Support/swift-local`，否则 `.build` 缓存、HOME、keychain 行为与项目预期不一致。
- **`build-app` 需要 `Assets/OpenSkydive.png`**：文本快照里没有该文件，请在完整 clone 的仓库里构建。
- **改了 Bundle ID 一定重新授权**：屏幕录制/辅助功能/麦克风按 Bundle ID 记。
- **设置不持久化是特性不是 bug**：token 只在内存，重启应用要重填；这是上游刻意设计。
- **模型接口只接受 https 或回环 http**，且 URL 不能带 query（`ChatPlanner.swift:20-35`），别把 `?api-version=...` 这类参数留在 URL 里。
- **不要把「指向」和「点击」混在一起**：前者只标记，后者才进入确认后执行的流程。
- **加新动作类型是跨 4 个文件的小工程**（`Planning` / `DesktopPolicy` / `AgentAccess` / `MacDesktop`），还要补演练窗口与测试；只加口令前缀只需动 `LiveLoop.local()`。
- **MCP 的 `lastTool`、状态文案是中文写死的**（`AgentServer.swift:293`），不是本地化字符串，改工具时顺手维护即可。
- **行号会漂**：本指南引用的行号基于 2026-12-21 拉取的 `main` 快照；上游一更新，请以符号名（函数名/枚举名）为准，用编辑器搜索定位。

---

### 附：常用搜索关键词

```text
想找 MCP 工具        → grep "opensky_" Sources/OpenSkydive/AgentServer.swift
想找模型预设         → grep "Preset(" Sources/OpenSkydive/ModelSettings.swift
想找本机口令         → grep -n "hasPrefix" Sources/AssistantCore/LiveLoop.swift
想找界面文案         → grep -rn "L(\"" Sources | head
想找权限/步数限制    → grep -rn "limit\|maxActions\|timeout\|seconds(120)" Sources
想找打开 App 白名单  → grep -n "case " Sources/AssistantCore/QuickLaunch.swift
```
