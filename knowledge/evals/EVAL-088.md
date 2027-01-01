# EVAL-088: Eval: did search find it, or did the agent already know?

## Summary

From the Dec 29 review. Run 20 numeric questions. Log every query before the first results arrive, and ignore numbers the user gave you. Split the questions into two groups: the agent already wrote the expected number, or it didn't. Compare how often your search brings back that number in each group.

## Details

From a Dec 29 review (devs, product). In 1,499 web-search sessions, the agent's initial queries already contained a number from the expected answer 34–61% of the time, before it saw any results. Search returned 92% of the guessed numbers that weren't in the expected answer, too. Only numbers in everyday questions were tested. This is a concrete test procedure based on A Good Hunch, which is recorded in METH-485 from a Dec 28 review.

## Source notes

### Background

- Audience: developers and product teams.
- In 1,499 web-search sessions, 34–61% of the agents' first queries already included a number from the expected answer, before the agent had seen any search results.
- Search also returned 92% of the guessed numbers that were not part of the expected answer.
- The study tested only numbers appearing in everyday questions.
- The accompanying code is available under the MIT license.

### Procedure

1. Run 20 questions that have numeric answers.
2. Record every query before the first results return, disregarding numbers supplied by the user.
3. Divide the questions into two groups: those where the agent had already written the expected number, and those where it had not.
4. Compare, between the two groups, how frequently your search retrieves that number.

## Sources

- [A Good Hunch paper (arXiv, Dec 23)](https://arxiv.org/abs/2612.40000)
- [A Good Hunch code (MIT)](https://github.com/selvamsriram/a-good-hunch)
