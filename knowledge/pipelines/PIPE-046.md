# PIPE-046: Pipeline: parsing and chunking — fix page breaks before you chunk

## Summary

The parsing and chunking angle (Dec 1): join the whole document first, then chunk. Merge tables that continue on the next page (repeat the header on every piece), stitch paragraphs cut at the page end, and keep page numbers as metadata for citations, not as split points.

## Details

This differs from earlier parsing and chunking angles (PIPE-009, PIPE-018, PIPE-027, PIPE-036, PIPE-045). PIPE-036 already said to keep tables whole as their own chunks, and never cut across a section. The practice is about the page break itself: fix cross-page tables and cut paragraphs before any chunker runs.

Who owns it: Architects define the join-and-merge rule and how page numbers are stored. Devs implement the stitcher. Product reviews the split-table check (EVAL-054).

See also PIPE-036, EVAL-053 (table cells and headers in the top 5 chunks) and EVAL-054 (cross-page tables after parsing). DocSEAM (METH-258) is a research module that lets each page see its neighbors; the source note says to use the idea, not the code.

Dec 9 update: the parsing-and-chunking angle is a new item, PIPE-055 (keep the parsed source text and the character offsets of every chunk and extracted quote). The quote check is EVAL-063.

## Sources

- [Page breaks before chunking (Dec 1; see METH-258)](https://arxiv.org/abs/2611.34420)
- [Parsing angle: offsets for quotes (PIPE-055)](https://arxiv.org/abs/2612.09958)
