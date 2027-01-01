# METH-476: TurnCost: the number of turns predicts cost, not the output size

## Summary

What it is: a cost analysis of 600 coding-agent runs, including cache price. Why it saves: the number of turns explains 84% of the cost variance (on a log scale), and the size of tool output only 4%. Moving a turn to a cheap model with the whole history pays off only if its regular input price is lower than the strong model's cache-read price, or if enough turns remain to recover the difference. Caveat: this is a correlation, not proof that cutting turns keeps quality. The models are open, and the cache is simulated. Strength: paper. For a coding-agent harness: don't switch models mid-conversation. Switch at a stage boundary, with a short handoff instead of the whole history. That is a conclusion drawn from the data in the review. Next step there: add turns next to cost for every stage and every merged PR, and check first the 10% of runs with the most turns.

## Details

From a Dec 27 review on token efficiency. Switching models mid-conversation can also lose the benefit of the cache.

## Source notes

### Overview

- TurnCost is an analysis of the cost of 600 coding-agent runs, taking cache pricing into account.

### Findings

- The number of turns accounts for 84% of the variance in cost (on a logarithmic scale), while the size of tool output accounts for only 4%.
- Switching a turn to a cheaper model while carrying over the entire history is worthwhile only in two cases: the cheaper model's regular input price is below the stronger model's cache-read price, or enough turns remain to offset the difference.

### Caveats and evidence

- This is a correlation. It does not prove that reducing the number of turns preserves quality.
- The models are open models, and the cache was simulated.
- Evidence: a paper.

### Application to a coding-agent harness

- Avoid changing models in the middle of a conversation.
- Change models at the boundary between stages, using a short handoff rather than transferring the whole history.
- This recommendation is an interpretation of the data.

### Next steps

1. Test caching for each provider: send two consecutive requests sharing the same long prefix. On the second request, cache reads should be greater than 0, and the count recorded by the harness should match the raw usage.
2. Record the number of turns alongside cost for every stage and every merged PR. Begin by examining the 10% of runs that have the most turns.

## Sources

- [TurnCost: Turns, Not Observations](https://arxiv.org/abs/2610.15093)
