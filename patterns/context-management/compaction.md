# Compaction

A context-management pattern: when the context window gets close to full, **replace the older part of the conversation with a summary** and keep going. The agent keeps the gist of what happened (goal, decisions, progress, open problems) and drops the raw detail, freeing room for new work.

Notes as of 2026-12-13, from general knowledge; product details were not re-checked.

## Shape

```text
BEFORE  (context ~95% full)
┌──────────────────────────────────────────────────────────────────────┐
│ system │ turn 1 … turn 80  (old messages, tool calls, results) │ 81–90 │
└──────────────────────────────────────────────────────────────────────┘
                         │ summarise with an LLM call
                         ▼
AFTER   (context ~25% full)
┌──────────────────────────────────────────┐
│ system │ summary of turns 1–80 │ 81–90    │ ◄── room for new work
└──────────────────────────────────────────┘
```

* **trigger**: a token threshold (for example 80–95% full), or the user runs a command such as `/compact`
* **summarise**: an LLM call turns the old turns into a structured summary
* **keep**: the system prompt, the summary and the most recent turns in full
* **continue**: the agent carries on as if nothing happened

## What a good summary keeps

| Keep | Drop |
|---|---|
| the user's goal and constraints | the exact wording of old messages |
| decisions made, and why | full tool outputs (test logs, file contents) |
| what is done, what is left | dead ends, unless they explain a decision |
| files changed and key code locations | files that were read and turned out irrelevant |
| open errors and current hypotheses | resolved errors |
| user preferences and corrections | small talk |

## Example: a long coding session

```text
turns 1–80 (≈150k tokens)                         summary (≈2k tokens)
────────────────────────────                      ────────────────────────────────────────
user: fix flaky test_login                        Goal: fix flaky test_login.
read auth.py, session.py, 6 test files            Cause: token expiry checked with local
ran tests 9 times (2,000 lines each)              time, not UTC (auth.py:88).
tried mocking time.sleep: didn't help             Done: switched to UTC; added a test.
found timezone bug in auth.py:88                  Tried and rejected: mocking time.sleep.
fixed it, added test_token_expiry_utc             Left: test_logout still fails, same cause?
test_logout still fails                           User wants: no new dependencies.
```

The agent continues from the summary with room for many more turns. The 2,000-line test logs are gone, but the conclusion drawn from them is kept.

## In code

```python
LIMIT = 200_000
KEEP_RECENT = 10

def maybe_compact(messages):
    if count_tokens(messages) < 0.9 * LIMIT:
        return messages
    system, old, recent = messages[0], messages[1:-KEEP_RECENT], messages[-KEEP_RECENT:]
    summary = llm(
        "Summarise this agent session for the agent itself to continue. Keep: goal, "
        "constraints, decisions and reasons, work done, files changed, open problems, "
        "next steps. Drop raw tool output.\n\n" + render(old)
    )
    return [system, {"role": "user", "content": f"Summary of earlier work:\n{summary}"}] + recent
```

## Where you see it

| System | How it compacts |
|---|---|
| Claude Code | auto-compact near the context limit; `/compact` runs it by hand and takes optional instructions (`/compact keep the test results`) |
| Codex CLI | `/compact` summarises the conversation to free context |
| Claude API | server-side compaction can summarise older context automatically when a threshold is reached |
| Agent frameworks (LangGraph, OpenHands and others) | summarisation or "condenser" steps that shrink the message history |

## Design rules

| Rule | Why |
|---|---|
| **Compact before it's urgent** | at 99% full there may not be room for the summarising call itself |
| **Use a structured summary template** | goal / decisions / done / left / open problems is more reliable than "summarise this" |
| **Keep recent turns verbatim** | the latest steps matter most and are the most detailed |
| **Offload first** | save key facts and plans to files ([memory offloading](memory-offloading.md)) so nothing important depends on the summary alone |
| **Keep the original** | compact the *view*, not the record ([persistent event log](persistent-event-logs.md)), so lost detail can be looked up |
| **Steer it** | tell it what matters for the next step ("keep the failing test names") |

## Costs and limits

* **It loses information.** Details the summary drops are gone from the agent's view; exact error text, numbers and file paths are the usual casualties
* **Quality drifts.** A summary of a summary of a summary gets vaguer each time; long runs can lose the thread
* **It costs a call.** Summarising 150k tokens is itself an LLM call, and it breaks the prompt cache for the old prefix
* **The agent can feel "reset".** Right after compaction it may re-read files or repeat checks it already did

## Compared with the other context-management patterns

| Pattern | What it does | Relation to compaction |
|---|---|---|
| [Persistent event log](persistent-event-logs.md) | keeps the full raw history outside the context | compaction changes the view; the log keeps the original |
| [Memory offloading](memory-offloading.md) | agent saves chosen facts and plans to files | offload first, then compact safely |
| **Compaction** | replaces old turns with a summary | — |
| Observation masking | hides or trims old tool outputs, keeps the turns | cheaper (no LLM call) and keeps the agent's reasoning trail; often delays the need to compact |
| Context isolation | gives subagents their own clean context | keeps big searches out of the main context, so it fills more slowly |
