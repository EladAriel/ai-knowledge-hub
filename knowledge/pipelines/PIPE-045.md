# PIPE-045: Pipeline: parsing and chunking — expand with nearby same-section passages; redo only changed sections

## Summary

The parsing and chunking angle (Nov 30): use the document's own structure. Chunk inside sections and store the section ID with each chunk. At answer time, add nearby passages from the same section, up to a token budget. On re-ingest, redo only sections whose content changed. A small study (arXiv 2611.29966) reports a 3.3-point gain in finding the right chapter, on 113 queries.

## Details

This differs from earlier parsing and chunking angles (PIPE-009, PIPE-018, PIPE-027, PIPE-036). PIPE-036 already set the hard rule: never cut across a section, put the section path in front of the embedded text, and keep each table as one chunk. The practice adds retrieval-time expansion from the same section, and incremental re-ingest at section granularity.

Who owns it: Architects define the section ID field and the token budget for nearby passages. Devs implement the expander and the section-level re-ingest. Product reviews the table-integrity test (EVAL-053).

See also PIPE-036 and EVAL-053.

## Sources

- [Nearby same-section passages and parsing (Nov 30)](https://arxiv.org/abs/2611.29966)
