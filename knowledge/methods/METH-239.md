# METH-239: Agentic GraphRAG: one graph that links documents to decisions, and flags them when a source changes

## Summary

Agents decide, then forget why. When a document changes, nobody knows which old decisions are now wrong. Agentic GraphRAG (ontogr/agentic-graphrag) links documents to passages to agent tasks to decisions in one graph. A citation check flags sources that were cited without being read. When a source changes, linked decisions are flagged for review. The schema can be JSON, Pydantic or OWL; the graph can be Neo4j or FalkorDB; it includes an MCP server. Parsing keeps tables apart from text. Apache-2.0, 175 stars, updated that day. The README has no quality numbers, and no permission model was seen. This is a design reference, not a proven system. The source note calls it the closest open-source match to "a company brain that remembers its decisions," and a reference design for human review in agent workflows.

## Details

Reported Nov 30. Next step: read its "decision traces" guide, about 30 minutes. For: architects and devs. Earlier GraphRAG items do not cover this repo. Dec 2 update: the same OntoGr team published ontogr-agent-memory (METH-265), a library for facts with a source quote and valid-from/to dates. The source note says it is not a rebrand of this repo. Recommendation here is unchanged: this GraphRAG repo stays a design reference.

## Sources

- [Agentic GraphRAG](https://github.com/ontogr/agentic-graphrag)
- [OntoGr Agent Memory (see METH-265)](https://github.com/ontogr/ontogr-agent-memory)
