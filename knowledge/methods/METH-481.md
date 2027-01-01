# METH-481: From Flags to Fixes (AWS): give the agent the correct number, not just a remark (Adopt)

## Summary

Problem: an automatic checker flags a wrong number in a report, and the agent repeats the mistake. Solution: the checker computes the value from the source and passes it to the agent. Explanation only: 0 of 35 errors fixed. Computed value: 33 of 35. Both together: 35 of 35. Why it matters: a simple improvement for any product that produces reports. Caveats: a small experiment (12 reports) with Qwen. In the pilot, Sonnet fixed everything even without the value, so the gain is expected mainly with weaker models. Next: Adopt, low effort (3/5, 1/5).

## Details

From a Dec 27 review. This supports the coding-agent harness practice of having gates that block an action also explain how to fix the problem. Related: METH-451 (SteerGen).

## Source notes

### Problem and solution

- **Problem:** An automated checker identifies an incorrect number in a report, but the agent makes the same error again.
- **Solution:** The checker calculates the correct value from the source data and supplies that value to the agent.

### Results

| Feedback given to the agent | Errors corrected |
|---|---|
| Explanation only | 0 of 35 |
| Calculated value | 33 of 35 |
| Explanation and calculated value | 35 of 35 |

### Relevance and caveats

- This is a straightforward improvement for any product that generates reports.
- The experiment was small: 12 reports, using Qwen.
- In the pilot, Sonnet corrected all errors even without receiving the value. The benefit is therefore expected primarily for weaker models.
- **Next step:** Adopt, low effort. Ratings: 3/5, 1/5.

## Sources

- [From Flags to Fixes (AWS, arXiv)](https://arxiv.org/abs/2612.40515)
