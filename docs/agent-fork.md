# Zotero Agent 增强版

这个分支基于 [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) 独立维护。主要改动在 `plugin/`，MCP 服务和 `zotero-cli` 继续使用上游发行版。

## 安装和回退

1. 安装 Zotero 7 或更高版本、Node.js 和 [zotero-cli](cli.md)。本次在 Windows 上用 Zotero 10 验证。
2. 备份 Zotero 配置目录，保存草稿，等待正在回答的会话结束。增强版和原版使用同一个插件 ID，安装时会互相替换。
3. 从 [Releases](https://github.com/realihang/zotero-mcp/releases) 下载所需版本的 `zotero-agent.xpi`，在 Zotero 的「工具 → 插件 → 齿轮 → 从文件安装插件」中选中它。
4. 在插件管理器里核对版本。需要固定版本时，关闭此插件的自动更新。要回退，按同样步骤安装旧版 XPI。回退插件不会恢复已删除的记录。

上游 Python 包里的 `zotero-cli plugin` 会定位到随包附带的版本。安装增强版时请使用本仓库下载的 XPI。

## [0.18.18](https://github.com/realihang/zotero-mcp/releases/tag/v0.18.18)

- 在回答下点「追问」，可以在独立小窗里连续提问。选中文字时只带上选区，否则带上本轮问答。关闭小窗会清空临时内容，主线不增加消息。
- Codex、Claude Code 和 Antigravity 支持在回答过程中追加引导。Claude Code 和 Codex 需要桥接程序声明支持，Antigravity 需要 1.5.0 或更新版本。Fast 仍限符合条件的 Codex 订阅。
- Claude Code 可选择「本机配置」，从 `~/.claude/settings.json` 一起读取 HTTPS 接口地址、模型和凭据。公开版需要手动选择此项。
- Antigravity 的追问、笔记润色和选区翻译使用独立受限进程。服务端或命令行工具可能保留自己的记录。
- 在对话正文上按住 Ctrl 滚动可缩放文字和公式，Ctrl+0 复位。输入框宽度跟随正文，按钮大小保持不变。
- 「当前文章」列表也能改标题、删除对话和复制可用的终端续聊命令。相同文章下的不同问题会先按问题拟题，手动标题优先。
- 「添加到笔记」按文章追加，没选文章时按会话保存。润色失败会保存原问答。可从「当前文章」打开关联笔记。多行矩阵公式在流式输出时也能正确显示。

## 0.18.10

- 标签切换会保留各自的阅读位置和草稿。从历史记录打开时定位到最新消息。关闭标签保留历史，后台回答可以继续。
- 阅读论文时，历史顶部会列出引用这篇论文的会话。多篇论文的比较会出现在每篇相关论文下。回到文献库时只显示全部对话。
- 标题优先采用具体主题，过滤助手角色描述和通用提示词。可以通过侧边标记跳转到某轮对话。
- 点击回答中的本地图片，在独立窗口查看原图。缩略图和独立窗口都能复制原图，窗口内支持 Ctrl+C 或 Cmd+C。
- 支持已登录的 Antigravity CLI、符合条件的 Codex 订阅 Fast 模式和 Windows 本机听写。支持引导的 Codex 桥接程序可以在回答期间接收补充要求。
- 编辑或撤销会在确认后移除本地选中问题及后续消息，原问题回到输入框。重新发送时会开启新的智能体会话，并附上保留的部分上下文。删除和回退仅影响侧栏记录，已做的文件修改不会撤销。

## 维护方式

`main` 保存通过验证的稳定版本，日常迭代使用 `dev`。每次发布前在 `plugin/` 下用 Node.js 24 或更新版本执行以下命令。

```sh
npm ci
npm run typecheck
npm run build
```

版本号在 `plugin/addon.json`。固定待发布的 `dist/zotero-agent.xpi` 后，用 `node scripts/release-updates.mjs v0.18.18 --xpi dist/zotero-agent.xpi` 生成本次更新清单。下一版替换标签和版本号。将同一份 XPI 上传至对应 GitHub Release，再下载验证 SHA-256。重新打包可能改变压缩文件的校验值。

需要向上游贡献时，从最新的 `upstream/main` 单独创建 `feature/*` 分支，只带入该功能需要的代码、文档和测试。合入上游改动时，先在 `dev` 验证插件兼容性、更新地址和发布配置。
