# METH-394: Databricks Unity Ontology (formerly Genie Ontology): one governed layer of business definitions, served over MCP

## Summary

Problem: Databricks says 75% of enterprises use 2 or more AI models or agent harnesses, so a term like "active customer" gets defined differently by each agent. Solution: Genie Ontology was renamed Unity Ontology and moved into Unity Catalog, Databricks' data catalog. Any agent that speaks MCP can read the shared definitions. The open-source code is only on a branch, not merged into `main`. What the open code actually does: search only returns pages that contain every query word (strict keyword matching). The MCP feedback tool only writes a log line and saves nothing. An audit says the OntoRank ranking stays proprietary. Why it matters: big vendors are moving toward one governed layer of business definitions, served over MCP. The open version is still a basic prototype. Next: if you design a shared definitions store, use its data model (Domains, Pages, Snippets) as a reference, not its search. Who adopts: architects, product.

## Details

Reported Dec 19 (stage: enrichment). Recommendation: Watch, or Pilot if already on Unity Catalog; medium effort. It also includes shared data permissions, synced knowledge (Snippets) and RDF/OWL support, and is described as the first open standard for an enterprise context layer. The 91% figure is a vendor claim only, and the open-source code is a prototype on the way to 1.0.

## Sources

- [Databricks blog, Dec 16](https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai)
- [Open-source branch](https://github.com/unitycatalog/unitycatalog/tree/ontology)
- [Databasin code audit](https://www.databasin.ai/news/databricks-unity-ontology-oss-audit/)
