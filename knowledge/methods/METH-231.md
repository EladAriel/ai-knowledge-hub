# METH-231: Google requires AI tools to use official Workspace MCP or gwscli (Adopt-check)

## Summary

Agents access Gmail, Drive and Calendar directly through the REST API, and Google wants control. From 1 February 2027, every AI-powered tool must go through the official MCP servers or gwscli. An agent that keeps using REST will get only the Standard quota, and will violate the terms. Derived Workspace data (embeddings, a memory index, an org graph) may be kept for at most 30 days, and must not be used for training. The public Gmail MCP server has no send, reply or draft edit (those are for partners only). Since 11 November, an OAuth client also has to be marked as an "AI agent." Why it matters: any company assistant or RAG system that builds a long-term index on Workspace will have to rebuild it once a month, or give it up. This is a real contract change from the source, not a rumor (322 points on HN). Next step: Adopt-check. Map every flow that touches Workspace before February. Effort: medium.

## Details

Reported Nov 27. Sources: [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/) · [the announcement](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html).

## Sources

- [Workspace AI Tools Addendum](https://workspace.google.com/terms/ai-tools/)
- [Google: MCP servers, CLI and usage tiers](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html)
