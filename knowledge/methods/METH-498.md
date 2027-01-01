# METH-498: Spend your answers on design and diagnosis, not style

## Summary

Problem: a short request leaves the agent guessing how to shape a feature or where a bug lives. Fix: the grilling asks about only two things: the design direction for features, and where to look first for bugs. No style questions. The agent follows the repo's conventions. Why: Senior SWE-bench has 100 real senior-level tasks with short requests and tested 46 agent setups. Adding design or diagnosis hints (hints, not solutions) raised working solutions by 24.6 points on average (30 tasks, 5 models). Code quality rose only 2.3 points, so quality depends mostly on the model. Maximum reasoning effort added 11.6 points of correctness and left quality flat (peer-reviewed benchmark, ICLR 2027; AI models scored the code quality). Next: add this grill rule: "Ask only about the design choice or where to look for the bug. Never ask about style."

## Details

From a Dec 29 review on faster plan-mode Q&A. Senior SWE-bench first appeared as a new term in METH-436. Related: METH-263 (ask only at real forks). These planning-question rules are changes to a skill.

## Source notes

### Problem and fix

- **Problem:** A brief request forces the agent to guess either how a feature should be designed or where a bug is located.
- **Fix:** Limit the questioning phase to two subjects: the design direction for new features, and the first place to investigate for bugs.
- Do not ask about style. The agent should adhere to the conventions already used in the repository.

### Findings

- Senior SWE-bench consists of 100 real tasks at a senior level, described by short requests, and evaluated 46 agent configurations.
- Providing hints about design or diagnosis, as opposed to giving solutions, increased the rate of working solutions by an average of 24.6 points (30 tasks, 5 models).
- Code quality improved by only 2.3 points, suggesting that quality is determined mainly by the model.
- Using the maximum reasoning effort improved correctness by 11.6 points, with no change in code quality.
- Evidence: a peer-reviewed benchmark at ICLR 2027. Code quality was scored by AI models.

### Next step

- Add this rule to the questioning instructions: "Ask only about the design choice or where to look for the bug. Never ask about style."

## Sources

- [Senior SWE-bench (arXiv, ICLR 2027)](https://arxiv.org/abs/2612.35119)
