# METH-274: Compiled wiki vs. chunk index, on a classroom QA test

## Summary

Chunk search often misses one of the sources a cross-topic question needs. In this study (arXiv 2612.02851), when docs come in, an LLM writes linked concept pages with citations. The agent reads an index page plus 2–3 concept pages. With the same token budget, cross-topic questions scored 9.96 vs 9.49 out of 10. Single-topic questions did a bit worse (9.73 vs 9.93) because summaries drop details. Limits: one course (81 docs), an LLM judge, one run per question, update cost not measured, no code.

## Details

Reported Dec 3. Next step: try a wiki layer only for your top cross-team topics, linked back to the raw docs. For: product, architects. Earlier compiled-wiki rows (METH-064, PIPE-026) used different numbers and sources; this is a new classroom study, not a merge of those results.

## Sources

- [LLM-Compiled Wiki versus RAG for Classroom QA](https://arxiv.org/abs/2612.02851)
