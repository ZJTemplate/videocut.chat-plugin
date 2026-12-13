<div align="center">

# videocut.chat

**用自然语言剪辑，交付视频与可编辑工程。**

面向 Agent 的视频工具，支持字幕、花字、时间轴编辑与本地 / 云端渲染。

[![Release](https://img.shields.io/github/v/release/ZJTemplate/videocut.chat-plugin?color=16875d)](https://github.com/ZJTemplate/videocut.chat-plugin/releases/latest)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)](docs/INSTALL.zh-CN.md)
[![MCP](https://img.shields.io/badge/MCP-stdio%20%7C%20HTTP-555555)](docs/INTEGRATIONS.zh-CN.md)

[快速开始](#快速开始) · [效果预览](#效果预览) · [接入文档](docs/INTEGRATIONS.zh-CN.md) · [更新记录](CHANGELOG.md) · [在线剪辑](https://videocut.chat)

</div>

在 Codex、Claude、Cursor、Qwen Code 或 WorkBuddy 中描述剪辑需求，由工具处理素材、字幕和渲染；也可以通过 MCP、REST 或 n8n 把同一套能力接入业务流程。输出 MP4，并在所选渲染后端支持时保留工程，继续修改字幕、样式和时间轴。

## 效果预览

| 柔和淡入 · Soft Fade In | 滑动打字 · Slide Typewriter | 逐词放大 · Word Zoom |
| :---: | :---: | :---: |
| ![柔和淡入](plugins/videocut-chat/skills/videocut-chat-video/assets/previews/SoftFadeIn.webp) | ![滑动打字](plugins/videocut-chat/skills/videocut-chat-video/assets/previews/SlideTypewriter.webp) | ![逐词放大](plugins/videocut-chat/skills/videocut-chat-video/assets/previews/WordZoom.webp) |

预览来自官方样式资源，随 skill 一起分发。实际可用样式及账户权限以工具查询结果为准。用户按中英文名称和效果选择，内部模板映射由 SDK 处理。

## 核心能力

| 能力 | 交付内容 |
| --- | --- |
| 字幕与花字 | 语音识别、SRT / VTT / ASS 导入、样式预览，以及颜色、字号、位置调整 |
| 视频编排 | 组合素材、修改字幕和时间轴，保存可继续编辑的项目修订版 |
| 本地渲染 | 在已授权的本机运行时导出 MP4；媒体默认留在本机 |
| 本地预览与检查 | 选取几秒导出预览，检查成片能否完整解码、时长、尺寸和帧率，提示音轨缺失和竖屏字幕遮挡风险 |
| 云端渲染 | 用户同意上传后提交任务，查询进度并下载结果；按账户权益和用量结算 |
| 网页微调 | 获取支持的工程交接链接，或把本地工程包导入 [网页编辑器](https://edit.videocut.chat) |
| 工作流接入 | stdio / HTTP MCP、REST，以及可导入的 n8n 工作流 |

## 快速开始

仓库版本为 **[v0.3.5](releases/v0.3.5/)**。本地安装需要 Python 3.11+；渲染需要平台账户及对应权益。安装器可下载私有 FFmpeg / ffprobe，无需先安装系统 FFmpeg。

### 1. 选择字幕来源

如果已经在助手里安装了 skill，可以直接说「请检查本地剪辑环境，帮我给这个视频自动加中文字幕」。首次使用时，助手会引导你确认素材目录、下载模型并完成授权。

手动安装时，先进入仓库。下面以 macOS / Linux 为例。

```bash
git clone --depth 1 https://github.com/ZJTemplate/videocut.chat-plugin.git
cd videocut.chat-plugin
python3 scripts/verify_release.py
```

**从视频语音生成字幕**，用下面这条命令安装本地识别模型。请把路径换成视频所在的已有目录。

```bash
python3 scripts/install_isolated.py --allow-root "/你的素材目录" --download-resources --asr --download-model
```

**已有 SRT、VTT 或 ASS 字幕**，省去 `--asr --download-model` 即可。

### 2. 登录并检查

```bash
python3 ~/.local/share/saycut-plugin/run.py account login
python3 ~/.local/share/saycut-plugin/run.py call saycut_preflight --json '{"transcribe":true}'
```

在浏览器确认登录。已有字幕时把 `true` 改成 `false`。预检返回 `ready` 和下一步提示。已登录无需重复授权。

按[宿主接入说明](docs/INTEGRATIONS.zh-CN.md)加载安装器生成的配置或插件，重开会话。原始 ZIP 仅提供 skill 和预览，安装器会为本机生成 MCP 配置。

只使用云端时，直接连接 [云端 MCP](docs/INTEGRATIONS.zh-CN.md#云端-mcp) 并完成 OAuth 授权。

### 3. 开始剪辑

向已接入工具的 Agent 提出具体需求，例如：

> 给这个视频加中文字幕，先展示三种可用样式。选好后在本地渲染，返回 MP4 和可编辑工程。

> 把第二句字幕放大 20%，其余保持原样。先给我看第 4 到 9 秒，确认后再导出全片并检查音轨。

> 我同意上传这个视频进行云端处理。生成字幕视频，完成后提供可用的网页微调入口。

工具会返回任务 ID；任务成功后才有可下载的成片。云端自定义字幕、工程导出和网页交接能力以 `saycut_capabilities` 与任务返回值为准。

## 接入方式

| 使用场景 | 入口 |
| --- | --- |
| Codex / Claude / Cursor / Qwen Code | [本地 MCP 与 skill 配置](docs/INTEGRATIONS.zh-CN.md#本地-mcp-与-skill) |
| WorkBuddy | [自定义 MCP 接入](docs/INTEGRATIONS.zh-CN.md#workbuddy) |
| 支持 HTTP MCP 的客户端 | [云端 MCP 与 OAuth](docs/INTEGRATIONS.zh-CN.md#云端-mcp) |
| 脚本和业务服务 | [REST API](docs/INTEGRATIONS.zh-CN.md#rest-api) |
| n8n 自动化 | [连接检查与云端渲染示例](examples/n8n/README.md) |

## 文档

- [安装、授权与升级](docs/INSTALL.zh-CN.md)
- [接入配置与常用工具](docs/INTEGRATIONS.zh-CN.md)
- [字幕样式与参数](plugins/videocut-chat/skills/videocut-chat-video/references/caption-styling.md)
- [版本变更](CHANGELOG.md) · [下载与校验文件](releases/v0.3.5/)

本地渲染需要 SDK 授权；云端处理需要单独的云端授权。服务端更新与本地 skill 安装包分别发布，旧安装需按升级文档更新。本仓库未声明开源许可证，运行时与平台服务的使用受相应授权约束。

## 问题反馈

通过 [GitHub Issues](https://github.com/ZJTemplate/videocut.chat-plugin/issues) 提交复现步骤、操作系统、插件版本及脱敏错误信息。请勿附带账户凭据或私有素材。
