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

**Works on:** Claude Code desktop (Local) and Claude Code CLI on Windows (Git Bash or WSL), macOS and Linux, on a
computer where you have installed `ant` (see below). Cloud sandboxes (claude.ai chat, the mobile app, cloud sessions)
don't have `ant`, so the skill tells you it can't run there.

**How it works**
- Claude follows `SKILL.md`: checks that `ant` is installed, logs in with OAuth (a browser opens on your computer),
  sends the request
  (prompt from a file, images/PDFs/code attached), writes the reply to a file, and logs token usage.
- No API keys are ever pasted into chat.
- Results are written to files instead of the conversation, so only a small amount of the conversation's own quota is used.

**What this plugin runs, sends, and fetches (disclosure)**
- The plugin is instructions only (`skills/api-offload/SKILL.md`): no scripts, hooks or MCP servers. Claude runs the
  commands it describes with its own shell tool, in the user's session.
- Installing `ant` is your step (see "Install ant"); the plugin never downloads or installs software.
- Requests: sends the user's prompt and the files they choose to attach to `api.anthropic.com` (Claude Messages API)
  through `ant`, signed in as the user.
- Login: Anthropic's OAuth at `platform.claude.com`; `ant` keeps the login in its own local config folder.
  The plugin never asks for, reads, or sends API keys or other credentials; `ant auth logout` revokes the login.
- Local files only: results in job folders the user picks, and a usage log at `~/.api-offload/usage.csv`.

## Install ant

This plugin needs Anthropic's official [`ant` CLI](https://github.com/anthropics/anthropic-cli), **version 2.21.0**,
installed by you on the computer where Claude Code runs. The plugin never downloads or installs it for you.

1. Download the file for your system from
   `https://github.com/anthropics/anthropic-cli/releases/tag/v2.21.0`.
2. Check its SHA-256 against this table before using it
   (`sha256sum <file>` on Linux, `shasum -a 256 <file>` on macOS, `certutil -hashfile <file> SHA256` on Windows):

| File | SHA-256 |
|---|---|
| `ant_2.21.0_linux_amd64.tar.gz` | `e61bc2353ef96d5d6dce9451381a8a41d68f7070b3abc346b6fda38734373b58` |
| `ant_2.21.0_linux_arm64.tar.gz` | `278a3ee63aec5b8ea48f8f81931e6d49f026b23ed734086cc09c52a12d4f8002` |
| `ant_2.21.0_macos_amd64.zip` | `ed0847d0ad5453950e26312c3b31800992bc568c2a88d5b9471590d3124544d6` |
| `ant_2.21.0_macos_arm64.zip` | `48c32e34b5f670fc42479573ea05df4cc4ffffab6e5d57729d6aa068157df1b2` |
| `ant_2.21.0_windows_amd64.zip` | `73362a2cda390e8754f84fc9dca42d5fa612a208658a54dc8e16bea9986ce849` |
| `ant_2.21.0_windows_arm64.zip` | `c3503e84beef2afd2402965ddb0807d6bbca27e62196dfd62748936872aa038f` |

3. Extract it and put the `ant` binary (`ant.exe` on Windows) in `~/.local/bin` or any folder on your PATH.
4. Run `ant --version`; it should print `ant version 2.21.0`.

**Install the plugin**
- Claude Code: `/plugin marketplace add aqqsz889-spec/qwas-api-offload` then `/plugin install qwas-api-offload@qwas-api-offload`,
  or copy `skills/api-offload/` into `~/.claude/skills/`.
- Claude desktop app: use it in the Code tab with a Local folder, on the computer where you installed `ant`.

**Use:** "Use the API: explain every problem in this folder" or just a large task. On first use it asks you to
authorize `ant` with your Claude Console account.

**Notes**
- Your computer needs network access to `api.anthropic.com`.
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

**适用环境：** 已安装 `ant` 的电脑上的 Claude Code 桌面端（Local）和 Claude Code 终端版（Windows 的 Git Bash 或 WSL、macOS、Linux）。
云端环境（claude.ai 网页聊天、手机 App、云端会话）里没有 `ant`，skill 会告诉你在那里无法运行。

**工作原理**
- Claude 按照 `SKILL.md` 先检查 `ant` 是否已安装，再用 OAuth 登录（在你的电脑上弹出浏览器授权）。
- 发送请求时，提示词从文件读取，可以附带图片、PDF、代码；回复写进文件，并记录 token 用量。
- 全程不需要在聊天里发 API Key。
- 结果写成文件、不贴回对话，所以对话本身只占用很少一点额度。

**本插件会运行、发送和下载什么（披露）**
- 插件只包含操作说明（`skills/api-offload/SKILL.md`），没有脚本、hooks 或 MCP 服务器。说明里的命令由 Claude 在用户自己的会话里用自带的命令行工具执行。
- 安装 `ant` 由你自己完成（见上方英文部分的 Install ant，版本和校验值已固定）；插件从不下载或安装任何软件。
- 发送请求：通过 `ant`、以用户自己的登录身份，把用户的提示词和用户选择附上的文件发送到 `api.anthropic.com`（Claude Messages API）。
- 登录：走 Anthropic 在 `platform.claude.com` 的 OAuth，登录信息由 `ant` 保存在它自己的本地配置文件夹里。插件从不索要、读取或发送 API Key 或任何其他凭证；运行 `ant auth logout` 即可撤销登录。
- 只写本地文件：结果写到用户指定的任务文件夹，用量记在 `~/.api-offload/usage.csv`。

**安装 ant（由你自己完成）**
1. 从 `https://github.com/anthropics/anthropic-cli/releases/tag/v2.21.0` 下载对应系统的文件。
2. 用上方英文部分 Install ant 表格里的 SHA-256 核对文件。
3. 解压，把 `ant`（Windows 上是 `ant.exe`）放到 `~/.local/bin` 或其他在 PATH 里的文件夹。
4. 运行 `ant --version`，应显示 `ant version 2.21.0`。

**安装插件**
- Claude Code：运行 `/plugin marketplace add aqqsz889-spec/qwas-api-offload`，再运行 `/plugin install qwas-api-offload@qwas-api-offload`；
  也可以把 `skills/api-offload/` 复制到 `~/.claude/skills/`。
- Claude 桌面端：在装了 `ant` 的电脑上，用 Code 标签并选择 Local 文件夹。

**使用：** 说一句“用 API 跑：把这个文件夹里的题逐个讲解”，或者直接交给它一个大任务。
第一次使用时，它会请你用 Claude Console 账户授权 `ant`。

**注意**
- 电脑需要能访问 `api.anthropic.com`。
- 模型 ID 截至 2026 年 12 月有效；如果某个模型下线，skill 会用 `ant models list` 查找替代型号。
- 这是社区 skill，不是 Anthropic 官方产品。
