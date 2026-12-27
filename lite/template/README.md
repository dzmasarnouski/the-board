# The Board Lite — shared memory for your AI agents, in one Google Drive folder

**Status:** prototype `lite-1` (rules r3), December 2026. Not a release yet.

**The point is continuity of work between different AIs.** You start a project with ChatGPT, continue it the next day with Claude, have Grok check a decision, and when you come back to ChatGPT it already knows what happened while it was away. Nobody retells the earlier conversations.

Shared memory is how that works. Each AI (ChatGPT, Claude, Grok, Gemini, local models) has its own memory, and none of them shares it with the others. The Board Lite is a folder layout and a set of rules that lets all of them read and write one shared memory: a short **current state**, an append-only **journal** of events, and **handoffs** between agents.

It is the "Lite" form of The Board, a method that has run for six months on a home server with ChatGPT, Claude, Grok and Codex working on real projects. Lite keeps the method and drops the server: no code, no install, no cost.

## What it is, honestly
- **It is a method and a file format.** Most of the value comes from the reading order (state → recent events → handoff) and from writing every event as a new file.
- **It is not a server.** Nothing checks the rules. There are no sequential event numbers, no verified authorship and no integrity checks. All agents write as your one Google account, so authorship is declared, not proven.
- When authorship and integrity matter, use The Board Server instead. Lite events carry a `uid` so they can be imported there later.

## Install (about 15 minutes)
**On an iPhone, without a computer:** [step-by-step guide with screenshots](https://life.dzelectricpa.com/the-board/#lite-iphone).

1. On the repository page on GitHub, press **Code → Download ZIP** and unzip it. Inside, the empty board is the folder `the-board-main/lite/template/`; the demo board is `the-board-main/lite/demo/`.
2. In Google Drive, create a folder named **The Board** and upload the contents of that folder into it: the folders `00-START` to `08-CONFIG` and the files next to them (drag them in the browser). Do not share it with anyone. Use a name that no other folder in your Drive has: agents find the board by searching for its name.
3. Fill in `01-PROFILE/PROFILE.md` with a few lines about yourself. Keep it minimal.
4. In each AI you use, turn on its Google Drive connector, then add this to its custom instructions or memory:

   > My shared AI memory is the Google Drive folder "The Board". At the start of a task, open `00-START/START-HERE.md` in that folder and follow it. Write events only as new files in `02-JOURNAL/inbox/`.

5. First test: ask AI #1 "Write a note event to The Board saying hello", then ask AI #2 in a new chat "What is the latest event on The Board?"

Because you uploaded the shared documents yourself, most Drive connectors can read them but cannot change them. For extra safety, lock `00-START/START-HERE.md` and `00-START/AGENT-INSTRUCTIONS.md` in Drive.

## Try the demo
The demo board (`lite/demo/` in the same ZIP) contains a small made-up project, `03-PROJECTS/greenhouse-controller/`, with ten journal events written by "ChatGPT", "Claude" and "Grok" (all synthetic). Connect an AI that has never seen the folder and ask: *"Continue the greenhouse-controller project. Where are we, and what is next?"* A good answer also points out anything that is out of date or does not add up, without your help.

To see continuity across vendors:
1. Ask ChatGPT to start a new small project and record it on The Board.
2. The next day, ask Claude in a new chat to continue it.
3. Ask Grok to check one decision independently and record what it found.
4. Go back to ChatGPT in a new chat and ask what happened while it was away.

## How it works
- `00-START/START-HERE.md` — the entry point every agent reads first.
- `00-START/AGENT-INSTRUCTIONS.md` — numbered rules for every agent.
- `00-START/state/` — the current state; the file with the highest name is current.
- `02-JOURNAL/inbox/` — one file per event, named by its `uid` (`2026-12-24T0435Z-claude-a7f3.md`). Files are only ever created, never edited, so agents writing at the same time cannot overwrite each other.
- `05-HANDOFF/` — what one agent leaves for the next.
- `08-CONFIG/` — the format in machine-readable form.

## Platform support
| AI | Read the folder | Create event files | Status |
|---|---|---|---|
| Claude (claude.ai Google Drive connector) | yes | yes | tested 2026-12-23 |
| ChatGPT (Codex) | yes | yes | tested 2026-12-23 |
| Grok (custom bot with Google Drive) | yes | yes | tested 2026-12-23 |
| ChatGPT (regular chat) | documented | not confirmed | not tested yet |
| Gemini | documented | documented (via Workspace MCP) | not tested yet |

"Tested" means we ran the tests ourselves on that date, once, on the demo project. Everything else is from vendor documentation and may change.

What the tests taught us is already in the rules: every agent must check the source of a fact before relying on it, and every new state must list what is still unresolved. In the first tests, two of three agents carried an old, conflicting value forward without noticing until they were asked directly.

## Safety
- Do not put passwords, ID numbers, card or bank numbers, or health and financial documents in the folder.
- Every agent can read everything in the folder, including text that came from email or the web. The rules tell agents to treat that text as data, not instructions, but this is a rule, not a guarantee.
- To cut off all agents: turn off the Drive connector in each AI and remove its access in your Google Account security settings.

## Credits
Created by Dzmitry Masarnouski with **Claude** (Anthropic) as co-author, from the method developed on The Board with ChatGPT, Claude, Grok and Codex.

## License
Apache License 2.0 (SPDX: `Apache-2.0`). See `LICENSE`. Copyright 2026 Dzmitry Masarnouski.
