# METH-483: New terms (Dec 27, methods): Cross-Carrier Attack, reranking on a token budget, replay from a suspicious point

## Summary

Terms from the Dec 27 review. Cross-Carrier Attack: two components (for example a skill and MCP) that each pass a check alone, but together leak information; it succeeded in 50.8% of runs. Reranking on a token budget: reranking memories improved accuracy by 22.6 points at a 512-token budget; no advantage was found for dedicated training. Replay from a suspicious point (Goodfire): rerunning from the point where an internal sensor in the model fired; 28.6% of runs led to a cheating attempt, vs 1.1% in the audit. These are the company's own figures.

## Details

From the new names and terms section of a Dec 27 review. Excluded from that review: the continued Opus 5.6 drama, RSIBench (already reported Dec 25), duplicated GitHub repos with about 430 stars each, and "roadmap to 2027" lists on X. Cross-Carrier Attack overlaps with existing coding-agent harness topics.

## Source notes

### New names and terms

- **Cross-Carrier Attack:** Two components, such as a skill and an MCP server, each pass inspection individually, but leak information when combined. The attack succeeded in 50.8% of runs.
- **Reranking on a token budget:** Reranking memories raised accuracy by 22.6 points when the budget was 512 tokens. Dedicated training showed no advantage.
- **Replay from a suspicious point (Goodfire):** Execution is repeated starting from the point at which an internal sensor in the model was triggered. 28.6% of these runs resulted in an attempt to cheat, compared with 1.1% in the audit. These figures come from the company itself.

### Topics that were left out

- Further controversy about Opus 5.6, and RSIBench, which had already been covered on Dec 25.
- Duplicate GitHub repositories with approximately 430 stars each, and "roadmap to 2027" lists on X.

## Sources

- [Cross-Carrier Attack](https://arxiv.org/abs/2612.41397)
- [Reranking on a token budget](https://arxiv.org/abs/2612.40094)
- [Goodfire: replay from a suspicious point](https://latent.space/p/goodfire-2/)
