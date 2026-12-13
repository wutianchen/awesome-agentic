# Parallelisation

A **workflow** pattern: run several LLM calls **at the same time**, then combine their outputs in code. Your code decides up front how many calls run and how the results merge.

From [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents), the third of its workflow patterns after [prompt chaining](prompt-chaining.md) and [routing](routing.md).

It comes in two forms:

| Form | Each call gets | Merge | Goal |
|---|---|---|---|
| **Sectioning** | a **different** subtask | join the parts | speed, and focus per part |
| **Voting** | the **same** task (maybe a different prompt or model) | majority, threshold or "any says yes" | confidence |

## Shape

```text
SECTIONING                                  VOTING
           ┌─► LLM: part A ─┐                         ┌─► LLM: attempt 1 ─┐
input ─► split ─► LLM: part B ─┼─► join ─► result   input ─┼─► LLM: attempt 2 ─┼─► vote ─► result
           └─► LLM: part C ─┘                         └─► LLM: attempt 3 ─┘
```

* the calls are **independent**: none needs another's output, so they can run at once
* the **split** and the **merge** are plain code, fixed before the run starts
* total time ≈ the slowest call, not the sum of all calls

## Example 1, sectioning: review a pull request

```text
diff ─┬─► security reviewer     ─► "SQL built from user input, line 42" ─┐
      ├─► performance reviewer  ─► "N+1 query in list_orders"           ├─► merge ─► one review comment
      └─► style / tests reviewer ─► "no test for the new endpoint"      ─┘
```

Each reviewer gets a short, focused prompt. One prompt that asks for "security, performance and style" tends to cover one aspect well and skim the rest.

## Example 2, voting: is this a real bug?

| Call | Prompt | Answer |
|---|---|---|
| 1 | "Is this a real bug? Answer yes or no, with a reason" | yes |
| 2 | same question, different model | yes |
| 3 | "Try to prove this is *not* a bug" | no |
| vote | code keeps the finding if ≥ 2 of 3 say yes | **keep** |

[Adversarial review](adversarial-review.md) is a fuller version of this idea.

## In code

```python
import asyncio

async def review(diff):
    security, perf, style = await asyncio.gather(          # sectioning
        llm(f"Review only for security issues:\n{diff}"),
        llm(f"Review only for performance issues:\n{diff}"),
        llm(f"Review only for style and missing tests:\n{diff}"),
    )
    return "\n\n".join([security, perf, style])

async def is_real_bug(finding):
    votes = await asyncio.gather(*[                        # voting
        llm(f"Is this a real bug? Answer yes or no:\n{finding}") for _ in range(3)
    ])
    return sum(v.strip().lower().startswith("yes") for v in votes) >= 2
```

## Common uses

| Form | Example |
|---|---|
| sectioning | review code from several angles at once |
| sectioning | one call answers the user while another checks the input for unsafe content (guardrail) |
| sectioning | summarise each chapter or file separately, then join the summaries |
| voting | flag content as unsafe if any of several prompts says so |
| voting | sample several answers to a maths or coding problem and keep the most common (self-consistency) |
| voting | generate several patches and keep the one that passes the tests |

## When to use

| Use it when | Don't use it when |
|---|---|
| the subtasks don't depend on each other | step B needs step A's output (use [prompt chaining](prompt-chaining.md)) |
| several narrow prompts beat one broad one | the subtasks aren't known until you start (use an orchestrator–worker or agent) |
| you need more confidence than one call gives | cost matters more than speed or confidence: it's N calls, N× the tokens |

**Watch out:** merging is the hard part. Sectioned outputs can repeat or contradict each other, and votes on free text need a clear yes/no or a label to count.

## Compared with nearby patterns

| Pattern | Who controls the flow | Shape |
|---|---|---|
| [Prompt chaining](prompt-chaining.md) | your code, fixed order | A ─► B ─► C |
| [Routing](routing.md) | your code dispatches on a classifier's label | A ─► (B or C) |
| **Parallelisation** | your code, fixed split, calls at once | A, B, C together ─► merge |
| [Orchestrator–workers](orchastrator-worker.md) | an LLM decides the subtasks at run time, then they run in parallel | plan ─► (W1, W2, …) ─► combine |
| Agent loop | the model decides the next step each turn | think ─► act ─► observe ─► repeat |

In code agents, parallelisation appears as parallel tool calls (several file reads or greps in one turn), several subagents searching different folders, and multi-angle code review.
