# EVAL-086: ProgramBench Pro: "all tests passed" doesn't mean it works (Adopt)

## Summary

Problem: an agent that writes its own tests reports success too early. In 60 runs, 97.2% of its own tests passed, but the real score was 46 out of 100. Solution: measure against full usage scenarios the agent doesn't see. In 76.6% of the sampled failures, the agent never checked the behavior that failed. Why it matters: the agent's report is not a quality measure. The principle is known, the numbers are new. The score is stricter, because one mistake fails a whole scenario. Test reliability has been a recurring topic almost daily since Dec 17. Next: Adopt: add a few hidden scenarios to each task; low-medium effort (4/5, 3/5).

## Details

From a Dec 27 review. Hidden scenarios from ProgramBench Pro overlap with existing coding-agent harness practices. Related: METH-442 (when an agent-written test fails, check the test before the code).

## Source notes

### Problem

- An agent that writes its own tests can report success too early.
- In 60 runs, 97.2% of the agent's own tests passed, while its actual score was 46 out of 100.

### Solution

- Evaluate the agent against complete usage scenarios that it cannot see.
- In 76.6% of the sampled failures, the agent had never checked the behavior that failed.

### Why it matters

- The agent's own report is not a measure of quality.
- The underlying principle is well known, but these figures are new.
- The scoring is strict: a single mistake causes an entire scenario to fail.
- Test reliability has come up almost daily since Dec 17.

### Recommendation

- **Next step:** Adopt. Add a few hidden scenarios to each task.
- **Effort:** low to medium. Ratings: 4/5, 3/5.

## Sources

- [ProgramBench Pro (arXiv)](https://arxiv.org/abs/2612.33947)
- [ProgramBench Pro code](https://github.com/Einsia/ProgramBench-Pro)
