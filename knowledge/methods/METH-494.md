# METH-494: Separate actions that must be fixed from decisions left to the model (Pilot)

## Summary

Problem: in banks and regulated organizations, the agent itself performs actions that must be identical on every run. Solution: the model only proposes a plan from a list of approved tools, and code checks the plan and runs the tools. A model output does not enter regulatory calculations until a code check approves it. Why it matters: forbidden changes happened in 12 of 32 runs without control, in 5 of 32 with instructions only, and in 0 of 64 with code enforcement. The cost: 17/20 correct answers vs 20/20. Caveats: code enforcement is a known idea; the novelty is the orderly separation between types of actions. Single author, synthetic scenarios. Control of agents is a recurring topic (Dec 23, 24 and 26). Next: Pilot, medium effort (4/5, hype 2/5).

## Details

From a Dec 29 review. Separating model decisions from enforcement in code is consistent with existing coding-agent harness gates.

## Source notes

### Problem and solution

- **Problem:** In banks and other regulated organizations, the agent directly carries out actions that are required to be identical every time it runs.
- **Solution:** The model is limited to proposing a plan that uses tools from an approved list. Code verifies the plan and executes the tools.
- Output produced by the model is excluded from regulatory calculations until a check implemented in code has approved it.

### Results

| Control condition | Runs with forbidden changes |
|---|---|
| No control | 12 of 32 |
| Instructions only | 5 of 32 |
| Enforcement in code | 0 of 64 |

- The trade-off was accuracy: 17 out of 20 correct answers with enforcement, compared with 20 out of 20.

### Caveats and next step

- Enforcing rules in code is a familiar concept; the contribution is the systematic distinction between different categories of actions.
- The work has a single author and uses synthetic scenarios.
- Controlling agents is a recurring topic (Dec 23, 24, and 26).
- **Next step:** Pilot, medium effort. Ratings: 4/5; hype 2/5.

## Sources

- [Separating fixed actions from model decisions (arXiv)](https://arxiv.org/abs/2612.45209)
