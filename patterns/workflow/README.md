# Workflow Design Pattern

[Anthropic: Building effective agents](https://www.anthropic.com/research/building-effective-agents)

* [Prompt Chaining](prompt-chaining.md) — fixed sequence of LLM calls, each working on the previous output, with code gates between steps
* [Routing](routing.md) — classify the input, then dispatch it to one specialised handler (own prompt, tools or model)
* [Parallelisation](parallization.md) — run several LLM calls at once and merge in code: different subtasks (sectioning) or the same task several times (voting)
* [Orchestrator–Workers](orchastrator-worker.md) — an orchestrator LLM picks the subtasks at run time, hands each to a worker, then combines the results
