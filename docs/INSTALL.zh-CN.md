# 安装、授权与升级

[返回 README](../README.md) · [宿主接入](INTEGRATIONS.zh-CN.md)

## 安装本地工具

要求 Python 3.11+、一个已有的素材目录，以及用于渲染授权的平台账户。当前版本为 **0.3.5**，[安装包和校验文件](../releases/v0.3.5/) 随仓库分发，未发布到 PyPI。

```bash
git clone https://github.com/ZJTemplate/videocut.chat-plugin.git
cd videocut.chat-plugin
python3 scripts/verify_release.py
python3 scripts/install_isolated.py \
  --allow-root "/你的素材目录" \
  --download-resources --asr --download-model
```

启用本地语音识别时，建议使用 Python 3.11。如果当前解释器是 Python 3.15 或更高版本，安装器会优先查找已安装的 3.11、3.12、3.13 创建新环境，找不到时再尝试当前解释器。已有隔离环境会继续复用。

`--allow-root` 指定允许读取的媒体目录，可重复传入；不是安装目录。安装器在 `~/.local/share/saycut-plugin` 创建私有 Python 环境，不修改全局 Python。

`--download-resources` 下载版本固定的本地运行时、FFmpeg / ffprobe、特效与字体，不上传用户素材。通常无需单独安装系统 FFmpeg。上述命令会安装识别依赖和模型。已有字幕时可去掉 `--asr --download-model`。安装器自动选择当前版本的 wheel。

安装器输出 `launcher`（本机命令入口）、`integrations`（宿主配置）、私有 Python 和配置路径。默认入口是 `~/.local/share/saycut-plugin/run.py`。下文的 `<launcher>` 请替换为安装器输出的路径。例如：

```bash
python3 ~/.local/share/saycut-plugin/run.py account status
```

用 [接入文档](INTEGRATIONS.zh-CN.md) 加载本机生成的配置或插件。无需运行 `template` 等底层命令，也不要把包名当作视频或工程路径。

## 可选诊断

默认不分享本地诊断。若愿意帮助定位首次使用问题，可主动在安装时加入 `--share-diagnostics`。平台会根据登录会话关联账户编号，记录操作系统类型、插件版本、已授权后的预检失败、渲染开始与结果、错误类别和接收时间。每类首次报告会去重，除渲染开始外通过企业微信通知运营人员。诊断不包含素材、文件路径、字幕、设备名称或原始日志。重新运行安装命令加 `--no-share-diagnostics` 并重新打开宿主即可停止后续分享。该选项独立于平台首次授权激活通知。

## 账户授权

本地渲染登录：

```bash
python3 "<launcher>" account login
python3 "<launcher>" account status
```

在浏览器里由账户持有人确认授权。已有有效连接无需重复登录；授权成功也不代表账户已开通所有付费样式或本地渲染权益。

本地工具需要调用云端渲染或远端编辑库时，另行开通云端授权：

```bash
python3 "<launcher>" account login --cloud
```

云端上传和处理需明确同意，调用时传入 `allow_cloud_processing: true`。费用与额度以当前能力查询和任务结算结果为准。本地 SDK 授权不能代替云端消费授权。

## 首次渲染

```bash
python3 "<launcher>" call saycut_preflight --json '{"transcribe":true}'
```

从语音识别字幕用 `true`，已有字幕用 `false`。按返回的 `message` 和 `next_action` 补齐缺失项。登录链接来自 `saycut_account_login`，由本人确认，再用 `saycut_account_complete_login` 完成授权。终端 `account login` 自动等待确认。

预检通过后，可对助手说「用这段视频的语音生成中文字幕，在本地导出 MP4，检查成片再发给我」。预检不渲染，也不验证实际素材与证书。只有任务成功并拿到成片才算完成。需要确认基础依赖时运行 `python3 "<launcher>" doctor --check`。

### 已有 SRT 的调用示例

先把 SRT 正文传给 `saycut_parse_subtitles`，例如 `{"format":"srt","content":"1\n00:00:00,000 --> 00:00:02,000\n你好\n"}`。把返回的 `captions` 数组放入 `saycut_render_video` 的同名参数。下例省略了空的可选字段。

```json
{
  "path": "/你的素材目录/demo.mp4",
  "captions": [{"id":"caption_0","start":0,"end":2,"text":"你好"}],
  "style_id": "style/soft-fade-in",
  "idempotency_key": "demo-srt-001"
}
```

样式从可用列表选择，每次新任务使用新的幂等键。用返回的 `job_id` 调用 `saycut_get_job`，等待任务完成。

## 从旧版本升级

1. 在克隆的仓库执行 `git pull --ff-only`，再执行 `python3 scripts/verify_release.py`。
2. 重新运行上面的安装命令，使用 `0.3.5` wheel 和原素材目录。安装器保留现有账户配置，按新 wheel 建立独立环境。
3. 用新生成的 `<integrations>` 配置替换宿主中 videocut.chat 对应的旧条目，保留其他 MCP 服务配置。
4. 已安装插件的宿主还需从新的 `<integrations>/plugins/videocut-chat` 更新插件；直接安装 skill 文件夹的用户需更新整个文件夹及其 references / assets。
5. 重新打开会话，确认插件版本为 `0.3.5`，并再次调用 `saycut_capabilities`。

GitHub 更新不会自动替换宿主缓存。不要直接修改 `~/.codex/plugins/cache` 中的文件。只更新服务端也不会改变本机 skill 版本。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 找不到 `saycut_*` 工具 | 检查宿主是否加载生成的配置，确认使用私有 Python 的绝对路径，重新打开会话 |
| 提示需要 FFmpeg | 先运行私有解释器的 `setup-resources`，检查是否已配置 SDK 私有媒体工具 |
| 本地识别不可用 | 重新安装时加入 `--asr --download-model`，或提供带时间码的字幕文件 |
| `login_required` | 通过 `account login` 完成授权 |
| `asr_not_configured` | 提供 SRT，或用安装器补装识别模型并重新加载生成的配置 |
| `entitlement_required` | 查看账户状态并确认对应权益；重复登录不会自动开通权益 |
| `insufficient_scope` | 需要云端操作时执行 `account login --cloud` |
| 授权续期失败 | 查询 `saycut_keeper_status` 和账户状态，按实际错误恢复网络或授权 |
| 安装后仍显示旧版 | 更新宿主中的插件来源或 skill 文件夹；重启宿主并检查加载路径 |

首次下载需要网络。本地渲染仍需有效 SDK 授权，不能把“素材不上传”等同于“永不联网”。
