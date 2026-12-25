# EVAL-074: Eval: schema-shift check

## Summary

Under a day (Dec 19). Take 20 docs and extract them twice: once with the default or demo schema, once with your own company schema. Count the relations that are wrong or missing a source quote each time. This shows how much quality you lose when the schema changes.

## Details

The Dec 19 eval to try (stage: enrichment). It goes with PIPE-065 and METH-395, whose relation F1 drops to 0.27–0.31 with a schema other than the tuned one. For checking entity merges, see the entity-resolution merge audit (EVAL-037).

## Sources

- [PIPE-065: Pipeline: enrichment — check that every extracted entity or relation appears in its source text](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-065.md)
- [METH-395: ontology-anything: graph extraction that keeps only facts found in the source](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-395.md)
