# Context Management 

## Patterns

* [persistent event log](persistent-event-logs.md) — append-only record of every message, tool call and result, stored outside the model; the context window is a view built from it
* [memory offloading](memory-offloading.md) — agent writes chosen facts, plans and big outputs to files or a store outside the context, and reads them back on demand
* [compaction](compaction.md) — when the context is nearly full, replace older turns with a structured summary and keep the recent ones in full
* [observation masking](observation-masking.md) — replace old tool outputs with a short placeholder, keep the agent's reasoning and actions; plain code, no LLM call
* [context isolation](context-isolation.md) — keep information out of the main context: subagents with their own window, progressive disclosure (load only when needed), sandboxed state

## References

* [Langchain Context Management Taxonomy](https://www.langchain.com/blog/context-engineering-for-agents)