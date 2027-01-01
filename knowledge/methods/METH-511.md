# METH-511: EviMap: did the harness change really fix the agent? (Pilot)

## Summary

Problem: after a harness change the agent succeeds, but it may have succeeded without it. When 63 "fixes" were retested, even in cases where all previous attempts had failed, the original harness succeeded in 31.9% of the new runs. Solution: a shared memory of previous experiments guides changes to prompts, tools and logic, and measures the overall improvement separately from each individual fix. Why it matters: an improvement of 6.3 points on OfficeQA and 8.6 on BrowseComp-Plus compared with Meta-Harness. On AppWorld the results were similar. Practical lesson: run several times before adopting a change. Next: Pilot, medium effort.

## Details

From a Dec 31 review. Repo: EviMap/EviMap. The review notes that test reliability comes up almost daily, and that a self-improving harness appeared in RSIBench on Dec 25 (METH-464). Related: EVAL-024 (pass^k).

## Source notes

### Problem and solution

- **Problem:** If an agent succeeds after its harness has been changed, it is possible that the agent would also have succeeded without that change.
- When 63 supposed "fixes" were tested again, the original harness succeeded in 31.9% of the new runs, including cases in which every earlier attempt had failed.
- **Solution:** EviMap maintains a shared memory of earlier experiments. This memory guides modifications to prompts, tools, and logic, and the overall improvement is measured separately from each specific fix.

### Results and lesson

- Compared with Meta-Harness, EviMap improved results by 6.3 points on OfficeQA and by 8.6 points on BrowseComp-Plus.
- On AppWorld, the two achieved similar results.
- **Practical lesson:** Perform multiple runs before adopting a change.

### Context and next step

- Test reliability is discussed almost every day. A harness that improves itself was covered under RSIBench on Dec 25.
- **Next step:** Pilot, medium effort.

## Sources

- [EviMap paper (arXiv)](https://arxiv.org/abs/2612.48915)
- [EviMap code](https://github.com/EviMap/EviMap)
