# Persistent Event Log

A context-management pattern: record **everything** that happens in an agent run (user messages, model replies, tool calls, tool results, errors) as an **append-only log stored outside the model**. The context window is not the record; it is a **view** built from the log for each model call.

Notes as of 2026-12-13, from general knowledge; product details were not re-checked.

## Shape

```text
             append every event (never edit, never delete)
agent loop ──────────────────────────────────────────────► EVENT LOG  (file / database)
    ▲                                                      #1 user: "fix the failing test"
    │                                                      #2 tool_call: run_tests
    │                                                      #3 tool_result: 1 failed (2,000 lines)
    │                                                      #4 tool_call: read auth.py
    │                                                      #5 ...
    │
    └── context window = a view of the log, rebuilt for each call
        (all of it, or: summary of #1–#40 + full #41–#60, big results trimmed)
```

* the **log** is the source of truth: complete, durable, in order
* the **context** is derived: whatever subset or summary fits and helps the next call
* the two are separate, so trimming the context never loses information

## Why

Without a log, the context window is the only memory. Then:

| Problem | With only the context window | With an event log |
|---|---|---|
| context gets full | [compaction](../../techniques/context-management/README.md) throws details away for good | summarise in the view; the full detail stays in the log |
| process crashes or laptop sleeps | the run is lost | replay the log and continue |
| "what did the agent actually do?" | scroll a chat, if it still exists | read or query the exact sequence of calls and results |
| try another approach | start over | **fork** from event #40 and branch |
| an old detail is needed again | gone after compaction | look it up in the log, or let the agent search it |

## Example: a coding session

```text
event log (kept forever)                         context for call #61 (built from the log)
──────────────────────────                       ──────────────────────────────────────────
#1  user: fix the failing test                   system prompt
#2  run_tests ─► 2,000 lines of output           summary: "tests ran, test_login fails on
#3  read auth.py                                  expired token; auth.py:88 is the cause"
...                                              #55–#60 in full (latest edits and test run)
#60 run_tests ─► 1 failed
```

Later the agent needs the original error message, which was summarised away. It searches the log for event #2 and reads it back. Nothing was lost; it was only out of view.

## In code

```python
import json

LOG = "session.jsonl"

def append(event):                       # every message, call and result goes here
    with open(LOG, "a") as f:
        f.write(json.dumps(event) + "\n")

def load():
    with open(LOG) as f:
        return [json.loads(line) for line in f]

def build_context(events, keep_last=20):    # the view: summary of old events + recent ones in full
    old, recent = events[:-keep_last], events[-keep_last:]
    summary = summarise(old) if old else None
    return ([{"role": "user", "content": f"Earlier: {summary}"}] if summary else []) + to_messages(recent)

# loop
append({"type": "user", "text": task})
while True:
    reply = llm(build_context(load()))
    append({"type": "assistant", "content": reply})
    if done(reply): break
    for call in tool_calls(reply):
        append({"type": "tool_result", "id": call.id, "output": run(call)})
```

## Where you see it

| System | How it uses an event log |
|---|---|
| Claude Code | each session is saved as a JSONL transcript under `~/.claude/projects/`; `--resume` / `--continue` rebuild the session from it |
| OpenHands | an **event stream** of actions and observations is the core of the architecture; the agent, the UI and the runtime all read and write it |
| Claude Managed Agents and other hosted agents | the session is a stored event history the client streams and the harness resumes from |
| LangGraph | checkpointers save state after every step, so a run can be resumed, replayed or forked ("time travel") |
| Durable workflow engines (Temporal and similar) | the same idea from distributed systems: replay an event history to recover after a crash |

The idea itself is old: it is **event sourcing** from databases and backend systems, applied to agents.

## Design rules

| Rule | Why |
|---|---|
| **Append only** | never rewrite history; compaction and trimming happen in the view, not the log |
| **Log before acting** | write the tool call before running it, so a crash leaves a record of what was in progress |
| **Store big outputs by reference** | keep a 2 MB test log as a file and put its path in the event, so the log stays fast to read |
| **Give each event an id and a time** | lets you point at, search, replay and fork from a specific event |
| **Don't log secrets** | the log lasts forever; redact tokens and passwords before writing |

## Compared with the other context-management patterns

| Pattern | What it does | Relation to the event log |
|---|---|---|
| **Persistent event log** | keeps the full history outside the context | the base the others build on |
| Memory offloading | writes notes or facts to files or a store for later | curated, short notes vs the raw, complete log |
| Compaction | replaces old turns with a summary | done in the **view**; the log still has the original |
| Observation masking | hides or trims old tool outputs in the context | also a view; the full output stays in the log |
| Context isolation | gives subagents their own clean context | each subagent can have its own log |
