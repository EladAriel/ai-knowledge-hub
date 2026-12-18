# PIPE-050: Pipeline: retrieval & reranking — the reranker is optional and has to prove itself

## Summary

The retrieval angle (Dec 5): treat the reranker as optional and something it has to prove. Pick k by measuring, not by a default. Keep the first-stage order when sending candidates to an LLM or a decision model. Log how much time the reranker adds.

## Details

This partly corrects the Nov 25 practice on PIPE-040 (pull a wide pool of 50–100, then rerank). Whether that helps depends on the reranker and the data. The evidence is on METH-292. EVAL-048 is a depth sweep to pick k; the added rule is to ship the reranker only if a paired test beats noise and the extra latency is acceptable (EVAL-058).

Who owns it: Architects decide whether a reranker ships. Devs log added latency and keep first-stage order for decision-model rerankers. Product reviews the paired A/B test.

See also METH-213, METH-019 and METH-163.

Dec 13 update: the retrieval angle is a new row, PIPE-059 (give the reranker the whole goal: the original question plus the sub-query, and the agent's reasoning if you have it). The lookalike trap test is EVAL-068.

## Sources

- [PIPE-040: retrieval and reranking — wide hybrid pool, rerank against the original question, send only the top passages](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-040.md)
- [METH-292: Is your reranker actually earning its cost?](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-292.md)
- [EVAL-048: rerank depth sweep](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-048.md)
- [EVAL-058: paired A/B of the reranker, with a noise check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-058.md)
- [METH-163: Perplexity Decider v1.3 and Flash v1.3: a fourth decision-model vendor, with span extraction](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-163.md)
- [PIPE-059: retrieval & reranking — give the reranker the whole goal, not just the sub-query](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-059.md)
- [EVAL-068: lookalike trap test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-068.md)
