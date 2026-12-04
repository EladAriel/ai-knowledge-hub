# PIPE-036: Pipeline: parsing and chunking — chunk inside sections, keep tables whole

## Summary

Parsing and chunking angle (Nov 21): chunk inside sections, never across them. Store the full section path with each chunk, such as "Annual Report > Risk > FX", and put it in front of the text you embed. Keep tables whole as their own chunks.

## Details

This differs from earlier parsing and chunking angles (PIPE-009, PIPE-018, PIPE-027), which already talked about heading stacks and structure-aware packing. Today's practice is the hard rule: never cut across a section, put the section path in front of the embedded text, and keep each table as one chunk.

Who owns it: Architects define the section-path field and the rule that tables stay whole. Devs implement the chunker and the path prefix. Product reviews questions whose answers were split across chunks (see EVAL-016).

See also METH-190 (TETHER: use the table of contents as the heading source). Nov 27 update: ConTra (METH-224) is a cheaper trained-prefix alternative to prompting a big model for a context line on each chunk; the next step is to compare it with plain section-path prefixes. Nov 30 update: the parsing angle in PIPE-045 adds two practices on top of this rule: at answer time, pull nearby passages from the same section up to a token budget; on re-ingest, redo only sections whose content changed. The table-integrity test is EVAL-053. Dec 1 update: the parsing angle in PIPE-046 is about page breaks: join the whole document first, merge tables that continue on the next page (repeat the header on every piece), stitch cut paragraphs, and keep page numbers as citation metadata, not as split points. The split-table check is EVAL-054.

## Sources

- [TETHER: ToC-anchored parsing (METH-190)](https://arxiv.org/abs/2611.24960)
- [ConTra (see METH-224)](https://arxiv.org/abs/2611.34366)
- [Nearby same-section passages (see PIPE-045)](https://arxiv.org/abs/2611.29966)
- [Page breaks before chunking (see PIPE-046)](https://arxiv.org/abs/2611.34420)
