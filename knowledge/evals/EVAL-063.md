# EVAL-063: Eval: quote check

## Summary

Under a day (Dec 9). Take 30 quotes that your extractor gave as evidence, and check each one against the parsed source text with gtrex. Count how many match, how many match only after cleanup like case or spacing, and how many aren't there at all. In the paper, only 37% to 81% of one pipeline's quotes matched, depending on the matching rules.

## Details

This is the eval to try from the Dec 9 parsing-and-chunking notes. The matching pipeline practice is PIPE-055. The source note says gTrex's GitHub link returns a 404; the PyPI package is MIT licensed.

## Sources

- [gTrex quote check](https://arxiv.org/abs/2612.09958)
- [gtrex on PyPI](https://pypi.org/project/gtrex/)
