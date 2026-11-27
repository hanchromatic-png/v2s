# v2s（观影 / F1 极简低延迟 Fork 版）

> [!NOTE]
> **原项目与原作者致谢**
> 本仓库基于 **[Peifan Li (@franklioxygen)](https://github.com/franklioxygen)** 开发的开源项目 **[franklioxygen/v2s](https://github.com/franklioxygen/v2s)**（MIT 协议）二次定制。应用的核心架构、系统音频捕获以及 Apple Speech / Translation 本地识别与翻译框架均归原作者所有。

## 本 Fork 的修改内容与作用

针对在 macOS 上使用原生 Apple TV App 等播放器观看**电影与 F1 赛事直播**的场景进行了专项优化：

| 修改内容 | 具体作用 |
| --- | --- |
| **自动隐藏左侧控制栏、右侧滚动条，并移除四周细白边框** | 消除观影时的界面遮挡与视觉干扰，隐藏时自动穿透鼠标点击；需要拖动、缩放或关闭时，将鼠标移至字幕左/右边缘附近即可平滑浮现。 |
| **电影字幕风格静音清屏** | 正常观看时只显示当前字幕，不再将历史灰字常驻堆叠在画面上；无人说话时字幕与背景框一起平滑淡出清屏（需要回看时仍可在右边缘向上滚动或打开文稿查看完整记录）。 |
| **缩短单句停留时长（0.9–3.0 秒）** | 将原版最长 6.2 秒的停留时间压缩到 0.9–3.0 秒，防止上一句台词在电影切镜头或快节奏解说时长时间滞留画面。 |
| **关闭半句草稿闪烁，等待终稿译文直出** | 避免低精度预览模型在说话中途频繁跳字改写，也不再先闪出未翻译英文再切换中文，让字幕出现更稳、更干净。 |
| **大幅压缩停顿与长句出字延迟** | 将 VAD 快速提交上限从 28 字符放宽到 200 字符；支持无句号停顿 ~0.4 秒直接提交（不再死等系统 `isFinal`）；连说多句时立刻切出前一句；无句号长句切分阈值从 160 字符降到 52 字符（优先在逗号/分号处切开），显著缓解 F1 连珠炮解说和电影长独白的延迟。 |
| **首次启动自动录入 120+ 条 F1 专业术语表** | 内置进站策略、旗帜、安全车、轮胎、赛道术语及现役车队与车手名；同时喂给 Apple Speech 提升英文人名/术语识别率，并在译后修正专有名词，且刻意避开了电影常用词（如单独的 `box`、`hard`、`soft`）防止误替换。 |

---

<p align="center">
  <img src="Assets.xcassets/AppIcon.appiconset/AppIcon-256.png" alt="v2s 应用图标" width="256" height="256">
</p>

<p align="center">
  <strong>macOS 上适用于会议、通话、直播和视频的实时双语字幕。</strong>
</p>

<p align="center">
  v2s 可以将麦克风输入或指定应用的音频转换成简洁的双行字幕条，让你在不离开当前屏幕的情况下，一边听原语言，一边看目标语言字幕。
</p>

<p align="center">
  <a href="https://franklioxygen.github.io/v2s/">官网</a>
  ·
  <a href="README.md">English Doc</a>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/b65167ee-ae7e-4e37-8316-ebd200ae89a7" alt="Mar-20-2026 11-08-59">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/449039ee-c329-426e-a55b-ab6660c56ca7" alt="Screenshot 2026-03-25 at 1 10 39 PM" width="500">
</p>

## 功能特性

- **菜单栏常驻应用**：启动后常驻于 macOS 菜单栏，随时可打开和控制字幕。
- **双语字幕悬浮条**：第一行显示翻译结果，第二行显示原始语音文本，便于快速对照。
- **灵活的音频输入**：既可使用麦克风，也可只捕获某个正在运行的 macOS 应用音频。
- **语音转写**：基于 Apple Speech 框架，优先使用本地语音识别。
- **本地翻译**：基于 Apple Translation 框架进行翻译处理。
- **AI 摘要**：基于 Apple Intelligence 对字幕记录进行智能摘要；当 Apple Intelligence 不可用时，自动回退到本地提取式摘要，同样可以快速掌握对话要点。
- **可调节的字幕样式**：支持调整悬浮条样式，保证字幕在真实工作场景中依然清晰可读。

## 输入与字幕语言

v2s 会向 Apple 的 Speech 与 Translation 框架查询当前 Mac 支持的语言，因此语言选项会自动跟随系统与模型更新。界面会合并地区变体，但保留简体中文和繁体中文等有实际意义的文字变体。开始会话前，v2s 还会检查 Apple Translation 是否支持所选的源语言与目标语言组合。

## 隐私保护

- 无需账号，也没有云端后台、分析或遥测。
- v2s 没有云端后台，也不会把音频或字幕文本发送到自己的服务器。
- 翻译依赖 Apple 的本地 Translation 框架，部分语言包可能需要先在系统设置中下载。
- 语音识别优先使用 Apple 的本地模型；当某个语言存在本地模型时，v2s 会优先选用带本地模型的地区变体。
- 部分语言在特定 Mac 上没有本地模型（Intel Mac 以及新版 Speech 技术栈未覆盖的语言尤其常见），这些语言会走 Apple 的服务器识别：需要网络连接，受 Apple 服务配额限制，并会依据 Apple 的隐私条款将捕获的语音发送给 Apple。

## 快速开始

### 使用 Homebrew 安装

```bash
brew install --cask franklioxygen/v2s/v2s
```

发布版本使用 Developer ID 签名并通过了 Apple 公证，安装后可以直接打开。

如果之前手动安装过、`Applications` 里已经有 `v2s.app`，请加上 `--adopt`，让
Homebrew 接管现有副本，而不是因为无法覆盖而报错。

更新由应用内的更新器负责。如果希望改由 Homebrew 管理更新，可以运行
`brew upgrade --cask --greedy v2s`。

### 手动安装

1. 从 [Releases](https://github.com/franklioxygen/v2s/releases) 页面下载最新的 `.app.zip`。
2. 解压后将 `v2s.app` 移动到 `Applications` 文件夹。

### 首次运行

1. 启动 v2s，它会以图标形式出现在菜单栏中。
2. 选择输入源：麦克风或某个正在运行的应用。
3. 选择输入语言和字幕语言。
4. 点击 **Start**。

首次使用时，v2s 会请求以下权限：

- **Speech Recognition**：用于将音频转写为文本。
- **Microphone**：当输入源为麦克风时需要。
- **Audio Capture**：当输入源为其他应用时需要。

## 环境要求

- 语音转写和翻译功能需要 macOS 26 或更高版本
- 支持 Apple 芯片和 Intel Mac；可用的语音语言以及能否在本地识别，取决于具体 Mac 和所选语言。

## 从源码构建

```bash
git clone https://github.com/franklioxygen/v2s.git
cd v2s
open v2s.xcodeproj
```

也可以直接使用终端构建：

```bash
xcodebuild -project v2s.xcodeproj -scheme v2s -configuration Debug build
```

如需专门为 Intel Mac 构建：

```bash
swift build -c release --arch x86_64
```

## 许可证

MIT — 原项目作者：[Peifan Li (@franklioxygen)](https://github.com/franklioxygen)（[franklioxygen/v2s](https://github.com/franklioxygen/v2s)）。
