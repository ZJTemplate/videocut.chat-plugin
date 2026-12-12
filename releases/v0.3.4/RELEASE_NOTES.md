# videocut.chat 0.3.4

- 首次本地剪辑时用 `saycut_preflight` 检查登录、权益、渲染资源和所选样式。只有自动字幕任务才检查识别依赖和模型。
- 安装器自动选择当前版本，生成 `run.py`，补装或升级时保留账户和已启用的本地识别配置。
- 修复代理网络下官方下载地址被误拒的问题。区分登录失效、权益不足、资源和证书错误。
- 可自愿分享首次使用诊断，默认关闭。详情见[安装与隐私说明](https://github.com/ZJTemplate/videocut.chat-plugin/blob/v0.3.4/docs/INSTALL.zh-CN.md)。

[安装指南](https://github.com/ZJTemplate/videocut.chat-plugin/blob/v0.3.4/README.md#快速开始) · [接入指南](https://github.com/ZJTemplate/videocut.chat-plugin/blob/v0.3.4/docs/INTEGRATIONS.zh-CN.md)

原始 ZIP 包含 skill 和样式预览。使用本地 MCP 请从仓库运行安装器，加载生成的配置并重启会话。旧版 `license_validated=false` 已改为 `license_check=not_checked`。
