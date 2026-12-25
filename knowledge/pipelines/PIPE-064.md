# PIPE-064: Pipeline: parsing and chunking — never merge text from different sources or access scopes into one chunk

## Summary

The parsing/chunking angle (Dec 18): never merge text from different sources or access scopes into one chunk or summary. Keep one source per chunk, so revocation and replacement don't take other facts with them. For PDFs with heavy layouts, consider indexing page images with a model that has no projection head.

## Details

The one-source-per-chunk rule comes from two Dec 18 findings: METH-392 (Losing Track of Sources: revocation bugs in Graphiti, Mem0 and Cognee) and METH-393 (the Monotonic Retrieval Paradox). The page-image tip comes from METH-391 (Already Compressed). This differs from earlier parsing/chunking angles (PIPE-009, PIPE-018, PIPE-027, PIPE-036, PIPE-045, PIPE-046, PIPE-055), which were about layout and structure, heading-aware chunks, chunking inside sections, page breaks, nearby passages, and keeping offsets. The reading order check eval is EVAL-073.

## Sources

- [Revocation paper (arXiv)](https://arxiv.org/abs/2612.28144)
- [Already Compressed paper (arXiv)](https://arxiv.org/abs/2612.28349)
