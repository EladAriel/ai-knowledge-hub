# METH-342: Databricks Instructed-Retriever-2: one small model for search

## Summary

Big general models are slow and costly at search. They often rank a "lookalike" first: a doc that shares the words but doesn't answer the question. Solution: one small model writes the search queries and reranks the results across tables, docs, Slack, Jira and Drive. The main agent calls it as a search tool and gets back only the top evidence, so its context stays clean. Databricks says up to 2x faster and up to 30x cheaper than frontier models. These are Databricks' own numbers. Limit: the model is closed and runs only inside Databricks Genie. Why it matters: it supports making search a separate sub-agent that returns a short list, not raw results. Next: read the "hard questions" section, which walks through real lookalike failures. Who adopts: architects.

## Details

Reported Dec 13 (retrieval & reranking), blog dated Dec 11. The lookalike trap test is EVAL-068.

## Sources

- [Databricks blog, Dec 11](https://www.databricks.com/blog/instructed-retriever-2-frontier-quality-search-across-enterprise-data)
