# qwas-api-offload

[English](#english) | [中文](#中文)

## English

A Claude skill that hands heavy generation work to the Claude API, billed to your own Claude Console organization
instead of your Claude subscription, through Anthropic's official ant CLI. Before each job it judges how hard the
task is and picks the model itself:

| Level | Model |
|---|---|
| Easy (conversion, extraction, short summaries) | Haiku |
| Medium (standard explanations, ordinary code, notes) | Sonnet |
| Hard (multi-step derivations, complex analysis, subtle bugs) | Opus |
| Hardest (Opus still wrong, or requested; asks first) | Fable |

If a result is clearly inadequate, it runs that item once more one level up.

### Requirements

- Anthropic's official ant CLI, version 2.21.0, set up by you on your own computer. Its official repository and
  release notes are at https://github.com/anthropics/anthropic-cli. This plugin never obtains or sets up software.
- Claude Code on that computer: the terminal version, or the Code tab of the Claude desktop app with a local folder.
  Cloud sandboxes such as claude.ai chat and the mobile app don't have ant, so the skill says so there.
- A Claude Console organization with API credit.

### How to use

Ask for it in plain words, for example "use the API to explain every problem in this folder", or give it a large
job. The first time, ant opens your browser so you can sign in to the Claude Console and choose the organization to
bill. Photos, PDFs and code files can go along with the request. Results are saved as files in a job folder in your
project, and Claude reports the tokens used per model.

### Data

Your instructions and the files you choose to attach go to the Claude API at api.anthropic.com through ant, signed
in as you. The sign-in uses Anthropic's own page at platform.claude.com. The plugin contains only instructions for
Claude, runs no code of its own, and sends nothing anywhere else. Results and a usage log stay in your project
folder.

This is a community plugin, not an official Anthropic product.

## 中文

这个 Claude skill 通过 Anthropic 官方的 ant 命令行工具，把耗 token 的生成工作交给 Claude API 完成，费用记到你自己的
Claude Console 组织，不占用 Claude 订阅额度。每次开始前，它会先判断任务难度，再自己选模型：

| 难度 | 模型 |
|---|---|
| 简单（格式转换、提取信息、短总结） | Haiku |
| 中等（常规讲解、一般代码、整理笔记） | Sonnet |
| 困难（多步推导、复杂分析、隐蔽错误） | Opus |
| 极难（Opus 仍出错，或你明确要求；使用前先询问） | Fable |

结果明显不合格时，会把那一项升一档重跑一次。

### 使用条件

- 你自己电脑上已经准备好 Anthropic 官方的 ant 命令行工具，版本 2.21.0。官方仓库和版本说明见
  https://github.com/anthropics/anthropic-cli 。本插件从不替你获取或配置任何软件。
- 在这台电脑上使用 Claude Code：终端版，或者 Claude 桌面端的 Code 标签并选择本地文件夹。网页聊天和手机 App
  属于云端环境，里面没有 ant，skill 会直接说明无法使用。
- 一个有 API 余额的 Claude Console 组织。

### 怎么用

直接说，比如“用 API 把这个文件夹里的题逐个讲解”，或者交给它一个大任务。第一次使用时，ant 会打开浏览器，让你登录
Claude Console 并选择扣费的组织。照片、PDF、代码文件都可以随请求一起发送。结果保存在项目里的任务文件夹中，
Claude 会报告各模型用了多少 token。

### 数据

你的指令和你选择附上的文件，会通过 ant、以你自己的登录身份发送到 Claude API（api.anthropic.com）。登录使用
Anthropic 自己在 platform.claude.com 的页面。插件只包含给 Claude 的说明，不运行任何自带代码，也不把数据发到其他地方。
结果和用量记录保存在你的项目文件夹里。

这是社区插件，不是 Anthropic 官方产品。
