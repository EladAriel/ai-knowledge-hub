# EVAL-053: Eval: table integrity test

## Summary

Reported Nov 30. Twenty questions whose answer is one table cell. Check whether the top 5 chunks include that cell and its column headers. The score is the share that have both. If the score is low, keep tables whole or repeat the header row in every table chunk.

## Details

What it catches: a chunker that splits a table so the cell is retrieved without its headers, or headers without the cell.

Complements the parsing practice in PIPE-045, and the earlier keep-tables-whole rule in PIPE-036. Related: EVAL-016 checks whether a gold answer span sits whole inside one chunk; this eval is specifically about table cells and their column headers.

## Sources

- [PIPE-045: parsing and chunking — expand with nearby same-section passages; redo only changed sections](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-045.md)
- [PIPE-036: parsing and chunking — chunk inside sections, keep tables whole](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-036.md)
- [EVAL-016: answer-span containment and chunk integrity](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-016.md)
