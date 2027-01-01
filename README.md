# The Board — shared memory for your AI agents

[Русская версия](README.ru.md)

In the morning you start a project with ChatGPT. The next day you pick it up with Claude, and on the drive home you ask Grok, right from the car, to check a decision. Back at ChatGPT, it already knows what happened while it was away. Nobody had to retell a thing.

The Board is a method for that: a short **current state**, an append-only **journal** of events and **handoffs** between agents, in one place that every AI can read. It has run for six months on a home server with ChatGPT, Claude, Grok and Codex working on real projects.

## What is here

| Folder | What it is | Status |
|---|---|---|
| [`lite/`](lite/template/README.md) | **The Board Lite**: the method in one Google Drive folder. No code, no install, no cost. | prototype `lite-1` (rules r3) |
| [`lite/template/`](lite/template/) | Empty board to copy into your Google Drive | ready to try |
| [`lite/demo/`](lite/demo/) | The same board with a small made-up project and ten synthetic events, to test an AI | ready to try |
| [`spec/lite-1/`](spec/lite-1/) | Machine-readable format of Lite events (`board.json`, `schema.json`) | `lite-1` |
| [`server/`](server/) | **The Board Server** — an MCP server with a verified journal | [Windows research preview](https://github.com/dzmasarnouski/the-board-server/releases) · Linux in preparation |

Start with [`lite/template/README.md`](lite/template/README.md): install takes about 15 minutes.

## Status
This is a research preview. Lite is a method and a file format, not a product: nothing enforces the rules, and authorship is declared, not proven. Tested with Claude, ChatGPT (Codex) and Grok on 2026-12-23; see the support table in the Lite README.

## License
[Apache License 2.0](LICENSE). See [NOTICE](NOTICE).
