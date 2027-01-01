# METH-486: Surge: Amazon's Ergo beat Opus on DeepSWE, and finished 26 of 27 on their own benchmark (Adopt)

## Summary

Problem: models are chosen by a public benchmark. Finding: on DeepSWE, Ergo scored 74.2 vs 71.3 for Opus 5.5. On the behavioral benchmark sudo L7 it finished 26 of 27. Opus won on all 13 of Surge's benchmarks. Why it matters: before switching models, test the model on your own tasks. Caveat: Surge sells testing, and its benchmarks are private. Next: Adopt, low effort: keep a small internal test set before every model switch (3/5, hype 2/5).

## Details

From a Dec 28 review. Related: METH-268 (Amazon Ergo: an open-weights model for agents and code).

## Source notes

### Problem and findings

- **Problem:** Models are selected on the basis of a public benchmark.
- On DeepSWE, Amazon's Ergo scored 74.2, compared with 71.3 for Opus 5.5.
- On the behavioral benchmark sudo L7, Ergo completed 26 out of 27 tasks.
- Opus won on every one of Surge's 13 benchmarks.

### Relevance and next step

- A model should be tested on your own tasks before switching to it.
- Caveat: Surge is a company that sells testing services, and its benchmarks are private.
- **Next step:** Adopt, low effort. Maintain a small internal test set to use before each model switch. Ratings: 3/5; hype 2/5.

## Sources

- [Surge: Amazon Ergo coding benchmarks](https://surgehq.ai/blog/amazon-ergo-coding-benchmarks)
