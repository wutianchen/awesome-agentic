# Context Isolation

A context-management pattern: **don't put everything into one context window**. Split the information so each LLM call sees only what it needs for its job, and keep the rest somewhere else: in another agent's context, on disk, in a sandbox, or not loaded yet.

Notes as of 2026-12-13, from general knowledge; product details were not re-checked.

The other patterns in this folder clean up a context that has already filled. Context isolation stops it filling in the first place.

## Three forms

| Form | Isolates by | Idea |
|---|---|---|
| **Subagents** | **agent**: work happens in a separate context | a helper does the messy work in its own window and returns only a short result |
| **Progressive disclosure** | **time**: load information only when it's needed | show a short index first; load the full content only when the task calls for it |
| **Sandboxed state** | **place**: data stays in an execution environment | big data lives in variables or files the agent's code works on, not in the prompt |

## 1. Subagents

```text
main agent context (stays small)
┌─────────────────────────────────────────────────────┐
│ goal · plan · decisions                              │
│ "find where auth tokens are checked" ─┐             │
│                                        │ delegate    │
│ ◄── result: "api/middleware.py:42,    │             │
│      checks expiry with UTC" (≈100     │             │
│      tokens)                           ▼             │
└────────────────────────────────── subagent context ─┤
                                   │ grep ×12, read 9 files,  │
                                   │ 60k tokens of output      │
                                   │ ─► thrown away after       │
                                   └───────────────────────────┘
```

* the subagent starts with a **fresh, clean context** and a focused instruction
* it can read, search and fail as much as it likes; none of that reaches the main agent
* it returns a **condensed result**, so the main context grows by a hundred tokens, not sixty thousand
* several subagents can run in parallel, each on its own part (see [orchestrator–workers](../workflow/orchastrator-worker.md))

**Example**: "upgrade the logging library across the repo". The main agent sends one subagent to list every call site, then one subagent per module to make the change. Each module's file contents stay in that subagent's context. The main agent only sees "module X: 14 calls updated, tests pass".

**Watch out**

* **lost context**: the subagent knows only what you tell it. Give it the goal, constraints, file names and what "done" looks like
* **conflicting work**: subagents that edit related code can't see each other's decisions; split along clean boundaries, or let them only *read* and keep edits in the main agent
* **cost**: each subagent rebuilds its own context, so total tokens go up even though the main context stays small

## 2. Progressive disclosure

```text
always in context       loaded when relevant              loaded only if needed
──────────────────      ─────────────────────────         ──────────────────────────
skill name +       ──►  full SKILL.md instructions  ──►   referenced files, scripts,
one-line description                                       examples, reference docs
(~50 tokens each)       (hundreds–thousands of tokens)     (any size)
```

* the agent first sees a **short index** (names and one-line descriptions)
* when a task matches, it **opens** the full item
* deeper detail stays in further files it opens only if it needs them

| Where | Always loaded | Loaded on demand |
|---|---|---|
| **Skills** (Claude Code, [agentskills.io](https://agentskills.io/specification)) | each skill's name and description | the `SKILL.md` body, then its linked files and scripts |
| **Tool search / deferred tools** | tool names | a tool's full schema, fetched when the agent wants to call it |
| **File system** | the directory tree, or nothing | file contents, read with a tool when needed |
| **Docs and notes** | a `README` or index with links | the linked pages |

**Example**: an agent has 200 skills. Loading all of them would take most of the context. With progressive disclosure, it sees 200 one-line descriptions (~10k tokens), picks `pdf-forms`, then loads only that skill's instructions.

**Write for it**: descriptions must say *when* to use the item, or the agent won't know to open it.

## 3. Sandboxed state

```text
agent context:  "df has 2.1M rows; 3% have null email; top country: DE (41%)"
                    ▲ only the printed summary comes back
code sandbox:   df = load("orders.parquet")      ◄── 2.1M rows live here, never in the prompt
                print(df.email.isna().mean(), df.country.value_counts().head(3))
```

* the agent writes code that runs in a sandbox (Python, shell); big data stays in **variables or files** there
* only what the code **prints** enters the context
* this is how CodeAct-style agents and "code execution with MCP" keep large tool results out of the prompt

## In code: a subagent as a tool

```python
def research(question: str) -> str:
    """Tool for the main agent: investigate in a separate context, return a short answer."""
    sub_history = [
        {"role": "system", "content": "You are a code search helper. Investigate, then "
                                      "answer in under 150 words with file:line references."},
        {"role": "user", "content": question},
    ]
    answer = run_agent_loop(sub_history, tools=[grep, read_file])   # may use 100k tokens
    return answer                                                   # main agent sees only this

main_tools = [research, edit_file, run_tests]
```

## Where you see it

| System | Form |
|---|---|
| Claude Code | subagents (the Agent / Task tool, custom agents in `.claude/agents/`); skills loaded by description; deferred tools fetched by search |
| Claude Agent SDK / Codex / other harnesses | subagent definitions with their own prompt, tools and context |
| Anthropic multi-agent research system | a lead agent sends subagents to research in parallel, each with its own context, and combines their findings |
| oh-my-claudecode, other orchestration add-ons | specialist agents (explore, executor, reviewer) with separate contexts |
| CodeAct, smolagents, code execution with MCP | data stays in the sandbox; only printed results return |

## Design rules

| Rule | Why |
|---|---|
| **Isolate reading, share deciding** | let subagents search and read; keep key decisions and edits where the full picture is |
| **Brief subagents fully** | the goal, constraints, relevant paths and the expected output format; they can't ask what you meant |
| **Ask for a short, structured result** | "under 150 words, with file:line" stops the subagent dumping its whole context back |
| **Write good index entries** | progressive disclosure only works if the one-line description tells the agent when to open it |
| **Pass big results by file** | a subagent can write a report to disk and return the path ([memory offloading](memory-offloading.md)) |
| **Don't split tightly coupled work** | agents that need each other's every decision should be one agent |

## When to use

| Use it when | Don't use it when |
|---|---|
| a step needs lots of reading but produces a short answer (search, research, analysis) | the task is small; a subagent's setup costs more than it saves |
| you have many skills, tools or docs that are rarely all needed | the pieces depend tightly on each other's details |
| parts of a task are independent and can run in parallel | token cost matters more than context size: isolation often uses more tokens in total |

## Compared with the other context-management patterns

| Pattern | What it does | Relation to context isolation |
|---|---|---|
| [Persistent event log](persistent-event-logs.md) | keeps the full raw history outside the context | each subagent can keep its own log, for audit and debugging |
| [Memory offloading](memory-offloading.md) | agent saves chosen facts and outputs to files | subagents share results through files instead of the main context |
| [Compaction](compaction.md) | replaces old turns with a summary | a subagent's returned result is like a summary written by the one that did the work |
| [Observation masking](observation-masking.md) | hides old tool outputs | with a subagent, those outputs never enter the main context at all |
| **Context isolation** | keeps information out of the main context: separate agents, load on demand, sandbox | prevents filling, rather than cleaning up after |

## References

* [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
* [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
* [Anthropic: Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
* [Anthropic: Code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp)
* [Cognition: Don't build multi-agents](https://cognition.ai/blog/dont-build-multi-agents) — the case against splitting context too eagerly
