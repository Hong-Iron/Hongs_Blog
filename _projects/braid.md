---
title: Braid
subtitle: One local workspace for Claude Code, Antigravity, Codex and Hermes. When one coding agent runs out of quota, another picks up the same thread.
date: 2026-12-14 09:00:00 +0900
role: Solo — design, server, desktop app, adapters for each CLI, tests and measurement
stack:
  - TypeScript / Node.js
  - Express
  - React / Vite / Tailwind
  - SQLite (node:sqlite)
  - Electron
status: Active
repo: https://github.com/Hong-Iron/braid
demo:
summary: A local cockpit that runs four coding-agent CLIs in one thread. When a CLI hits its usage limit, one click (or Auto mode) hands the thread's context to another engine and runs the same request there.
cover: /assets/img/uploads/braid-cover.jpg
image: /assets/img/uploads/braid-cover.jpg
cover_width: 960
cover_height: 566
cover_alt: "A Braid thread called Validate new todos. Claude's reply describes the validation it added, a Handoff bar shows Claude to AGY at 429 to 339 tokens, and AGY's reply below says it added node:test tests and npm test passed, 5 of 5."
tags:
  - developer-tools
  - ai-agents
  - typescript
  - electron
---

I use several coding agents: Claude Code, Google's Antigravity (`agy`), OpenAI's Codex and a local model through Hermes. Each one has its own usage limit, and they never run out at the same time. Moving to another agent mid-task meant opening a new terminal, re-explaining the task, and pasting in what the first agent had found.

**Braid** keeps all four in one thread. It runs the CLIs you already have installed, on your own machine, with your own logins. When you switch engines, Braid writes a handoff packet from the thread and passes it to the next engine, so it starts from where the last one stopped. Version 0.5.0 is out for macOS (Apple Silicon), Linux (x64 and arm64) and Windows.

<figure>
  <img src="{{ '/assets/img/uploads/braid-handoff.gif' | relative_url }}" alt="Claude adds input validation to a small API. One click hands the thread to AGY, which writes the tests and runs them." loading="lazy">
  <figcaption>Claude adds input validation; one click hands the thread to AGY, which writes the tests and runs them.</figcaption>
</figure>

## What it does

**One thread, four engines.** Claude, AGY, Codex and Hermes run in the same thread. Pick one per turn, or let Auto mode route each request by its purpose: exploring, planning, coding, reviewing.

**Handoff packets.** When the engine changes, the next one gets:
- the first request as the goal;
- the previous engine's last reply in full;
- the files touched;
- the uncommitted diff.

**Usage limits.** When a turn fails because a CLI hit its own usage, quota or rate limit, Braid posts a note in the thread with one **Continue on X** button per other engine. In Auto mode it moves on by itself and says so.

**Around the thread.** Git worktrees per thread, multi-stage pipelines, a shared MCP server the agents can call, cost and token tracking, and a desktop app with terminal, browser and preview panels.

## Measuring it honestly

Early versions of the README showed savings like "-91% cost". Those numbers came from a script whose token counts I had typed in myself, so I took them down. In their place I ran the same three tasks two ways, each as two steps. One way was Claude alone for both steps. The other was through Braid: Claude for step 1, then a handoff to AGY for step 2.

The first round found real problems:
- **A review lost its notes.** Handoff packets cut every message to 360 characters, so a review handed off halfway lost the notes it needed.
- **Default routing misread a bug report.** It filed a cron bug report under "monitor", which had a $0.10 cap.
- **AGY gave up silently.** Headless AGY ended a turn without a word when it was denied a shell command.

I fixed all three and ran the Braid side again.

| | Claude alone | Braid, first run | Braid, after fixes |
|---|---|---|---|
| Tasks passed (hidden tests or a bug checklist) | 3 / 3 | 2 / 3 | 3 / 3 |
| Claude spend | $1.37 | $0.69 | $0.97, plus AGY quota |
| Wall time | 202 s | 313 s | 303 s |

Braid did not make the work faster. What it did was move part of it to a second quota without losing the thread, which is the case it is built for. The measurement is small: one run per cell, one repository, three tasks. The full logs are in the repository's [benchmark notes](https://github.com/Hong-Iron/braid/blob/main/docs/BENCHMARK.md).

## How it is built

- **Server.** A local Express server with a SQLite database. It is loopback-only and checks the origin of every request, so other sites can't reach it.
- **Adapters.** One per CLI. Each reads that CLI's streaming JSON and turns it into the same events and costs.
- **Web UI.** React 19, Vite and Tailwind 4.
- **Desktop app.** The same UI in Electron, with an installer script that checks the release's SHA-256.
- **Tests.** Unit tests, property-based tests (fast-check) and stress tests. The stress tests run fake `claude`, `agy` and `codex` binaries, so limit messages, denied tools and budget stops are covered without spending quota.

**Focus:** multi-agent orchestration · CLI integration · context handoff · testing against fake binaries · honest measurement
