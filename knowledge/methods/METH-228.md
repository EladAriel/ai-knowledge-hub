# METH-228: deepsense.ai SensAI: one agent, each source searched its own way

## Summary

Company answers live in Notion, a handbook, a skills table, HubSpot and Slack. Copying it all into one vector database breaks tables, misses fresh Slack threads, and ignores who is allowed to see what. The fix: each source is a tool. SQL for the skills table, hybrid search for the handbook (whole pages plus owner and draft status), a live Slack API for threads, and a small sub-agent for HubSpot. Tools run as the signed-in user, so each source enforces its own permissions. Why it matters: it's a clear real-world map for a company brain. It's a consultancy write-up, with no quality or cost numbers. They say the tool descriptions decide when the agent searches at all. Next step: list your sources and mark each one: table → SQL, docs → search, fast-changing → live API. For: architects and product.

## Details

Reported Nov 28. Complements the end-to-end practice in PIPE-043 and the join test in EVAL-051.

## Sources

- [deepsense.ai SensAI](https://deepsense.ai/blog/from-classic-rag-to-agentic-rag-how-retrieval-architectures-evolve-in-production/)
