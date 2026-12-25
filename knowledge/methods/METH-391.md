# METH-391: Already Compressed: smaller visual PDF indexes

## Summary

Problem: indexing PDFs as page images skips fragile OCR and table parsing, but the vector indexes are huge, and compressing them to 1 bit hurts some models. Solution: check whether the model has a projection head, a final layer that already shortens each stored vector. Models with one are "already compressed", so 1-bit storage loses 0.007–0.048 nDCG@10. Models without one lose at most 0.0043. Numbers: on ViDoRe, an 8x smaller index is certified for every model without a head. Models with a head are certified only up to 2.7–6.3x. On head-less ColEmbed, PCA plus 1-bit gives 32x at unchanged nDCG@10. Why it matters: you can skip fragile PDF parsers on decks and reports without paying 8–32x in vector storage. Next: check whether your visual retriever has a projection head before compressing, then measure the loss on your own docs. Who adopts: architects, devs.

## Details

Reported Dec 18 (stage: parsing/chunking). Code: michalprusek/Compression (no license file, 1 star). Related: METH-100 (PULSAR: page images instead of OCR) and PIPE-064.

## Sources

- [Already Compressed paper (arXiv)](https://arxiv.org/abs/2612.28349)
- [Code (no license file)](https://github.com/michalprusek/Compression)
