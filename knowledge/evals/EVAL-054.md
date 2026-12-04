# EVAL-054: Eval: split-table check

## Summary

About 2 hours (Dec 1). Pick 15 tables in your PDFs that cross a page break. After parsing, count: the share of tables that are fully intact, and the share of rows that still have their column header. Run it on your current parser and one other (for example Docling). The lower score shows where you lose data.

## Details

What it catches: a parser that splits a table at a page break and drops the header from the continuation rows, or drops the continued rows altogether.

Complements the parsing practice in PIPE-046. Related: EVAL-053 checks whether a table cell and its column headers sit in the top 5 retrieved chunks; this eval is about cross-page tables after parsing, before retrieval.

## Sources

- [PIPE-046: parsing and chunking — fix page breaks before you chunk](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-046.md)
- [EVAL-053: table integrity test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-053.md)
