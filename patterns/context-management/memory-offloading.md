# Memory Offloading

A context-management pattern: the agent **writes important information out of its context window** into external storage (files, a notes store, a database) and **reads it back only when needed**. The context holds what matters right now; everything else lives outside and is one tool call away.

Notes as of 2026-12-13, from general knowledge; product details were not re-checked.

It works like a computer's memory: the context window is **RAM** (small, fast, what the model sees), external storage is **disk** (large, slower, read on demand). This is the core idea of [MemGPT](https://arxiv.org/abs/2310.08560).

## Shape

```text
             ┌──────────── context window (small) ────────────┐
             │ system prompt · current task · recent turns     │
             │ + the few notes loaded for this step            │
             └──────┬───────────────────────────────▲──────────┘
       write: save  │                               │  read: load on demand
       a fact, plan,│                               │  (search, open file,
       or result    ▼                               │   memory tool)
             ┌──────────── external memory (large) ────────────┐
             │ NOTES.md · todo / plan files · memory store      │
             │ big tool outputs saved as files · vector / KV DB │
             └─────────────────────────────────────────────────┘
```

* **write**: the agent decides something is worth keeping and saves it, usually as a short note
* **read**: later, the agent loads it back by name, search or a memory tool
* the context stays small, so the agent can run for hours or across sessions

## What gets offloaded

| Kind | Example | Typical store |
|---|---|---|
| **plan and progress** | "steps 1–3 done; next: migrate the tests" | `PLAN.md`, a todo list, `progress.txt` |
| **facts learned** | "tests need `DB_URL` set; use `make test`, not `pytest`" | `NOTES.md`, `CLAUDE.md`, memory files |
| **big tool outputs** | a 5,000-line test log or API response | saved as a file; only the path and a summary go into the context |
| **decisions and reasons** | "chose Postgres over SQLite because of concurrent writes" | notes file, ADR |
| **user preferences** | "prefers small commits, British spelling" | long-term memory store |

## Example: a long coding task

```text
turn 5    agent finds out: "tests only pass with DB_URL set"
          ─► writes to NOTES.md: "tests need DB_URL=postgres://localhost/test"

turn 40   context is compacted; the old turn 5 is summarised away

turn 52   tests fail with a connection error
          ─► agent reads NOTES.md ─► sets DB_URL ─► tests pass
```

Without the note, the fact from turn 5 would be lost in compaction, and the agent would have to rediscover it.

## In code

```python
from pathlib import Path

NOTES = Path("NOTES.md")

def remember(note: str) -> str:            # tool the model can call
    with NOTES.open("a") as f:
        f.write(f"- {note}\n")
    return "saved"

def recall(query: str) -> str:             # tool the model can call
    lines = NOTES.read_text().splitlines() if NOTES.exists() else []
    hits = [l for l in lines if query.lower() in l.lower()]
    return "\n".join(hits) or "nothing found"

tools = [remember, recall]                 # the model decides when to write and read
```

Simplest version: no tools at all. Tell the agent in its prompt to keep `PLAN.md` and `NOTES.md` up to date and to read them at the start of each session.

## Where you see it

| System | How it offloads memory |
|---|---|
| MemGPT / [Letta](https://github.com/letta-ai/letta) | the model manages its own memory tiers: core memory in context, archival and recall memory outside, moved with function calls |
| Claude Code | `CLAUDE.md` files and memory files loaded at session start; todo lists; the agent can write notes to files |
| Claude API memory tool | a file-based memory directory the model can view, create and edit across conversations |
| Anthropic long-running harness guidance | a progress file plus git history so a new session can pick up where the last stopped |
| Agent memory libraries (Mem0, Zep / Graphiti, Cognee) | extract facts from conversations into a store, then retrieve the relevant ones per turn |

## Design rules

| Rule | Why |
|---|---|
| **Write short, specific notes** | "tests need `DB_URL` set" is useful; a pasted 200-line log is not |
| **Write when you learn it, not at the end** | the context may be compacted or the session may crash first |
| **Keep it structured** | a few named files (plan, notes, decisions) are easier to read back than one long dump |
| **Update and delete stale notes** | an outdated note is worse than none: the agent will trust it |
| **Read at the right moments** | at session start and before key steps; don't load everything every turn |

## When to use

| Use it when | Don't use it when |
|---|---|
| tasks run longer than one context window | short tasks that fit easily in context |
| work spans several sessions or days | the information is cheap to recompute (just re-run grep) |
| the agent keeps rediscovering the same facts | you can't trust what gets written (notes need review, like code) |

## Compared with the other context-management patterns

| Pattern | What it does | Relation to memory offloading |
|---|---|---|
| [Persistent event log](persistent-event-logs.md) | keeps the full raw history outside the context | the log is complete and automatic; offloaded memory is **curated** by the agent |
| **Memory offloading** | agent saves chosen facts, plans and outputs outside the context | — |
| Compaction | replaces old turns with a summary | offload key facts first, so compaction can drop them safely |
| Observation masking | hides or trims old tool outputs | pairs well: save the big output to a file, mask it in the context |
| Context isolation | gives subagents their own clean context | subagents can share findings through files instead of the context |

## Papers

* [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)
