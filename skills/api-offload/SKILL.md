---
name: api-offload
description: Offload heavy generation work to the Claude API (billed to the user's Claude Console account instead of their subscription) with Anthropic's official ant CLI, choosing Haiku, Sonnet, Opus or Fable by task difficulty. Works in Claude Code desktop/CLI, claude.ai chat and mobile. Use when the user says "use the API", "用API跑", "走API", or a task is large.
---

# api-offload

The conversation runs on whatever account the user is signed in with. Keep that part small: understand the request,
judge difficulty, pick a model, check the result. Send the token-heavy generation to the Claude API with the official
`ant` CLI, which bills the user's Claude Console organization.

Reply to the user in their language. Everything below is instructions for you; run the commands yourself with your
shell tool. Never ask the user for an API key, password or token, and never read one from their machine.

## When to use
- The user says "use the API", "用 API 跑", "走 API", "don't use my quota", or the job is large (batches of files,
  long documents, a whole problem set, big-file summaries).
- Not for quick questions or back-and-forth discussion, or when the user says not to.

## Step 0: Check the environment
Run `uname -s` and `uname -m`:
- `Linux` (WSL if `/proc/version` mentions Microsoft), `Darwin` = macOS, `MINGW*`/`MSYS*` = Windows Git Bash.
- Architecture: `x86_64` → `amd64`, `aarch64`/`arm64` → `arm64`.
- Cloud sandbox (claude.ai chat, mobile app, cloud sessions): there is usually a `/mnt/user-data` folder. It starts
  empty in every new conversation, so install and login repeat there.

Find `ant`: `command -v ant`, or `~/.local/bin/ant` (`ant.exe` on Windows). Check it with `ant --version`.

Check the network: an unauthenticated request to `https://api.anthropic.com/v1/messages` should return HTTP 401 or 405.
If it can't connect, stop and explain: in claude.ai, network access is set in settings or by an organization admin;
on a PC it is usually a proxy (for WSL, suggest `networkingMode=mirrored` in `%USERPROFILE%\.wslconfig`, then
`wsl --shutdown`).

## Step 1: Install ant if missing (no sudo)
Releases: `https://github.com/anthropics/anthropic-cli/releases/download/v<VER>/`, default `VER=2.21.0`.
Asset names:
- Linux / WSL: `ant_<VER>_linux_<arch>.tar.gz`
- macOS: `ant_<VER>_macos_<arch>.zip`
- Windows: `ant_<VER>_windows_<arch>.zip`

Download the asset and `ant_<VER>_checksums.txt` into a temporary folder. Compare the asset's SHA-256
(`sha256sum`, or `shasum -a 256` on macOS) with its line in the checksums file, and stop if they differ.
Extract it (`tar -xzf`, or `unzip`), copy the `ant` binary to `~/.local/bin/`, make it executable, then
run `ant --version`. If `~/.local/bin` isn't on PATH, call it by full path.

## Step 2: Log in (OAuth to the Claude Console)
Check with `ant auth status`: the text "not configured" means no login yet.

Local machine with a browser (Windows, macOS, Linux desktop): run `ant auth login --timeout 10m`. A browser opens;
tell the user to sign in to the Claude Console, choose the organization to bill, and click Authorize. The command
finishes by itself.

No browser here (claude.ai chat, mobile, cloud sessions, WSL, headless Linux): run the login in the background so it
can wait for the code.
1. Create `~/.api-offload/login/` with a FIFO named `fifo` in it (`mkfifo`). Start
   `ant auth login --no-browser --timeout 15m` in the background with `nohup`, with stdin attached to the FIFO opened
   read-write (`exec 3<>fifo` in the background shell, then `<&3`), and its output going to `log` in the same folder.
   Save its PID.
2. Wait until the log contains the authorize URL (`https://platform.claude.com/oauth/authorize?...`). Send it to the
   user as a clickable link and ask them to open it (a phone works), sign in to the Claude Console, choose the
   organization, click Authorize, and send back the code the page shows. It is single-use and expires in about
   15 minutes; ask them to be quick, because a background process can be stopped a few minutes after your reply ends.
3. When the code arrives, write it plus a newline into the FIFO, wait for the process to exit, and check
   `ant auth status`. If the process had already ended, or the code was rejected (`invalid_grant`), start over at
   step 1 with a new URL. Never reuse an old code.

If the user pastes an API key into the chat anyway, don't use it: tell them it is now in the chat history and they
should revoke it in the Console, then use the login above. When work in a cloud sandbox is done, offer
`ant auth logout`, which revokes the token.

## Step 3: Judge difficulty and choose the model yourself
Rate each task (each file, for batches) before sending it. Use the user's model if they named one.

| Level | Typical tasks | Model | max_tokens |
|---|---|---|---|
| Easy | format conversion, translation, extraction, OCR clean-up, short summaries, tagging many items | `claude-haiku-5-5` | 2048 |
| Medium | standard problem walkthroughs, organizing notes, ordinary code or HDL modules, normal long-form writing | `claude-sonnet-5-5` | 8192 |
| Hard | multi-step derivations and proofs, complex circuit/device/physics analysis, hard problems, system design, subtle bugs | `claude-opus-5-5` | 16000 |
| Hardest | an Opus attempt is still clearly wrong, or the user asks for the strongest model | `claude-fable-5-2` | 16000 |

- Rate by depth of reasoning, not length: long but mechanical is Easy; short but multi-step is Hard.
- If a wrong answer is costly (exam answers, numbers, code that will ship), go one level up. Unsure means Medium.
- Hardest is the most expensive: ask the user first.
- Model IDs are current as of December 2026. If one is rejected as unknown, run `ant models list` and use the
  closest current model of that tier.

Before running, tell the user in one line the level, model and amount of work, for example
"20 problems: 12 Medium with Sonnet, 8 Hard with Opus."

## Step 4: Send the request
1. Make a job folder: `api_jobs/<job>/` in the project (local), or a job folder in the working directory (cloud).
2. Write the task into `prompt.md`: what to do, output format, output language (default: the user's language).
   Put a role or standards into `system.md` if useful.
3. Write the request body as `body.yaml`. `ant` replaces `"@<path>"` with the file's contents and base64-encodes
   images and PDFs by itself. Use absolute paths; on Windows Git Bash convert them with `cygpath -m` (C:/...).
   ```yaml
   model: claude-sonnet-5-5
   max_tokens: 8192
   system: "@/abs/path/system.md"            # optional
   messages:
     - role: user
       content:
         - type: image                          # png / jpeg / webp / gif
           source: {type: base64, media_type: image/png, data: "@/abs/path/photo.png"}
         - type: document                       # PDF
           source: {type: base64, media_type: application/pdf, data: "@/abs/path/file.pdf"}
         - type: text                           # code or other text files
           text: "@file:///abs/path/module.v"
         - type: text                           # the instructions, last
           text: "@/abs/path/prompt.md"
   ```
   For photos of problems or notes, attach the image itself instead of transcribing it. In chat, the user's
   uploaded files are on disk and can be attached directly.
4. Run `ant messages create --format json < body.yaml > resp.json` (redirect the file; don't pipe it).
5. From `resp.json`, join the `text` of every `content` block whose `type` is `text` and write it to `result.md`.
   Use Python if available; otherwise rerun with `--transform content.0.text -r > result.md`.
   Record `model`, `usage.input_tokens`, `usage.output_tokens` and `stop_reason` as one line in
   `~/.api-offload/usage.csv`.
6. Batches: one `result_<name>.md` per input. Run one first and show the user; continue after they confirm.

## Step 5: Check, and escalate once if needed
- `stop_reason: max_tokens` means the output was cut off: double `max_tokens` and rerun that item.
- Spot-check: recompute numbers you can verify; compile or run code when possible.
- If a result is clearly inadequate (wrong derivation, off-topic, broken code), rerun that item one level up and tell
  the user why. Escalate at most once; if it is still bad, stop and explain. Start similar items one level higher
  for the rest of the session.

## Step 6: Deliver
- Don't paste whole results into the conversation; that spends the quota this skill is meant to save.
- Local: say where the result files are, with a one- or two-line summary and any problems found.
- Chat or mobile: send the result files to the user with the file-sending tool (combine a batch into one file when
  that is easier to read on a phone), plus the short summary.
- Finish with the totals from `usage.csv`: calls and tokens per model.

## Errors (read the error text; don't loop on retries)
| Error text contains | Meaning | Do |
|---|---|---|
| `aren't logged in`, 401, `authentication`, `invalid_grant` | not logged in, or login expired | Step 2 again |
| `credit`, `billing`, `balance` | credit balance too low | the user tops up at platform.claude.com (Billing). Never finish silently on the subscription instead |
| `no such host`, `timeout`, `connection`, `proxy` | network | explain (Step 0); retry at most once |
| 429, 529, `overloaded`, `rate limit` | busy | wait 15, 30, then 45 seconds between up to 3 retries |
| anything else | other | show the raw error; don't guess |

## Principles
- Don't put passwords, keys or other secrets into prompts.
- Never overwrite the user's own files; results live in job folders.
