# PIPE-056: Pipeline: enrichment — a versioned rulebook for entity rules

## Summary

The enrichment angle (Dec 10): keep your entity rules in a rulebook file with version numbers, and save the rulebook version on every extracted entity. When a rule changes, re-extract only the affected types, review the differences, then switch over.

## Details

This differs from earlier enrichment angles (PIPE-010, PIPE-019, PIPE-028, PIPE-037, PIPE-047), which were about entity resolution, keeping source wording apart from conclusions, or dated facts. The added rule is about the rules themselves: version the rulebook, record which version produced each entity, and re-extract only the affected types when a rule changes.

The source note's main item on this topic is METH-330 (ReDefiNER: entity extraction driven by a plain-English rulebook). The injection marker test is EVAL-064.

## Sources

- [PIPE-047: enrichment — facts get dates, not overwrites](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-047.md)
- [METH-330: ReDefiNER: pull out entities using a plain-English rulebook](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-330.md)
- [EVAL-064: injection marker test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-064.md)
