---
name: api-offload
description: Hand heavy generation work to the Claude API, billed to the user's Claude Console account instead of their subscription, through Anthropic's official ant CLI, and pick Haiku, Sonnet, Opus or Fable by task difficulty. Use when the user says "use the API", "用API跑", "走API", or a task is large.
---

# api-offload

The conversation runs on whatever account the user is signed in with. Keep that part small: understand the request,
judge difficulty, pick a model, check the result. Send the heavy generation to the Claude API with Anthropic's
official ant CLI, which bills the user's Claude Console organization.

Reply in the user's language.

## When to use
- The user asks to use the API instead of their quota, or the job is large: many files, long documents, a whole
  problem set, a big file to summarize.
- Not for quick questions or back-and-forth discussion, or when the user says not to.

## First-time guide
The first time this skill is used in a conversation, or whenever the user asks how to use it, show this guide in the
user's language before starting any work, then ask whether to continue. Keep it short and concrete.

1. What it does: the heavy part of a task goes to the Claude API and is billed to the user's Claude Console
   organization. This conversation only plans and checks, so it uses little of their subscription quota. Every run
   reports which model was used and how many tokens it took.
2. What they need: a Claude Console organization with credit (see Billing in the Claude Console), and Anthropic's ant
   CLI version 2.21.0 ready on this computer, as the plugin's README describes. Check ant as in step 1 below and tell
   them whether it is ready.
3. Signing in, once per computer: an Anthropic sign-in page opens in the browser. They sign in to the Claude Console,
   choose the organization to bill, and approve. If no browser opens, they get a link instead and send back the
   one-time code shown on the page. They never paste anything else into the chat.
4. How to ask, with examples they can copy:
   - "Use the API to explain this problem", with a photo or file attached.
   - "Use the API for every file in this folder": one sample runs first, the rest after they confirm.
   - "Use the API with Opus" to choose the model. Otherwise the skill picks the model by difficulty and says which
     one in one line before running.
   - "Don't use the API this time" keeps the work in the conversation.
5. What they get: result files in a job folder inside the project, a one- or two-line summary, and the token totals
   per model. If a result is weak, the item runs once more one level up, and they are told why.
6. Cost and stopping: the Hardest level always asks first, and they can ask to sign out of ant at any time.

## 1. Check that ant is ready
This skill relies on Anthropic's official ant CLI, version 2.21.0, which the user sets up on their own computer
beforehand, as the plugin's README says. This skill never obtains or sets up software for the user.

- Look for ant on the user's computer and confirm its version.
- If ant isn't there, stop. Tell the user this skill needs it and point them to the README. Don't obtain it yourself, and don't
  quietly do the work on the subscription instead.
- Cloud sandboxes (web chat, the mobile app, cloud sessions) don't have ant, so this skill works in Claude Code
  on the user's own computer. Say so if the user asks for it elsewhere.
- If the Claude API can't be reached, stop and explain that a proxy or firewall on the computer is the usual cause.

## 2. Sign in to the Claude Console
- Ask ant whether it is already signed in.
- If not, start ant's browser sign-in. Tell the user to sign in to the Claude Console in the browser window that opens,
  choose the organization to bill, and approve. On a computer without a browser, use ant's sign-in mode that prints a
  link, send the user that link, and pass back the one-time code they copy from the page.
- Never ask the user to paste anything else into the chat.

## 3. Judge difficulty and choose the model yourself
Rate each task before sending it (each file, for batches). Use the user's model if they named one.

| Level | Typical tasks | Model | Output limit |
|---|---|---|---|
| Easy | format conversion, translation, extraction, short summaries, tagging many items | claude-haiku-5-5 | 2048 |
| Medium | standard problem walkthroughs, organizing notes, ordinary code or HDL modules, normal long writing | claude-sonnet-5-5 | 8192 |
| Hard | multi-step derivations and proofs, complex circuit, device or physics analysis, system design, subtle bugs | claude-opus-5-5 | 16000 |
| Hardest | an Opus attempt is still clearly wrong, or the user asks for the strongest model | claude-fable-5-2 | 16000 |

- Rate by depth of reasoning, not length: long but mechanical is Easy; short but multi-step is Hard.
- If a wrong answer is costly (exam answers, numbers, code that will ship), go one level up. If unsure, choose Medium.
- Hardest costs the most: ask the user first.
- These model names are current as of December 2026. If one is rejected, ask ant for the model list and use the
  closest current model of that tier.

Before running, tell the user in one line the level, the model and the amount of work, for example
"20 problems: 12 Medium with Sonnet, 8 Hard with Opus."

## 4. Send the request
- Make a job folder inside the current project for this task.
- Write the instructions for the API into a file: what to do, the output format, and the output language (the
  user's language by default). Put a role or standards into a separate system prompt file if useful.
- Build one Messages API request with ant, following its built-in help for the exact syntax: the chosen model, the
  output limit, the optional system prompt, and one user message. Let ant read each file by reference instead of
  pasting its contents: photos of problems or notes as images, PDFs as documents, code or other text as text, and the
  instructions last. Attach photos directly rather than transcribing them first.
- Save the full JSON response. Write the text of the reply to a result file in the job folder, and keep a running log
  of the model, input tokens, output tokens and stop reason for every call.
- For batches, write one result file per input. Run one item first, show the user, and continue after they confirm.

## 5. Check, and escalate once if needed
- A stop reason of max_tokens means the output was cut off: double the output limit and run that item again.
- Spot-check: recompute numbers you can verify, and compile or run code when possible.
- If a result is clearly inadequate (a wrong derivation, off-topic, broken code), run that item again one level up and
  tell the user why. Escalate at most once; if it is still bad, stop and explain. Start similar items one level higher
  for the rest of the session.

## 6. Deliver
- Don't paste whole results into the conversation; that spends the quota this skill is meant to save.
- Say where the result files are, with a one- or two-line summary and any problems found.
- Finish with totals from the log: calls and tokens per model.

## When something goes wrong
Read the error text, act once, and don't loop on retries.
- Not signed in, or the sign-in expired: go back to step 2.
- Credit balance too low: the user tops up in the Claude Console under Billing. Never finish silently on the
  subscription instead.
- Network failure: explain it as in step 1 and try once more at most.
- Busy or rate limited: wait 15, 30 and then 45 seconds between at most three tries.
- ant missing: point to the README; don't obtain it yourself.
- Anything else: show the raw error to the user; don't guess.

