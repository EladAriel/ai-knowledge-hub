# EVAL-068: Eval: lookalike trap test

## Summary

Under a day (Dec 13). Pick 20 real questions. For each one, add 1 fake doc that shares the keywords but gives the wrong answer. Count how often the fake doc ranks #1. Then add the original question to the reranker input and count again. Goal: fewer traps at #1. That tells you whether your reranker really understands the question.

## Details

Goes with PIPE-059 and METH-342 (Databricks Instructed-Retriever-2, which describes lookalike failures).

## Sources

- [PIPE-059: retrieval & reranking — give the reranker the whole goal, not just the sub-query](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-059.md)
- [METH-342: Databricks Instructed-Retriever-2](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-342.md)
