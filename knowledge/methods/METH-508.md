# METH-508: Reason2Vec: better search without an LLM call per query

## Summary

Problem: a hard "why" or "how" question may not use the words in the document that answers it. Calling an LLM on every query to reason about the search is slow and costly. Solution: use that reasoning only during training. At search time, this 4B embedding model turns the original question into a vector, with no extra LLM call. Numbers: on BRIGHT, a benchmark of questions that need reasoning, it scores 44.5, which is 6.2 points above the best published model that also searches without an LLM. Limits: benchmark results only. The model card lists English only. Switching means rebuilding the document index. Next: compare it with your current search on 20 hard "why" and "how" questions.

## Details

From a Dec 31 review (devs, architects). Repo: DataScienceUIBK/Reason2Vec (MIT code, 1 star). 4B model: Apache-2.0.

## Source notes

### Problem and solution

- Audience: developers and architects.
- **Problem:** A difficult question asking "why" or "how" may use different wording from the document that contains its answer. Invoking an LLM for every query to reason about the search adds latency and cost.
- **Solution:** Restrict that reasoning to the training phase. When a search is performed, this 4B embedding model converts the original question directly into a vector, without an additional LLM call.
- The code is licensed under MIT and the repository has 1 star. The 4B model is licensed under Apache-2.0.

### Results and limitations

- On BRIGHT, a benchmark of questions requiring reasoning, the model scores 44.5. This is 6.2 points higher than the best previously published model that likewise performs searches without an LLM.
- Only benchmark results are available.
- The model card specifies support for English only.
- Adopting the model requires rebuilding the existing document index.

### Next step

- Compare Reason2Vec against your existing search using 20 difficult "why" and "how" questions.

## Sources

- [Reason2Vec paper (arXiv, Dec 29)](https://arxiv.org/abs/2612.47471)
- [Reason2Vec repo (MIT)](https://github.com/DataScienceUIBK/Reason2Vec)
- [Reason2Vec-4B model (Apache-2.0)](https://huggingface.co/DataScience-UIBK/Reason2Vec-4B)
