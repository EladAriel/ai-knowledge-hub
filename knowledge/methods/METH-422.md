# METH-422: Racine: small retrieval models that read text the way BM25 does

## Summary

Problem: neural search models start from general-purpose language models, so they spend capacity on capitals, punctuation and stopwords, which search doesn't need. Solution: Linkup cleans the text the way BM25 does (lowercase, word stems, no stopwords or punctuation) before the model sees it. It released Racine-xs (17M parameters) and Racine (150M) for dense, sparse and late-interaction search. Numbers: the Racine late-interaction model scores 58.7 nDCG@10 on BEIR-15, 1.5 points above the similar ModernBERT-based LateOn model. The cleaned text is also shorter, so it's faster to process. Caveat: the paper links the models on Hugging Face, but those pages returned 401 when checked, so it couldn't be confirmed that they can be downloaded or what their license is. Next: once the models are public, compare Racine-xs with your current embedding model on your own docs. Who adopts: devs.

## Details

Reported Dec 21 (stage: permissions/ACL). Recommendation: Watch / Pilot for RAG and search systems, low effort. The BM25 normalization runs through the whole pipeline, from the tokenizer to pretraining and fine-tuning. The results are the authors' only and not independently reproduced.

## Sources

- [Racine paper (arXiv, Dec 18)](https://arxiv.org/abs/2612.31336)
