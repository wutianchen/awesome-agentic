# Orchestrator–Workers

A **workflow** pattern: a central LLM (the **orchestrator**) looks at the task, decides at run time which subtasks it needs, hands each one to a **worker** LLM call, then combines the results. Your code still runs the loop: plan, dispatch, combine.

From [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents), the fourth of its workflow patterns after [prompt chaining](prompt-chaining.md), [routing](routing.md) and [parallelisation](parallization.md).

The key difference from [parallelisation](parallization.md): there, **your code** fixes the subtasks before the run. Here, **the orchestrator LLM** chooses them after it sees the input, so the number and kind of subtasks change from task to task.

## Shape

```text
                 ┌─► worker 1: subtask chosen by orchestrator ─┐
task ─► orchestrator ─► worker 2: …                            ├─► orchestrator ─► result
        (plan:   └─► worker N: …                               ┘    (combine,
         which subtasks?)                                           check, maybe
                                                                    send more work)
```

* **orchestrator**: plans, splits the task and writes each worker's instructions; later, it merges the results
* **workers**: each gets one subtask and only the context it needs; they often run in parallel
* **combine**: the orchestrator joins the outputs, and may send follow-up work if something is missing

## Example: "add a `deleted_at` field to the User model"

You can't know in advance which files need to change. The orchestrator finds out, then splits the work.

```text
orchestrator: "this touches the model, a migration, the API and the tests"
   ├─► worker 1: "add deleted_at to models/user.py"
   ├─► worker 2: "write a migration in migrations/"
   ├─► worker 3: "hide deleted users in api/users.py"
   └─► worker 4: "add tests for soft delete in tests/test_users.py"
orchestrator: reviews the four diffs, checks they fit together ─► one change
```

| Step | Who | Output |
|---|---|---|
| plan | orchestrator | 4 subtasks, each with a file and an instruction |
| work | 4 workers, in parallel | 4 diffs |
| combine | orchestrator | one consistent change; asks worker 3 again if the API diff misses a case |

A different request, such as "rename a config key", might give one subtask or ten. That variable plan is why this pattern exists.

## In code

```python
import asyncio, json

async def orchestrate(task):
    plan = json.loads(await llm(
        f"Split this task into independent subtasks. "
        f'Return JSON: [{{"name": ..., "instruction": ...}}]\n{task}'
    ))
    results = await asyncio.gather(*[
        llm(f"Do only this subtask:\n{s['instruction']}") for s in plan   # workers
    ])
    return await llm(
        f"Task: {task}\nCombine these results into one answer, fixing conflicts:\n"
        + "\n\n".join(f"## {s['name']}\n{r}" for s, r in zip(plan, results))
    )
```

## Common uses

| Use | Orchestrator decides |
|---|---|
| coding changes across many files | which files to change and what each change is |
| research or search | which sources or queries to look into |
| writing a long report | the sections, then each is drafted separately |
| analysing a large codebase | which folders or modules each worker reads |

## When to use

| Use it when | Don't use it when |
|---|---|
| you can't predict the subtasks until you see the input | the subtasks are always the same (use [parallelisation](parallization.md), cheaper and more predictable) |
| the work splits into mostly independent pieces | every piece depends tightly on the others (one agent keeps the context better) |
| one context is too small for the whole task | the task is small: planning and combining add calls, tokens and latency |

**Watch out**

* **bad plans spread**: if the orchestrator splits the task wrongly, every worker does the wrong thing. Let it re-plan after seeing results
* **workers lack context**: each sees only its instruction, so the orchestrator must give it enough detail (file names, constraints, interfaces)
* **conflicts at the merge**: workers editing related code can clash; check the combined result, for example by running the tests

## Compared with nearby patterns

| Pattern | Who controls the flow | Shape |
|---|---|---|
| [Prompt chaining](prompt-chaining.md) | your code, fixed order | A ─► B ─► C |
| [Routing](routing.md) | your code dispatches on a classifier's label | A ─► (B or C) |
| [Parallelisation](parallization.md) | your code, fixed split, calls at once | A, B, C together ─► merge |
| **Orchestrator–workers** | an LLM decides the subtasks at run time; your code runs them | plan ─► (W1, W2, …) ─► combine |
| Agent loop | the model decides the next step each turn | think ─► act ─► observe ─► repeat |

It sits between workflows and agents: the plan is dynamic like an agent's, but the plan ─► dispatch ─► combine structure is fixed in code.

In code agents, this is the **subagent** pattern: Claude Code's main agent spawns subagents (the Agent / Task tool) for searches or separate pieces of work, then combines what they report. Multi-agent add-ons such as oh-my-claudecode's `team` mode and Anthropic's multi-agent research system work the same way.
