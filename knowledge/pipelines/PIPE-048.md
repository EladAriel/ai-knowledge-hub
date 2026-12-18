# PIPE-048: Pipeline: indexing — derived items list their source docs, so deletes reach them

## Summary

The indexing angle (Dec 3): derived items (wiki pages, summaries) should list their source doc IDs, so edits and deletes reach them too. Store the model name and version on every vector. When the model changes, build the new index next to the old one, test it, then switch an alias over — that alias practice is already on PIPE-011 and PIPE-020; the added rule is the source-ID link on derived items.

## Details

This differs from earlier indexing angles (PIPE-011, PIPE-020, PIPE-029, PIPE-038). PIPE-011 and PIPE-020 already said to store the embedding model and version, and to switch a new index in with an alias. PIPE-026 already said a compiled wiki should cite raw doc IDs. The practice is the delete path: when a source doc is edited or removed, anything built from it (wiki pages, summaries, and cached answers) must be reachable from that source ID.

Who owns it: Architects require a source-doc-ID field on every derived item and keep the model version on every vector. Devs implement the link and the alias switch already described on PIPE-011 and PIPE-020. Product reviews the deleted-doc tombstone test (EVAL-056).

See also PIPE-026, PIPE-035 (record deletions instead of dropping them), METH-229 (KnowledgeClaw: facts remember their source files) and EVAL-056.

Dec 11 update: the indexing angle is a new row, PIPE-057 (index relationships, not just text: save shared fields such as owner, team, customer, linked tickets and tags, and rank related docs by shared values). The related-doc lookup eval is EVAL-065; another eval from the same day is the MemCtrl memory-control check, EVAL-066.

## Sources

- [PIPE-011: indexing with alias switch and rollback](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-011.md)
- [PIPE-020: embedding model upgrade as an index migration](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-020.md)
- [PIPE-029: indexing (hybrid index, compression tuned on your data, filter in-query)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-029.md)
- [PIPE-038: indexing — filter during the search, and keep a raw-text field](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-038.md)
- [PIPE-026: end-to-end search plus a compiled wiki](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-026.md)
- [PIPE-057: indexing — index relationships, not just text (shared fields for related docs)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-057.md)
- [EVAL-065: related-doc lookup](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-065.md)
- [EVAL-066: MemCtrl memory-control check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-066.md)
