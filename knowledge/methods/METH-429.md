# METH-429: pdfctx: document search with no AI cost at indexing

## Summary

Problem: some document tools have a model read every page before you can search. Solution: pdfctx builds an index of sections and tables with no model calls, and cites the exact page. It works as a local MCP server and has a FastAPI REST interface. Numbers (the author's own test, 67 finance questions): it matched PageIndex at 97% under lenient grading, and both got 78% under strict grading. When searching all files at once, plain keyword search came close: 75% vs 79% strict. Caveat: the author says none of the accuracy gaps are statistically significant, except the savings on indexing cost, and 67 questions is a small set. License MIT, 1,065 stars, v0.4.1. Next: try it on 10 of your PDFs and compare it with plain keyword search. Who adopts: devs, architects.

## Details

Reported Dec 22 (stage: retrieval & reranking).

## Sources

- [pdfctx repo (MIT)](https://github.com/StanislavV01/pdfctx)
