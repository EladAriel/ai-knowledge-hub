# PIPE-055: Pipeline: parsing and chunking — keep the parsed source text and the character offsets

## Summary

The parsing-and-chunking angle (Dec 9): keep the parsed source text, and store the character offsets of every chunk and every extracted quote. Then you can always check whether a quote really appears in the source. Based on gTrex.

## Details

This differs from earlier parsing-and-chunking angles (PIPE-009, PIPE-018, PIPE-027, PIPE-036, PIPE-045, PIPE-046), which were about heading-aware chunks, layout, keeping tables whole, nearby passages, or page breaks. The added rule is provenance of the text itself: offsets into the parsed source, so a quote can be checked.

The quote check is EVAL-063.

## Sources

- [gTrex](https://arxiv.org/abs/2612.09958)
- [gtrex package on PyPI (MIT)](https://pypi.org/project/gtrex/)
