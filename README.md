<!-- mcp-name: io.github.54yyyu/zotero-mcp -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/logo-light.svg" width="96" height="96" alt="Zotero MCP logo">
  </picture>
</p>

<h1 align="center">Zotero MCP: Chat with your Research Library in Claude, ChatGPT, and more</h1>

## Zotero Agent 增强版

这是基于 [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) 独立维护的分支，改进集中在 [Zotero 聊天侧栏](plugin/)。你可以让智能体在后台总结一篇论文，切到另一个标签讨论实验结果，再切回来接着看刚才那一段。

**[下载最新版 XPI](https://github.com/realihang/zotero-mcp/releases/latest/download/zotero-agent.xpi)** · [历史版本](https://github.com/realihang/zotero-mcp/releases) · [安装与回退](docs/agent-fork.md) · [English guide](docs/chat-plugin.md)

### [0.18.18](https://github.com/realihang/zotero-mcp/releases/tag/v0.18.18) 功能一览

| 功能 | 使用方法 |
| --- | --- |
| 多会话标签 | 点顶部的 **＋** 新建对话。切换标签保留各自的阅读位置和草稿，从历史记录打开则跳到最新消息。关闭标签后仍能从历史找回已保存的对话。 |
| 后台回答 | 切换对话时，原会话继续生成。历史列表会标出哪些对话正在回答、哪些在等待授权。 |
| 独立追问 | 点回答下的「追问」打开小窗，可连续提问。选中文字时只带上选区，否则带上本轮问答。关闭后清空小窗，主线不增加消息。 |
| 对话笔记 | 「添加到笔记」会按论文追加到同一份笔记，没选论文时按会话保存。智能体润色失败时会保留原问答。可在「历史记录 → 当前文章」打开关联笔记。 |
| 阅读缩放与公式 | 在正文上按住 `Ctrl` 滚动，文字和公式可缩放至 70%–200%，按 `Ctrl+0` 复位。输入框跟随正文宽度。修复了多行矩阵公式在回答过程中显示为源码的问题。 |
| 按论文查找对话 | 打开论文后，历史列表上方的「当前文章」显示相关对话。对比多篇论文的对话会出现在每篇被引用的论文下。回到文献库后只显示「全部对话」。 |
| 对话标题 | 自动命名会过滤通用的助手介绍和提示词模板，优先显示具体任务、论文或图表编号，例如「图 1 中文翻译」。手动命名的标题会保留。 |
| 轮次导航 | 悬停在侧边刻度上预览问题和回答，点击跳转。回答结束或停止后，可以编辑或撤销已发送的问题。 |
| 图片查看与复制 | 点击缩略图或链接，在独立窗口查看会话工作目录中的 PNG、JPEG 或 WebP 图片。点「复制为图片」或在图片窗口按 `Ctrl+C` / `Cmd+C`，按原分辨率复制。 |
| 三栏布局 | 同时打开 PDF、笔记和聊天时，侧栏会按可用宽度收窄，尽量让发送按钮保持可见。关闭笔记后恢复原宽度。 |
| Windows 本地听写 | 点击麦克风开始说话，再点一次结束。识别结果填入输入框，修改确认后手动发送。 |

### 智能体接入与交互

- 使用 **Antigravity 订阅**时，先安装 Antigravity CLI，在终端运行 `agy acp --login` 登录，然后在侧栏选择 Antigravity。
- 使用 Codex 订阅登录后，如果当前模型和会话支持，可在模型菜单中开启 **Fast**。推理强度可以单独调整，Fast 可能消耗更多订阅额度。
- **回答中引导** 支持具备引导能力的 Codex 和 Claude Code 桥接程序，以及 Antigravity CLI 1.5.0 或更新版本。回答过程中输入补充要求，例如「只比较两篇论文的实验设计」，点击「引导」或使用发送快捷键。
- **Claude Code** 可选择「本机配置」，从自己的 `~/.claude/settings.json` 一起读取 HTTPS API 地址、模型和凭据。
- 追问、笔记润色和选区翻译会消耗所选智能体的额度。Antigravity 使用独立受限进程处理这些请求，命令行工具可能保留自己的记录。

> **编辑和撤销只影响侧栏历史。** 选择「编辑问题」或「撤销到此处」并确认后，该问题及后续消息会从本地对话中移除，原问题回到输入框。再次发送会开启新的智能体会话并带上部分保留的上下文，可能额外消耗 token。原智能体会话和已经写入的笔记、文件都会保留。

### 安装增强版

准备好 Zotero 7 或更高版本、Node.js 和 [`zotero-cli`](docs/cli.md)。增强版与上游插件共用 ID，安装会替换原版，建议先备份 Zotero 配置目录。

从本仓库下载 [`zotero-agent.xpi`](https://github.com/realihang/zotero-mcp/releases/latest/download/zotero-agent.xpi)，在 Zotero 中选择「工具 → 插件 → 齿轮 → 从文件安装插件」。上游 Python 包中的 `zotero-cli plugin` 会指向随包附带的原版。

**Independent Zotero Agent fork.** Use the [XPI from this fork](https://github.com/realihang/zotero-mcp/releases/latest/download/zotero-agent.xpi) for the enhanced panel. Installing it replaces the upstream plugin with the same ID. [Plugin guide](docs/chat-plugin.md).

---

<p align="center">
  <b>Your Zotero library, in every AI agent.</b><br>
  Search, read, cite and annotate your papers from Claude, ChatGPT, Codex, Cursor, or a chat panel inside Zotero.
</p>

<p align="center">
  <a href="#quick-start">Install</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#zotero-agent-chat-inside-zotero">Zotero Agent</a> ·
  <a href="https://discord.gg/BvgjbcBUqg">Discord</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/zotero-mcp-server/"><img src="https://img.shields.io/pypi/v/zotero-mcp-server?color=cc2936&label=PyPI" alt="PyPI version"></a>
  <a href="https://pepy.tech/projects/zotero-mcp-server"><img src="https://img.shields.io/pepy/dt/zotero-mcp-server?color=cc2936&label=downloads" alt="Downloads"></a>
  <a href="https://discord.gg/BvgjbcBUqg"><img src="https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/54yyyu/zotero-mcp/blob/main/LICENSE"><img src="https://img.shields.io/github/license/54yyyu/zotero-mcp?color=555" alt="MIT license"></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/hero-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/hero-light.webp">
    <img src="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/hero-light.webp" width="900" alt="Zotero with &quot;Attention Is All You Need&quot; open on page 4. The Zotero Agent panel on the right explains why the dot products are scaled by the square root of d_k, with page citations; clicking one has highlighted the cited sentence in the PDF.">
  </picture>
  <br>
  <sub>Zotero Agent explaining a paper with page citations. A click on a citation opens the page and flashes the cited sentence.</sub>
</p>

**Zotero MCP** connects your [Zotero](https://www.zotero.org/) research library with [ChatGPT](https://openai.com), [Claude](https://www.anthropic.com/claude), and other AI assistants (e.g., [Cherry Studio](https://cherry-ai.com/), [Chorus](https://chorus.sh), [Cursor](https://www.cursor.com/)) via the [Model Context Protocol](https://modelcontextprotocol.io/introduction). Search your library, read and annotate papers, add and organize items, and find research by meaning.

> **Not affiliated with Zotero:** this is an independent, community-built project. It is not affiliated with, endorsed by, or sponsored by Zotero or the Corporation for Digital Scholarship. Zotero is a registered trademark of its owner.

> **AI agents:** read [docs/for-agents.md](https://github.com/54yyyu/zotero-mcp/blob/main/docs/for-agents.md) first. It covers which route to use, setup, and the commands in one place.

## Three ways in

The upstream package provides the server and CLI. Download this fork’s Zotero Agent separately.

| | **MCP server** | **`zotero-cli` + agent skill** | **Zotero Agent** |
|---|---|---|---|
| **For** | Chat apps that speak MCP but have no shell: Claude Desktop, ChatGPT, Cherry Studio, Chorus | Agents with a shell: Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Amp, OpenCode | Chatting inside Zotero, next to the PDF you are reading |
| **How** | `zotero-mcp setup` | `zotero-mcp install-skill` | [Download the XPI](https://github.com/realihang/zotero-mcp/releases/latest/download/zotero-agent.xpi) and install it in Zotero |
| **Why** | Works in any MCP client | 98 tokens in context until it is needed, instead of ~8k | Knows the item, page and selection you have open; answers link to pages |
| **Guide** | [Getting started](https://github.com/54yyyu/zotero-mcp/blob/main/docs/getting-started.md) | [CLI and agent skill](https://github.com/54yyyu/zotero-mcp/blob/main/docs/cli.md) | [Zotero Agent plugin](docs/chat-plugin.md) |

## What it does

- **Search** by title, author, tag, collection, full text, or meaning ([semantic search](https://github.com/54yyyu/zotero-mcp/blob/main/docs/semantic-search.md) with local, OpenAI, Gemini, or Ollama embeddings)
- **Read** metadata, BibTeX, full text, and page ranges of PDFs, with page images where text extraction garbles math, figures, and tables
- **Annotate**: highlights and area boxes placed on the exact words, figure, table, or equation; notes; PDF annotation extraction
- **Write**: add papers by DOI, URL, ISBN, BibTeX, or file (with open-access PDFs), manage collections and tags, merge duplicates
- **Local or web**: in local mode reads come straight from `zotero.sqlite`; writes go to the running Zotero 10+ or through the web API
- **Scite** citation tallies and retraction alerts (optional)

## Quick start

**1. Install** (Python 3.10+):

```bash
uv tool install zotero-mcp-server     # or: pip install zotero-mcp-server
```

> **New to the command line?** Try the community-built [Zotero MCP Setup](https://github.com/ehawkin/zotero-mcp-setup): a macOS GUI installer, one-click scripts for Mac and Windows, and a step-by-step guide.

**2. Enable Zotero's local API**: in Zotero 7+, open **Settings → Advanced** and tick *Allow other applications on this computer to communicate with Zotero*.

**3. Connect your assistant**:

<details>
<summary><b>Claude Desktop</b></summary>

```bash
zotero-mcp setup      # auto-configures Claude Desktop
```

or add the server by hand to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "zotero": {
      "command": "zotero-mcp",
      "env": { "ZOTERO_LOCAL": "true" }
    }
  }
}
```

</details>

<details>
<summary><b>Claude Code, Codex, Cursor and other agents with a shell</b></summary>

Teach the agent to drive `zotero-cli` (how its context cost compares: [below](#mcp-server-or-agent-skill)):

```bash
zotero-mcp install-skill
```

To use the MCP server with Claude Code, add the same `mcpServers` entry as above to `~/.claude.json`.
For Codex and the ChatGPT desktop app, see the [local stdio setup](https://github.com/54yyyu/zotero-mcp/blob/main/docs/getting-started.md#integrating-with-the-chatgpt-desktop-app-and-codex).

</details>

<details>
<summary><b>ChatGPT, Cherry Studio, Chorus, Autohand and other clients</b></summary>

See [Getting started](https://github.com/54yyyu/zotero-mcp/blob/main/docs/getting-started.md).

</details>

<details>
<summary><b>Zotero itself (the Zotero Agent chat panel)</b></summary>

Download [zotero-agent.xpi](https://github.com/realihang/zotero-mcp/releases/latest/download/zotero-agent.xpi). In Zotero, open **Tools → Plugins → gear → Install Plugin From File** and select the download. See the [plugin guide](docs/chat-plugin.md).

</details>

**4. Writes (optional)**: on Zotero 10+, run `zotero-mcp authorize-local` once and choose **Always Allow**. On older Zotero, add `ZOTERO_API_KEY` and `ZOTERO_LIBRARY_ID` to write through the web API.

Then ask things like *"Find papers in my library on attention mechanisms"*, *"Summarize the key findings of this paper"*, or *"Highlight the main claims of this PDF"*.

### Optional extras

The base install covers search, reading, annotations, and writes. Heavier features are extras:

| Extra | What it adds | Install command |
|-------|-------------|-----------------|
| `semantic` | Semantic search via ChromaDB, sentence-transformers, OpenAI/Gemini embeddings; PyMuPDF (AGPL), to read scanned PDFs' OCR layers | `pip install "zotero-mcp-server[semantic]"` |
| `pdf` | PDF outlines, page layout and page images (PyMuPDF, AGPL), EPUB annotations | `pip install "zotero-mcp-server[pdf]"` |
| `scite` | [Scite](https://scite.ai) citation tallies and retraction alerts (no account needed) | `pip install "zotero-mcp-server[scite]"` |
| `all` | Everything above | `pip install "zotero-mcp-server[all]"` |

Update any time with `zotero-mcp update`.

## MCP server or agent skill?

If your agent has a shell (Claude Code, Cursor, Codex, Windsurf, Gemini CLI, Amp, OpenCode …), one command teaches it to drive `zotero-cli`:

```bash
zotero-mcp install-skill
```

An MCP server sends every tool's schema on every request, before you type anything. The skill costs 98 tokens until the agent decides it is relevant:

| Route | In context | Paid |
|---|---:|---|
| MCP server, default profile (38 tools) | **7,891** | every request |
| MCP server, all tools (51) | 11,147 | every request |
| Agent skill, frontmatter only | **98** | always |
| Agent skill, body loaded | 2,991 | when it fires |
| Agent skill + full command reference | 8,312 | only if the agent opens it |

So the skill saves context before it is used, and on every request where Zotero is not needed. Once it fires and the agent reads the full reference, it costs about the same as the default MCP tools (8,312 against 7,891). Pick by client, not by cost: the MCP server when your client speaks MCP but has no shell (Claude Desktop, ChatGPT), the skill when it has a shell. Both share one config. Details: [CLI and agent skill](https://github.com/54yyyu/zotero-mcp/blob/main/docs/cli.md).

## Zotero Agent: chat inside Zotero

Use Claude Code, Codex, Antigravity, pi or OpenCode beside the PDF you are reading. The panel passes the current paper and page to the agent, which can use `zotero-cli` and cite pages with clickable Zotero links. See the [plugin guide](docs/chat-plugin.md) for setup and controls.

In this fork, switch tabs to keep your reading position and draft while replies continue in the background. Open a chat from History to see its latest message. A comparison appears under each paper it references.

Use the side markers to preview earlier turns, open figures in separate windows and copy them at full resolution. Windows dictation inserts an editable draft. Supported Codex sessions let you steer a running reply or choose Fast in the model menu. [Editing or undoing a question](docs/chat-plugin.md#while-the-agent-works) changes the panel's local history. Sending again starts a fresh agent session.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/library-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/library-light.webp">
    <img src="https://raw.githubusercontent.com/54yyyu/zotero-mcp/main/docs/assets/readme/library-light.webp" width="900" alt="Zotero's library view with a Deep Learning collection. The Zotero Agent panel answers which papers in the library trace how attention replaced recurrence, linking Bahdanau et al. 2015, Vaswani et al. 2017 and Devlin et al. 2019.">
  </picture>
</p>

## Documentation

| Guide | What's in it |
|---|---|
| [Getting started](https://github.com/54yyyu/zotero-mcp/blob/main/docs/getting-started.md) | Connecting Claude Desktop and Claude Code, VS Code / GitHub Copilot, ChatGPT, Cherry Studio, Chorus, Autohand, and other MCP clients |
| [Configuration](https://github.com/54yyyu/zotero-mcp/blob/main/docs/configuration.md) | Environment variables, local writes, web and hybrid modes, the SQLite read backend, global search, text extraction, command-line options |
| [Semantic search](https://github.com/54yyyu/zotero-mcp/blob/main/docs/semantic-search.md) | Embedding models, building and updating the index |
| [Tools](https://github.com/54yyyu/zotero-mcp/blob/main/docs/tools.md) | Every MCP tool, tool groups (`ZOTERO_MCP_TOOLSETS`), related items, PDF annotation extraction |
| [CLI and agent skill](https://github.com/54yyyu/zotero-mcp/blob/main/docs/cli.md) | `zotero-cli` command reference, `--json` output, `install-skill` |
| [Zotero Agent plugin](docs/chat-plugin.md) | The chat panel inside Zotero: install, first run, agents and sign-in, privacy |
| [Docker](https://github.com/54yyyu/zotero-mcp/blob/main/docs/docker-images.md) | Container images, runtime modes, and Docker Desktop MCP Toolkit |
| [Troubleshooting](https://github.com/54yyyu/zotero-mcp/blob/main/docs/troubleshooting.md) | Common problems and fixes |
| [For AI agents](https://github.com/54yyyu/zotero-mcp/blob/main/docs/for-agents.md) | One guide for an agent setting up or using Zotero MCP |

Website: [stevenyuyy.com/zotero-mcp](https://stevenyuyy.com/zotero-mcp/) · [Changelog](https://github.com/54yyyu/zotero-mcp/blob/main/CHANGELOG.md)

## Contributing

Issues and pull requests are welcome. Run the tests with `uv run pytest tests/`. A live integration test plan, meant to be run by Claude against a real library, is in [docs/integration-test-plan.md](https://github.com/54yyyu/zotero-mcp/blob/main/docs/integration-test-plan.md). Changes to the plugin in `plugin/` (AGPL-3.0) are accepted on the condition that the maintainer may also release them under other terms, including commercial ones.

Thanks to everyone who has contributed code, fixes, and ideas to Zotero MCP.

<p align="center">
  <a href="https://github.com/54yyyu/zotero-mcp/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=54yyyu/zotero-mcp&max=120&columns=18" width="720" alt="Contributors to Zotero MCP">
  </a>
</p>

<p align="center">
  <a href="https://star-history.com/#54yyyu/zotero-mcp&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=54yyyu/zotero-mcp&type=Date&theme=dark">
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=54yyyu/zotero-mcp&type=Date">
      <img src="https://api.star-history.com/svg?repos=54yyyu/zotero-mcp&type=Date" width="600" alt="Star history of 54yyyu/zotero-mcp">
    </picture>
  </a>
</p>

## Support

Zotero MCP is free and open source.

If it saves you or your lab time, sponsoring helps cover the unglamorous parts: Windows and WSL2 edge
cases, Zotero schema changes, group-library support, and the embedding/search infrastructure.

<a href="https://github.com/sponsors/54yyyu"><img src="https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub"></a> <a href="https://buymeacoffee.com/stevenyuyy"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black" alt="Buy Me a Coffee"></a>

**Labs and institutions:** the $50 and $200 tiers are meant to be expensable, and include priority
triage on the issues affecting your workflow.

## License

The MCP server and `zotero-cli` are MIT ([LICENSE](https://github.com/54yyyu/zotero-mcp/blob/main/LICENSE)). The Zotero Agent plugin in `plugin/` is AGPL-3.0-or-later ([plugin/LICENSE](https://github.com/54yyyu/zotero-mcp/blob/main/plugin/LICENSE)), the license Zotero itself uses.
