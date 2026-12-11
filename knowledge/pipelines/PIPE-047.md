# PIPE-047: Pipeline: enrichment — facts get dates, not overwrites

## Summary

The enrichment angle (Dec 2): when an extracted fact changes (owner, limit, part revision), don't overwrite it. Close the old value with a "valid until" date, add the new one with its source, and mark conflicts as "disputed" instead of picking one silently.

## Details

This differs from earlier enrichment angles (PIPE-010, PIPE-019, PIPE-028, PIPE-037). PIPE-037 already said to keep what the source said apart from what we concluded. The practice is about time: a changed fact keeps its old value under a valid-until date, so you can ask what was true on a past date.

Who owns it: Architects define the valid-from / valid-until fields and the disputed mark. Devs implement close-and-add instead of overwrite. Product reviews the changed-fact test (EVAL-055).

See also PIPE-037, EVAL-045 (enrichment stability), EVAL-055 (changed-fact test), METH-145 (DISCERN: keep dates and decide when reading) and METH-265 (OntoGr Agent Memory).

Dec 10 update: the enrichment angle is a new item, PIPE-056 (a versioned rulebook for entity rules: store the rulebook version on every extracted entity, and re-extract only the affected types when a rule changes). The injection marker test is EVAL-064.

## Sources

- [PIPE-010: enrichment (extraction + entity resolution)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-010.md)
- [PIPE-019: enrichment with three-way entity resolution](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-019.md)
- [PIPE-028: enrichment and entity resolution](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-028.md)
- [PIPE-037: enrichment — keep what the source said apart from what we concluded](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-037.md)
- [EVAL-055: changed-fact test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-055.md)
