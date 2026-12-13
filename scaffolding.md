# Scaffolding, Harness and Harness Engineering

Notes as of 2026-12-13. The paper section is from reading arXiv:2608.08654; the rest is from general knowledge and the other notes in this repo.

## The terms

**Scaffolding** (or *agent scaffold*) and **harness** (or *agent harness*) mean the same thing: **the software around a language model that turns it into an agent**. The model only produces text; the scaffolding does everything else.

> "A large language model produces text. To make it useful for software work, something must let it read files, run commands and call remote services. That something is a software harness that the industry is calling the agent scaffolding: it takes the user's request, sends it to the model, receives the model's output, executes whatever actions the model asks for, and feeds the results back so the model can continue." — Alier Forment et al., 2026, §1.1

```text
            ┌──────────────── scaffolding / harness ─────────────────┐
user ─────► │ build request: system prompt + context + tool list     │ ─────► model
            │ run the actions the model asks for (shell, files, MCP) │ ◄───── text / tool calls
            │ feed results back, loop until done                     │
            │ + context management, permissions, sessions, UI …      │
            └────────────────────────────────────────────────────────┘
agent = model + scaffolding
```

| Term | Usually means | Typical use |
|---|---|---|
| **scaffolding / scaffold** | everything around the model that makes it act | research papers and evaluations ("same model, different scaffold") |
| **harness / agent harness** | the same thing | industry and product writing (Claude Code, Codex, Anthropic engineering posts) |
| **agent harness (library)** | a harness you `import` into your own code | layer 3 in [the README](README.md#layers-of-using-llm): Claude Agent SDK, Codex SDK, pi SDK |
| **code agent (application)** | a harness with a terminal UI you type into | layer 4: Claude Code, Codex, opencode, pi, tau |
| **evaluation / test harness** | a different thing: the rig that *runs and scores* agents | the paper's "measurement harness", SWE-bench's runner, `lm-evaluation-harness` |

In this repo's layers, "harness" (layer 3) and "code agent" (layer 4) are split by **interface**: a harness you import, a code agent you type into. Papers that say "scaffolding" usually don't make that split and call Claude Code or Codex a scaffolding.

## What a harness contains

| Part | What it does | Examples |
|---|---|---|
| **Agent loop** | request ─► model ─► run tool calls ─► feed results back ─► repeat | ReAct-style loop |
| **Tools** | what the model can do | bash, read/edit file, grep, web fetch, MCP servers |
| **Tool interface** | how tools are offered to the model | full schemas per tool (MCP style), or a shell plus the model's own knowledge of CLIs |
| **Prompting** | system prompt, tool descriptions, project instructions | `CLAUDE.md`, `AGENTS.md`, skills |
| **Context management** | what enters the context and what gets removed | [compaction, masking, offloading, isolation](patterns/context-management/README.md) |
| **Edit reliability** | applying the model's code changes correctly | search-and-replace edits, diffs, retries on mismatch |
| **Permissions and sandbox** | what the model is allowed to do, and where | allow/deny rules, approval prompts, containers |
| **Sessions and state** | resume, fork, history | JSONL transcripts, [event logs](patterns/context-management/persistent-event-logs.md) |
| **Orchestration** | subagents, parallel work | Agent / Task tool, worktrees |
| **Hooks and automation** | code that runs on events, outside the model's control | pre/post tool-call hooks |
| **Cost controls** | keep long runs affordable | prompt caching, cheap models for easy steps |

## Harness engineering

**Harness engineering** is the work of designing and tuning the scaffolding, as opposed to improving the model itself.

```text
how good an agent is = model (training: inside the model) × harness (engineering: outside the model)
```

The agent loop is about 20% of a code agent; the other ~80% is harness engineering: edit reliability, sandboxing, sessions, compaction, prompt caching ([README caveats](README.md#caveats)).

| Activity | Question it answers |
|---|---|
| tool design | which tools, how many, how described, what they return |
| context engineering | what the model sees each turn (a part of harness engineering; see [harness vs context engineering](techniques/context-management/harness_vs_context_engineering.md)) |
| control flow | fixed workflow or free agent loop; when to stop, retry or ask the user ([workflow patterns](patterns/workflow/)) |
| guardrails | permissions, sandboxing, hooks that block unsafe actions |
| verification | run tests, linters or a reviewer before calling work done |
| long-running work | progress files, checkpoints, handing over between sessions |
| measurement | track cost, tokens, success rate per change to the harness |

**Why it matters:** the same model can do much better or much worse depending on the harness. Benchmarks such as SWE-bench report results per **model + scaffold** pair for this reason, and the paper below finds the harness changes cost by an order of magnitude or more.

## Evidence: "The Scaffolding Matters More Than the Interface"

[Alier Forment, Casañ Guerrero, García-Peñalvo, Pereira — arXiv:2608.08654](https://arxiv.org/abs/2608.08654), submitted 2026-08-09.

**Setup.** One fixed software task (six operations against a private git repository), with the same verification every time. Three things were varied independently:

* **scaffolding**: 7 agents
* **model**: 5 language models, including a small local one
* **tool interface**: MCP (a schema for every operation sent with each request) vs CLI (a shell, plus "git and gh are installed")

| Scaffolding | Version | Can use MCP |
|---|---|---|
| Claude Code | 2.1.220 | yes |
| OpenAI Codex | 0.146.0 | yes |
| qwen-code | 0.21.2 | yes |
| Hermes | 2026.8 | yes |
| opencode | 1.18.15 | yes |
| pi | 0.73.1 | no |
| Tau | 0.3.6 | no |

pi and Tau ship no MCP client and act as controls. Tau is an independent Python reimplementation of pi's minimal design, so when the two agree, the result comes from the design rather than one implementation.

**Findings**

* **"The dominant effect was the scaffolding."** The choice of harness changed cost more than the choice of MCP vs CLI
* pi and Tau were **5× to 28× cheaper** than the five MCP-capable scaffoldings, and completed every run they attempted
* for a small 27B model running locally, cost varied **139× across scaffoldings**
* the MCP vs CLI cost ratio was unstable across 13 paired comparisons (0.43× to 29×); 12.9% of MCP spend produced no completed work, against 2.2% for CLI
* agents often ignored the interface they were assigned

**Why minimal harnesses were cheaper here:** Claude Code, Codex, qwen-code and opencode sent the GitHub MCP server's whole catalogue (44 tool descriptions) with **every request**, so a 20-step task sends them 20 times. Hermes fetched tool descriptions on demand (about 7 per request). A CLI harness sends a short tool list and relies on what the model already knows about `git` and `gh`.

**Caveat:** one task, one class of work (git operations); the authors do not claim it holds for every workload.

**Takeaways for harness engineering**

* measure harness changes on cost, not only on success rate
* a big tool catalogue in every request is expensive; prefer fewer tools, tools loaded on demand ([progressive disclosure](patterns/context-management/context-isolation.md#2-progressive-disclosure)), or the CLIs the model already knows
* compare harnesses on the **same model and task** before blaming the model or the protocol

## References

* [The Scaffolding Matters More Than the Interface (arXiv:2608.08654)](https://arxiv.org/abs/2608.08654)
* [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
* [Anthropic: Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)
* [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
* [Harness engineering vs context engineering](techniques/context-management/harness_vs_context_engineering.md) (this repo)
