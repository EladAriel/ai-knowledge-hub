# EVAL-082: TwinEnv-Bench: works in the test, fails in another environment (Adopt as a check)

## Summary

Problem: agents are tested in a comfortable, uniform environment, but run at customers in other environments. Solution: run each task twice, and on the second run change one setting in the environment. Why it matters: the average success of 9 models fell from 99% to 48.3%. The instruction "check the environment before you start" raised results by up to about 29 points on the hidden faults, but added 62%-149% tokens. Caveat: published Dec 17 and resurfaced yesterday. Next: Adopt as a check, low effort: add a few "different environment" variants to your evals.

## Details

From a Dec 25 review (code). The review notes that eval reliability came up almost every day that week.

## Source notes

### Problem and solution

- **Problem:** Agents are evaluated in a convenient, uniform environment, yet at customer sites they run in different environments.
- **Solution:** Run every task twice. On the second run, change one environment setting.

### Findings

- Average success across 9 models dropped from 99% to 48.3%.
- The instruction "check the environment before you start" improved results by up to about 29 points on the hidden faults, but increased token usage by 62%–149%.

### Caveat and recommendation

- The work was published on Dec 17 and resurfaced the day before this review.
- **Next step:** Adopt as a check, low effort. Add a few "different environment" variants to your evals.

## Sources

- [TwinEnv-Bench (arXiv)](https://arxiv.org/abs/2612.28863)
