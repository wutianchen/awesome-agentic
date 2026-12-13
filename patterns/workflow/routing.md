# Routing

A **workflow** pattern: first classify the input, then send it to the one handler built for that kind of input. Each handler can have its own prompt, tools or model. A classifier makes the choice, but your code defines the branches and does the dispatch.

From [Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents), the second of its workflow patterns after [prompt chaining](prompt-chaining.md).

## Shape

```text
                       ┌─► handler A  (prompt / tools / model for A)
input ─► classifier ───┼─► handler B
          (LLM or code)├─► handler C
                       └─► fallback   (unsure / unknown)
```

* the **classifier** answers only "which kind is this?", usually as one label from a fixed list
* each **handler** does one job well, without a prompt that tries to cover every case
* a **fallback** catches labels outside the list and low-confidence answers

## Example: a support inbox

```text
"I was charged twice" ─► classify ─► billing ──► billing prompt + refund tool
                                   ├─ bug ─────► tech prompt + logs search
                                   ├─ question ► docs RAG, small cheap model
                                   └─ other ───► human
```

| Step | What happens | Output |
|---|---|---|
| classify | "Label this message: billing, bug, question or other. Answer one word" | `billing` |
| gate | code checks the label is in the list; if not, use `other` | pass |
| dispatch | code calls the billing handler | — |
| handle | billing prompt with a `lookup_charges` and `issue_refund` tool | "I see two charges on 3 Dec; I've refunded one." |

Without routing, one prompt must hold the billing rules, the debugging steps and the docs at once. Improving one case then tends to break another.

## In code

```python
HANDLERS = {
    "billing":  handle_billing,    # own prompt + refund tools
    "bug":      handle_bug,        # own prompt + log search
    "question": handle_question,   # docs RAG on a cheap model
}

label = llm(f"Label as billing, bug, question or other. One word:\n{msg}").strip()
handler = HANDLERS.get(label, handle_by_human)   # fallback for "other" or bad labels
reply = handler(msg)
```

## Common uses

| Route by | Example |
|---|---|
| **topic** | support tickets to billing, technical or sales |
| **difficulty / cost** | easy questions to a small fast model, hard ones to a large model |
| **language or format** | Python vs SQL vs config files to different prompts |
| **intent** | "explain this code" vs "fix this bug" vs "write tests" in a code assistant |

## How to classify

| Classifier | Good for |
|---|---|
| **LLM call** (small model, fixed label list) | free text where the categories are fuzzy |
| **plain code** (regex, file extension, keyword) | clear signals such as `.sql` files or `/fix` commands; free and exact |
| **embedding similarity** to example inputs | many categories, cheap at volume |
| **trained classifier** | high volume with labelled data |

## When to use

| Use it when | Don't use it when |
|---|---|
| inputs fall into distinct kinds that need different handling | all inputs are handled the same way |
| one prompt keeps getting worse as you add cases | the categories overlap heavily, so misroutes would be common |
| you want cheap models for easy cases | the next step depends on what you find mid-task (use an agent loop) |

**Watch out:** a wrong label sends the input down the wrong branch, and the handler never sees the other options. Measure classifier accuracy, keep a fallback, and log the label on every request.

## Compared with nearby patterns

| Pattern | Who controls the flow | Shape |
|---|---|---|
| [Prompt chaining](prompt-chaining.md) | your code, fixed order | A ─► B ─► C |
| **Routing** | your code dispatches on a classifier's label | A ─► (B or C) |
| Parallelisation | your code, steps at once | A, B, C together ─► merge |
| Agent loop | the model decides the next step each turn | think ─► act ─► observe ─► repeat |

In code agents, routing appears as model selection (a cheap model for simple edits, a large one for planning) and as slash commands or skills that pick a specialised prompt for the task.
