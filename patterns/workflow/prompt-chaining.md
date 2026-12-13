# Prompt Chaining

A **workflow** pattern: split a task into a fixed sequence of steps, where each LLM call works on the output of the one before. Your code decides the order, not the model. Between steps you can add **gates**: programmatic checks that stop or retry the chain if an output is wrong.

From [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents), the first of its workflow patterns.

## Shape

```text
input ─► LLM call 1 ─► output 1 ─► [gate] ─► LLM call 2 ─► output 2 ─► LLM call 3 ─► result
                                     │ fail
                                     └─► retry / stop
```

* each call gets one **small, clear job** and only the context it needs
* a **gate** is plain code: does the JSON parse, do the tests pass, is it under 200 words
* the path is **fixed**: no model decides what happens next

## Example: write a commit message for a diff

```text
git diff ─► 1. summarise ─► 2. classify ─► [gate: type in {feat, fix, docs,  ─► 3. write ─► commit message
             "what changed,   "feat, fix,     refactor, test}?]                 "conventional
              per file"        or refactor?"                                     commit, ≤ 72 chars"
```

| Step | Prompt | Output |
|---|---|---|
| 1 | "Summarise what this diff changes, one line per file" | `auth.py: add token refresh; test_auth.py: test it` |
| 2 | "Classify this change as feat, fix, docs, refactor or test" | `feat` |
| gate | code checks the label is in the allowed list | pass |
| 3 | "Write a conventional commit message (≤ 72 chars) from this summary and type" | `feat(auth): refresh expired tokens automatically` |

One big prompt ("read this diff and write a commit message") often works too. Chaining helps when that single prompt gets the details wrong: each step is easier, and you can check and log what happened in the middle.

## In code

```python
summary = llm(f"Summarise what this diff changes, one line per file:\n{diff}")
kind    = llm(f"Classify as feat, fix, docs, refactor or test. Answer one word:\n{summary}").strip()
if kind not in {"feat", "fix", "docs", "refactor", "test"}:   # gate
    raise ValueError(kind)
message = llm(f"Write a conventional commit message (max 72 chars).\nType: {kind}\nSummary: {summary}")
```

## When to use

| Use it when | Don't use it when |
|---|---|
| the task splits cleanly into fixed steps | the steps depend on what you find (use an agent loop) |
| you trade a little latency for accuracy | one prompt already does the job well |
| you want to check or log intermediate results | steps are independent (run them in parallel instead) |

**Common uses**

* draft ─► check against a rubric ─► revise
* outline ─► check the outline ─► write the document
* extract data ─► validate the schema ─► transform ─► load
* translate ─► back-translate ─► compare

## Compared with nearby patterns

| Pattern | Who controls the flow | Shape |
|---|---|---|
| **Prompt chaining** | your code, fixed order | A ─► B ─► C |
| Routing | your code picks one branch from a classifier | A ─► (B or C) |
| Parallelisation | your code, steps at once | A, B, C together ─► merge |
| Agent loop | the model decides the next step each turn | think ─► act ─► observe ─► repeat |

In code agents, you see prompt chaining in fixed pipelines such as plan ─► implement ─► review ─► fix, used by [Agentless](https://arxiv.org/abs/2407.01489) (locate ─► repair ─► validate) and by many slash commands and skills.
