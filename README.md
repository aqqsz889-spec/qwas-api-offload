# qwas-api-offload

[English](#english) | [中文](#中文)

## English

A Claude skill that hands heavy generation work to the **Claude API** (billed to your Claude Console / API
organization) through Anthropic's official [`ant` CLI](https://github.com/anthropics/anthropic-cli), and picks the
model by task difficulty:

| Level | Model |
|---|---|
| Easy (conversion, extraction, short summaries) | Haiku |
| Medium (standard explanations, ordinary code, notes) | Sonnet |
| Hard (multi-step derivations, complex analysis, subtle bugs) | Opus |
| Hardest (Opus still wrong, or explicitly requested; asks first) | Fable |

If a result is clearly inadequate it reruns once, one level up.

**Works on:** Claude Code desktop (Local) and CLI on Windows (Git Bash or WSL) / macOS / Linux, claude.ai chat
(web & desktop) and the mobile app (cloud sandbox), and Claude Code cloud sessions.

**How it works**
- Claude follows `SKILL.md`: detects the platform, installs the matching official `ant` release (SHA-256 verified, no sudo),
  logs in with OAuth (browser on a local machine; link + one-time code in chat/mobile), sends the request
  (prompt from a file, images/PDFs/code attached), writes the reply to a file, and logs token usage.
- No API keys are ever pasted into chat.
- Results are written to files instead of the conversation, so only a small amount of the conversation's own quota is used.

**What this plugin runs, sends, and fetches (disclosure)**
- The plugin is instructions only (`skills/api-offload/SKILL.md`): no scripts, hooks or MCP servers. Claude runs the
  commands it describes with its own shell tool, in the user's session.
- Installing `ant`: downloads the official release archive and its checksum file from
  `github.com/anthropics/anthropic-cli/releases`, checks the SHA-256, and copies the binary to `~/.local/bin` (no sudo).
- Requests: sends the user's prompt and the files they choose to attach to `api.anthropic.com` (Claude Messages API)
  through `ant`, signed in as the user.
- Login: Anthropic's OAuth at `platform.claude.com`; `ant` keeps the login in its own local config folder.
  The plugin never asks for, reads, or sends API keys or other credentials; `ant auth logout` revokes the login.
- Local files only: results in job folders the user picks, and a usage log at `~/.api-offload/usage.csv`.

**Install**
- claude.ai / desktop app: upload `api-offload.skill` (a zip of `skills/api-offload/`) in your skill settings.
- Claude Code: `/plugin marketplace add aqqsz889-spec/qwas-api-offload` then `/plugin install qwas-api-offload@qwas-api-offload`,
  or copy `skills/api-offload/` into `~/.claude/skills/`.

**Use:** "Use the API: explain every problem in this folder" or just a large task. On first use it installs `ant`
and asks you to authorize.

**Notes**
- In claude.ai chat and the mobile app the sandbox is fresh for each new conversation, so install and login repeat there.
- The sandbox needs network access to `github.com` (install) and `api.anthropic.com`.
- Model IDs are current as of December 2026; the skill falls back to `ant models list` if one is retired.
- This is a community skill, not an official Anthropic product.

## 中文

这个 Claude skill 会把耗 token 的生成工作，通过官方 `ant` 命令行工具交给 **Claude API** 完成，
费用记到你的 Claude Console（API）账户上，并且会先判断任务难度，再自动选模型：

| 难度 | 模型 |
|---|---|
| 简单（格式转换、提取信息、短总结） | Haiku |
| 中等（常规讲解、一般代码、整理笔记） | Sonnet |
| 困难（多步推导、复杂分析、隐蔽 bug） | Opus |
| 极难（Opus 仍出错，或明确要求最强；使用前先询问） | Fable |

结果明显不合格时，会自动升一档重跑一次。

**适用环境：** Windows（Git Bash 或 WSL）、macOS、Linux 上的 Claude Code 桌面端（Local）和终端；
claude.ai 网页版、桌面端聊天、手机 App（云端环境）；Claude Code 云端会话。

**工作原理**
- Claude 按照 `SKILL.md` 自动识别系统，安装对应的官方 `ant`（先校验 SHA-256，不需要 sudo）。
- 登录走 OAuth：在本机会直接弹出浏览器授权；在聊天或手机上，会给你一个链接，你授权后把一次性代码发回来。
- 发送请求时，提示词从文件读取，可以附带图片、PDF、代码；回复写进文件，并记录 token 用量。
- 全程不需要在聊天里发 API Key。
- 结果写成文件、不贴回对话，所以对话本身只占用很少一点额度。

**本插件会运行、发送和下载什么（披露）**
- 插件只包含操作说明（`skills/api-offload/SKILL.md`），没有脚本、hooks 或 MCP 服务器。说明里的命令由 Claude 在用户自己的会话里用自带的命令行工具执行。
- 安装 `ant`：从 `github.com/anthropics/anthropic-cli/releases` 下载官方压缩包和校验文件，核对 SHA-256 后复制到 `~/.local/bin`（不需要 sudo）。
- 发送请求：通过 `ant`、以用户自己的登录身份，把用户的提示词和用户选择附上的文件发送到 `api.anthropic.com`（Claude Messages API）。
- 登录：走 Anthropic 在 `platform.claude.com` 的 OAuth，登录信息由 `ant` 保存在它自己的本地配置文件夹里。插件从不索要、读取或发送 API Key 或任何其他凭证；运行 `ant auth logout` 即可撤销登录。
- 只写本地文件：结果写到用户指定的任务文件夹，用量记在 `~/.api-offload/usage.csv`。

**安装**
- claude.ai 或桌面端：在 skill 设置里上传 `api-offload.skill`（即 `skills/api-offload/` 打成的 zip）。
- Claude Code：运行 `/plugin marketplace add aqqsz889-spec/qwas-api-offload`，再运行 `/plugin install qwas-api-offload@qwas-api-offload`；
  也可以直接把 `skills/api-offload/` 复制到 `~/.claude/skills/`。

**使用：** 说一句“用 API 跑：把这个文件夹里的题逐个讲解”，或者直接交给它一个大任务。
第一次使用时，它会先安装 `ant`，再请你授权登录。

**注意**
- 在网页聊天和手机 App 里，每个新对话都是全新的云端环境，所以要重新安装、重新登录一次。
- 云端环境需要能访问 `github.com`（安装时用）和 `api.anthropic.com`。
- 模型 ID 截至 2026 年 12 月有效；如果某个模型下线，skill 会用 `ant models list` 查找替代型号。
- 这是社区 skill，不是 Anthropic 官方产品。
