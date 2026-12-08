# Getting started

## 1. Install

```bash
claude plugin marketplace add kranmal/test-framework-architect
claude plugin install test-framework-architect@test-framework-architect
```

Restart Claude Code after installing or updating. To update later:

```bash
claude plugin marketplace update test-framework-architect
claude plugin update test-framework-architect@test-framework-architect
```

## 2. Start in the folder where the framework will live

Open Claude Code in an empty folder (or an existing test repo) and say:

> Help me build a test automation framework.

## 3. Answer the questions

You get four short pick-lists: application and scope, team and environment, integrations and constraints, standards and login. Choose an option, or "Other" to type your own. "Not sure" applies a sensible default and marks it **REVISITABLE**, so you can change it later.

Straight after the last list you see a short note called **What your choices mean**. It tells you, in plain English, what each choice lets you do and what it rules out. Nothing technical, and no extra questions. The full text of every entry is in [`references/guidance.md`](../skills/test-framework-architect/references/guidance.md).

If you chose GitHub Actions, it then asks which repository to use. It only reads from GitHub until you approve each action, and it never asks for a token.

## 4. Approve each phase

There are eight phases. Each one shows its plan first, you approve or adjust it, then it writes the files. Every phase ends with the same line:

> Ready to move to Phase N+1? Or would you like to adjust anything?

Your reply to that line is the approval. Nothing moves on without it.

| Phase | What you get |
|---|---|
| 1 | Requirements document with non-goals |
| 2 | Tool selection: exact versions and the trade-offs |
| 3 | Architecture and design pattern |
| 4 | Project structure |
| 5 | Core framework in seven small sub-steps |
| 6 | Three real tests, each reviewed by you, then a deliberate failing test to prove screenshots, traces and reports appear on failure |
| 7 | CI pipeline |
| 8 | Owner's guide for keeping the framework healthy |

The run ends with one consolidated `README.md` for your team, plus `docs/decisions.md` (every decision and why) and `docs/coverage-map.md` (what the tests cover).

## 5. Come back later

When the application changes, ask for a [re-scan](rescan.md).

## Rules the skill follows

- It asks before downloading anything (browsers, tools, files) and says what and from where.
- Passwords and keys never go in code, config, logs or chat.
- It uses the exact versions it showed you in Phase 2.
- It checks what is real: it looks at the actual repo and the running app and tells you when they contradict your answers.

See [an example run](example-run.md) for what the output looks like.
