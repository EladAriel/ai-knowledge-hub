# PIPE-073: Pipeline: enrichment — score extraction on each chunk, not only on final answers

## Summary

Today's enrichment angle, from the Dec 28 review: score extraction on each chunk, not only on final answers. Coverage: did each key sentence get captured? Compactness: are there duplicate or extra items? CoverKG (arXiv, Dec 22) trains the extractor on both scores. It improved answers on 12 of 15 test setups, and cut graph nodes by 48% and edges by 70% on average. No code link found.

## Details

From a Dec 28 review (Practice of the day: enrichment) (stage: enrichment, after parsing/chunking yesterday; next: indexing). The review notes a quiet holiday week with no new arXiv papers since Dec 24. This differs from earlier enrichment angles such as PIPE-065 (check that every extracted entity or relation appears in its source text). The identity-link check eval from the same review is EVAL-085.

## Source notes

### Practice

Evaluate information extraction separately for every chunk, rather than evaluating only the final answers.

- **Coverage:** Was every important sentence captured?
- **Compactness:** Does the extracted output contain duplicate or unnecessary items?

### Evidence and limitation

- CoverKG (arXiv, Dec 22) trains the extraction model using both of these scores.
- It improved answers in 12 of 15 test configurations.
- On average, it reduced the number of graph nodes by 48% and the number of edges by 70%.
- No link to code was found.

## Sources

- [CoverKG (arXiv, Dec 22)](https://arxiv.org/abs/2612.36662)
