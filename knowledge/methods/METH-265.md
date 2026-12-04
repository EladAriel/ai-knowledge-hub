# METH-265: OntoGr Agent Memory: facts with a source and a valid-from/to date

## Summary

Memory and knowledge-graph layers store "facts" that go stale or conflict, and you can't tell where a fact came from. OntoGr Agent Memory is a Python library: every fact keeps the exact quote and the source it came from. A new value closes the old one, so you can ask "what was true on date X." It merges duplicate entities, and conflicts go to rules, one model call, or a person. It runs on Neo4j or FalkorDB. Apache-2.0, 13 stars, created 2026-10-25, with commits on Dec 2 (including removal of its retrieval engine). Same team as the OntoGr graph repo flagged on Nov 30 (METH-239), not a rebrand. It is a clean, readable reference for the enrichment layer, in the same line as Graphiti/Zep-style temporal graphs, not a new idea. Early, no benchmark numbers, and the API is still changing.

## Details

Reported Dec 2. Next step: read the data model, but don't use it in production yet. For: devs. The repo is a source on this row, not a separate TOOL row. See also PIPE-047 and METH-145.

## Sources

- [ontogr/ontogr-agent-memory](https://github.com/ontogr/ontogr-agent-memory)
