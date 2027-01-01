# METH-510: When a Second Look Helps Tool-Using Agents (Pilot)

## Summary

Problem: many agents check their action again before calling a tool, but it is unclear when this helps and what the check should show. Solution: show the agent in advance the error message the tool would return. Tested on 5 open models, a second check without extra information improved success by only 3 points. Replacing the action with the correct one improved it by 39 points. Why it matters: the check built on these findings raised Qwen3-8B from 18.1% to 39.3%. Tools should therefore explain why they reject an action and allow a dry run. Caveat: none of the practical checks tested reliably caught a wrong action that the tool executes without an error. Next: Pilot, low effort.

## Details

From a Dec 31 review. The review presents it as a follow-up to From Flags to Fixes from Dec 27 (METH-481). A related practice is to make blocking gates explain how to fix the problem.

## Source notes

### Problem and solution

- **Problem:** Many agents re-examine an action before invoking a tool, but it is not clear under what circumstances this is beneficial or what information the re-examination should provide.
- **Solution:** Show the agent beforehand the error message that the tool would produce.

### Findings

- In tests with 5 open models, checking again without providing any additional information increased success by just 3 points.
- Substituting the correct action increased success by 39 points.
- A checking method designed according to these findings improved Qwen3-8B from 18.1% to 39.3%.
- Consequently, tools should explain the reason for rejecting an action and should support trial runs.

### Caveats and next step

- None of the practical checking methods evaluated could reliably detect an incorrect action that the tool executes without reporting an error.
- This item continues the discussion of From Flags to Fixes from Dec 27.
- **Next step:** Pilot, low effort.

## Sources

- [When a Second Look Helps Tool-Using Agents (arXiv)](https://arxiv.org/abs/2612.48948)
