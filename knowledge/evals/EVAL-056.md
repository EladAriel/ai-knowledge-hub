# EVAL-056: Eval: deleted-doc tombstone test

## Summary

Half a day (Dec 3). Delete or edit 20 source docs and run a sync. Then search exact phrases from the old text. Count how often old text still shows up in the top 10 across the vector index, the keyword index, summaries, and the cache. Target: 0.

## Details

What it catches: a sync that updates the raw index but leaves a stale wiki page, summary, or cached answer built from a deleted or edited source.

Complements the indexing practice in PIPE-048. Related: EVAL-044 checks whether an unchanged re-sync creates new or re-embedded chunks and whether the document count changes; it does not search stale phrases after a real delete or edit. See also METH-229 and PIPE-035.

## Sources

- [PIPE-048: indexing — derived items list their source docs, so deletes reach them](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-048.md)
- [EVAL-044: re-sync churn test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-044.md)
- [METH-229: KnowledgeClaw: when a file changes, the facts built from it change too](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-229.md)
- [PIPE-035: ingestion and connectors — make every sync safe to repeat](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-035.md)
