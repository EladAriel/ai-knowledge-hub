# METH-277: Invest in team structure and verification, not in polishing the handoff format (Adopt-check)

## Summary

Multi-agent systems are often built by trial and error. Two new results point in different directions. Northeastern and Stanford's Agent Management Science: with the same model, only a change in team structure lifted GPT-6.1 Sol from 35% to 78% on hard ArXivMath problems, through exploration of alternative paths, a team that verifies every answer, and fitting the team structure to the task. A pre-registered counter-study (arXiv 2612.04274), with more than 8,000 workflows and 9 models, found that no change in handoff format held across all task sets — what a subagent sees, a summary vs a structured record, or re-reading the request at merge. The gaps stayed within ±10 points. The investment should go to structure and verification, not to polishing the handoff format. Orchestration has come up before (13 and 15 November). Recommendation: Adopt-check. Effort: low. Next: add an independent verification step, and try team structure on your own tasks.

## Details

Reported Dec 3. See also METH-221.

## Sources

- [Agent Management Science](https://agent-sciences.org/blog/ams/)
- [Handoff-format study (8,000+ workflows, 9 models)](https://arxiv.org/abs/2612.04274)
