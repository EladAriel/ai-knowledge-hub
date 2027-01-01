# METH-466: Bash as the only file tool (Pilot)

## Summary

Problem: every extra tool adds tokens at every step. Solution: remove read, write and edit, and leave only bash for working with files. Why it matters: all 240 runs passed, with and without those tools. Without them, 20%-38% of input tokens were saved. Caveats: these are 10 small tasks, tested by the product's builder. The idea is not new (FreeHand, Dec 5). Bash-only also makes fine-grained permissions harder, so combine it with the DiffScope check (EVAL-083). Next: Pilot, low effort: A/B on your own tasks.

## Details

From a Dec 26 review. Related: METH-293 (Freehand: a minimal harness beats the official ones).

## Source notes

### Problem and solution

- **Problem:** Every additional tool adds tokens at every step.
- **Solution:** Remove the read, write, and edit tools, leaving only bash for file operations.

### Findings

- All 240 runs passed, both with and without the removed tools.
- Without those tools, 20%–38% of input tokens were saved.

### Caveats and next step

- The test consisted of 10 small tasks and was conducted by the person who built the product.
- The idea is not new (FreeHand, Dec 5).
- Using only bash may also make fine-grained permissions more difficult, so it is advisable to combine this approach with the DiffScope check (EVAL-083).
- **Next step:** Pilot, low effort. Run an A/B test on your own tasks.

## Sources

- [Bash as the only file tool](https://ytimesy.com/blog/bash-only)
