# Observation Masking

A context-management pattern: **replace old tool outputs ("observations") with a short placeholder**, and keep everything else (the agent's reasoning, its tool calls, the user's messages) exactly as it was. No LLM call is needed: plain code does it.

Notes as of 2026-12-13, from general knowledge; product details were not re-checked; paper figures are from the arXiv abstract (v3).

In an agent loop, most of the tokens are **observations**: file contents, test logs, search results, command output. The agent needs them once, to decide its next step. After that, its own reasoning ("auth.py:88 compares local time with UTC") already records what mattered.

## Shape

```text
BEFORE                                         AFTER masking (keep last 2 observations)
──────────────────────────────────────         ──────────────────────────────────────────
thought: run the tests                         thought: run the tests
action:  run_tests                             action:  run_tests
obs:     2,000 lines of test output  ◄── big   obs:     [output omitted: 2,000 lines]
thought: test_login fails, read auth.py        thought: test_login fails, read auth.py
action:  read auth.py                          action:  read auth.py
obs:     400 lines of code           ◄── big   obs:     [output omitted: 400 lines]
thought: line 88 uses local time               thought: line 88 uses local time
action:  edit auth.py:88                       action:  edit auth.py:88
obs:     "edited"                              obs:     "edited"                  ◄── kept
action:  run_tests                             action:  run_tests
obs:     all passed                            obs:     all passed                ◄── kept
```

* **what's masked**: tool results older than the last N turns (or above a size)
* **what's kept**: every thought and action, so the agent still knows *what it did and why*
* **placeholder**: a short note such as `[output omitted]`, ideally with a way to get it back (a file path or event id)

## Masking vs compaction

| | Observation masking | [Compaction](compaction.md) |
|---|---|---|
| what is removed | old tool outputs only | old turns of every kind |
| how | plain code, rule-based | an LLM writes a summary |
| cost | free, instant | one extra LLM call |
| the agent's reasoning trail | kept word for word | replaced by a summary |
| risk | an old output was needed again | the summary drops or distorts details |

JetBrains Research tested both in SWE-agent on SWE-bench Verified (*The Complexity Trap*, 2025). Masking more than halved cost compared with no context management, and matched or sometimes beat LLM summarisation on solve rate. Observations made up about 84% of an average turn's tokens. A hybrid (mask first, summarise later) was a further 7% cheaper than masking alone and 11% cheaper than summarisation alone. The results are for that setup, with early evidence that they also hold in OpenHands.

## In code

```python
KEEP_LAST = 3        # keep the most recent observations in full
PLACEHOLDER = "[output omitted; re-run the tool if needed]"

def mask_observations(messages):
    tool_idx = [i for i, m in enumerate(messages) if m["role"] == "tool"]
    old = set(tool_idx[:-KEEP_LAST])
    return [
        {**m, "content": PLACEHOLDER} if i in old else m
        for i, m in enumerate(messages)
    ]

# each turn
reply = llm(mask_observations(history))   # history itself is unchanged: mask the view, not the record
```

## Where you see it

| System | How it masks |
|---|---|
| Claude API **context editing** | can clear old tool results automatically once the context passes a threshold, keeping the most recent ones |
| SWE-agent | its history processors show only the last few observations in full and collapse older ones |
| OpenHands | "condensers" in its context management, including ones that mask old observations |
| Claude Code and similar agents | large tool outputs are truncated or saved to a file with only a preview and path kept in the context |

## Design rules

| Rule | Why |
|---|---|
| **Keep the agent's thoughts and actions** | they are short and hold the conclusions drawn from each observation |
| **Keep the last few observations in full** | the agent is usually still working with them |
| **Make it recoverable** | put a file path or event id in the placeholder, or keep the original in a [persistent event log](persistent-event-logs.md), so the agent can re-read it |
| **Ask the agent to note conclusions** | "test_login fails: local vs UTC time" in its reasoning means the raw log can go |
| **Mask by size too** | a single 50k-token output can be trimmed right away, not only when it gets old |
| **Mind the prompt cache** | masking changes earlier messages, which breaks cached prefixes; mask in batches rather than every turn |

## When to use

| Use it when | Don't use it when |
|---|---|
| tool outputs make up most of the context (coding, search, browsing agents) | the agent often needs exact old outputs again (then save them to files and keep paths) |
| you want a cheap first line of defence before compaction | conversations are mostly messages, not tool calls |
| runs are long, with many tool calls | the run is short enough to fit in context |

## Compared with the other context-management patterns

| Pattern | What it does | Relation to observation masking |
|---|---|---|
| [Persistent event log](persistent-event-logs.md) | keeps the full raw history outside the context | masking changes the view; the log keeps every output |
| [Memory offloading](memory-offloading.md) | agent saves chosen facts and outputs to files | save a big output to a file, then mask it to a path |
| [Compaction](compaction.md) | replaces old turns with a summary | mask first (free); compact only when that's not enough |
| **Observation masking** | hides old tool outputs, keeps reasoning and actions | — |
| Context isolation | gives subagents their own clean context | a subagent's observations never enter the main context at all |

## Papers

* [The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management](https://arxiv.org/abs/2508.21433) (Lindenbauer et al., JetBrains Research, 2025)
