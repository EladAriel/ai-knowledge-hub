# PIPE-059: Pipeline: retrieval & reranking — give the reranker the whole goal, not just the sub-query

## Summary

The retrieval angle (Dec 13): give the reranker the whole goal, not just the sub-query. Agents break a question into small searches. If the reranker only sees "rollout plan," it can't tell which rollout you mean. Send it the original question plus the sub-query, and the agent's reasoning if you have it.

## Details

NVIDIA's context-aware reranker does this. With the Nemotron 3 Ultra agent, nDCG@10 went from 48.2 with no reranker, to 49.3 with a plain reranker, to 51.2 with the full context. The model is licensed CC BY-NC 4.0, so it's non-commercial. Use the idea, not the model, at work.

Close to PIPE-040 and METH-213 (rerank against the original question, or against both the original question and the sub-question). This angle adds the agent's reasoning as reranker input and measures lookalike docs. Earlier retrieval rows: PIPE-004, PIPE-013, PIPE-022, PIPE-031, PIPE-040, PIPE-050. The lookalike trap test is EVAL-068.

## Sources

- [NVIDIA context-aware reranker](https://huggingface.co/nvidia/Nemotron-Labs-Agent-Context-Aware-Rerank-4B)
