# METH-485: A Good Hunch: search agents "know" part of the answer before they searched (Adopt)

## Summary

Problem: search agents are evaluated as if the answer came from the search. Finding: in 1,499 sessions of 4 models, the first query, before any result, already contained a number from the correct answer in 34%–61% of cases. By chance, one would expect 5%–10%. The search "returns" the number even when it is wrong: 99% vs 92%. A better signal is how many pages contain it: more than half the pages, and it is correct 88% of the time; a quarter or fewer, and it is correct 51%. Why it matters: metrics that check whether the answer relies on the sources may inflate scores. Test reliability is a recurring topic (Dec 17, 20, 23, 24, 25 and 27). Next: Adopt, low effort: check whether the answer already appeared in the query, and measure in how many sources it appears.

## Details

From a Dec 28 review.

## Source notes

### Problem and findings

- **Problem:** Search agents are evaluated under the assumption that their answers originated from the search.
- Across 1,499 sessions involving 4 models, the very first query, issued before any result was received, already included a number from the correct answer in 34%–61% of cases. Chance alone would produce this in 5%–10% of cases.
- Search "returns" the number even when the number is incorrect: the rates were 99% versus 92%.
- A more useful indicator is the proportion of pages containing the number. If more than half of the pages contain it, it is correct 88% of the time. If a quarter or fewer contain it, it is correct 51% of the time.

### Relevance and next step

- Metrics that determine whether an answer is grounded in the sources may therefore overstate performance.
- Test reliability has been discussed repeatedly over many days (Dec 17, 20, 23, 24, 25, and 27).
- **Next step:** Adopt, low effort. Check whether the answer was already present in the query, and measure how many of the sources contain it.

## Sources

- [A Good Hunch (arXiv)](https://arxiv.org/abs/2612.40000)
- [A Good Hunch code](https://github.com/selvamsriram/a-good-hunch)
