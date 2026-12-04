# METH-273: NVIDIA Nemotron 3.5 Embed and Rerank: upgrade the embedding model without re-indexing everything

## Summary

A new embedding model usually means re-embedding the whole corpus. NVIDIA's Nemotron 3.5 Embed report (arXiv 2612.02850) keeps the text part frozen while adding image support, so text vectors from the same-size Nemotron 3 Embed model stay valid in the index. INT8 vectors use 4× less storage and lose under 0.02 points. Binary vectors use 32× less, and a reranker shrinks the 8B model's gap from 1.86 to 0.12 points. This is NVIDIA's report on its own models, and the models appear to date to October; only the report is new.

## Details

Reported Dec 3. The Dec 3 methods digest also listed this family as a term. Next step: when picking an embedding model, ask whether upgrades keep old vectors usable. For: architects. This is not the same as Nemotron 3.5 Parse, already on TOOL-015.

## Sources

- [Nemotron 3.5 Embed and Rerank](https://arxiv.org/abs/2612.02850)
