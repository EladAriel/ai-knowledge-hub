# METH-357: "Off-plan" block and proof links in the agent's final report

## Summary

The agent's own report is a thin, tidied-up story. As the real run drifts further from the plan, the report sounds more and more like the plan and less like what actually happened. Fix: add a short Off-plan block that lists each step that differed from the approved plan and why. Mark claims as action ("ran X", with a link to the tool output) or outcome ("bug fixed", which needs a test you can rerun). Why: across 5,851 real developer sessions (355,942 tool calls), a report mentioned about 1 action in 11, and a reader working from the report alone could rebuild only about a fifth of the log. This held whether or not the session later needed human fixes (large log study, preprint). Microsoft + GitHub: giving review agents the full raw run raised their bug recall only from 23.0% to 25.9%, and in only 4 of 6 setups. Short, condensed views of the run added 4.1–7.3 points over the diff alone. An "evidence-linked map" did best on average, and a simple "messages only" view came close (study, preprint; the reviewers were AI agents, not humans). Tomorrow: in the plan-approval prompt, add "In your final report, list every step that differed from this plan, and link each claim to its tool output or a test I can rerun." When Bugbot or a review subagent checks the PR, give it that short summary, not the raw log.

## Details

Reported Dec 12 (report formats). The same review's item 1 (goal tree) is merged into METH-295. Caveat: both formats come from agent-written text; treat the goal tree and the Off-plan block as claims to spot-check, not proof.

## Sources

- [arXiv 2609.12205](https://arxiv.org/abs/2609.12205)
- [Microsoft + GitHub review-agent study (arXiv 2611.31316)](https://arxiv.org/abs/2611.31316)
