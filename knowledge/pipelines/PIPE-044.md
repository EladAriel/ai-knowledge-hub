# PIPE-044: Pipeline: ingestion and connectors — derived items keep their source IDs, and a change re-derives them in the same sync

## Summary

The ingestion angle (Nov 29): every derived item, such as a summary, entity, graph edge or memory fact, stores the source IDs it came from. When a source is edited or deleted, re-derive or drop everything linked to it in the same sync job, not in a later cleanup.

## Details

This differs from earlier ingestion angles (PIPE-008, PIPE-017, PIPE-023, PIPE-035), which were about connector contracts, event-driven hashes, or making a chunk sync safe to repeat. The practice is lineage for derived artifacts, cleaned up in the same job as the source change.

See also METH-229 (KnowledgeClaw), METH-047 (AfterDeleteBench) and EVAL-052 (connector coverage check).

Dec 8 evening update: the ingestion practice is a new item, PIPE-054 (start the change feed before the backfill, and import the newest items first). The mid-backfill change test is EVAL-062.

## Sources

- [PIPE-008: ingestion and connectors](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-008.md)
- [PIPE-017: ingestion contracts and trust tiers](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-017.md)
- [PIPE-023: event-driven ingestion with page hashes, resume and a completion marker](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-023.md)
- [PIPE-035: ingestion and connectors — make every sync safe to repeat](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-035.md)
- [METH-229: KnowledgeClaw: when a file changes, the facts built from it change too](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-229.md)
- [Change feed before backfill (PIPE-054)](https://roundz.ai/blog/system-design-enterprise-rag-assistant)
