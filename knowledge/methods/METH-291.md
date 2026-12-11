# METH-291: Harvey: fine-tune both the search model and the reranker on your own domain

## Summary

General-purpose embedding models miss the right legal cases, so the agent reads more junk and cites less. Harvey used NVIDIA's open recipe to generate 1,000 checked synthetic questions (starting from just 10 seed examples), then fine-tuned Nemotron 3.5 Embed 8B (LoRA) and Rerank 8B (training it on looks-right-but-isn't negatives). Recall +12.7% and NDCG +13.6% on Delaware case law. The agent cited 30%+ more of the relevant cases at every token budget. The embedder drove most of the recall gain and the reranker most of the ranking gain. This is a vendor blog, it is legal-only, and the fine-tuned weights are not released. Same idea as Dell (Nov 28, METH-227), but this time the gain is shown in the agent's answers.

## Details

Reported Dec 5. Next step: if your failures cluster around internal terms, try the recipe on 10 seed questions before buying a bigger model. For: devs. See also METH-273 (Nemotron 3.5 Embed and Rerank).

## Sources

- [Harvey: fine-tuning retrieval models for legal research](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research)
