# METH-509: PolysemyQA and DeNoM: GraphRAG mixes up things that share a name

## Summary

Problem: graph search often merges items with the same name, so a project called "Atlas" and a customer called "Atlas" can become one item. Solution: the new PolysemyQA benchmark tests this. The authors' add-on, DeNoM, splits merged items and removes the ones that don't fit the question. Numbers: adding documents about different things with the same names lowered accuracy by 8.5–10.5 points across three systems. DeNoM raised LightRAG from 27.0% to 36.7% on this benchmark. Limits: it adds LLM calls and delay. No code link found. Next: pick 10 names your company uses for more than one thing and check whether your graph merges them.

## Details

From a Dec 31 review (architects). Related: PIPE-010 (enrichment: extraction and entity resolution) and EVAL-068 (lookalike trap test).

## Source notes

### Problem and solution

- Audience: architects.
- **Problem:** Graph-based search frequently combines entities that have identical names. For instance, a project named "Atlas" and a customer named "Atlas" may be treated as a single entity.
- **Solution:** The new PolysemyQA benchmark measures this problem. DeNoM, an add-on from the same authors, separates entities that were merged and discards those that are irrelevant to the question.

### Results and limitations

- Introducing documents about distinct entities with identical names reduced accuracy by 8.5–10.5 points in three different systems.
- On PolysemyQA, DeNoM improved LightRAG's accuracy from 27.0% to 36.7%.
- DeNoM requires additional LLM calls and increases latency.
- No link to code was found.

### Next step

- Choose 10 names that your organization uses for multiple different things, and determine whether your graph combines those things.

## Sources

- [PolysemyQA paper (arXiv, Dec 30)](https://arxiv.org/abs/2612.48147)
