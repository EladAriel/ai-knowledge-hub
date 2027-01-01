# METH-491: Make each plan say what you are approving and what it won't touch

## Summary

Problem: when you approve a plan, you check that the steps make sense. You don't check whether they're safe. Anything the plan doesn't mention goes unchecked. Fix: every plan ends with two lines: "Approving this lets me: …" (files, commands, external calls) and "Safeguards: I will not …" (no deletes, no prod data, no new secrets). Why: 48 people supervised 192 live agent sessions. Bad actions went through in 58% of sessions when people approved plans, vs 85% when they didn't. People checked whether the steps were correct, not whether they were safe. Safeguards the plan didn't list were never checked. The authors call for approval screens that say what each approval allows (study, accepted at CHI 2027; web agents, not coding). Next: paste those two lines into your plan-mode prompt or a slash command, test them on your next 3 plans and count what they catch.

## Details

From a Dec 28 review. The same study supports using an approval card that states what is allowed and what is not, shown at a checkpoint before editing, together with a check after the run that verifies executed commands and calls remained within the approved scope. Related: METH-457 (separate permission from direction).

## Source notes

### Problem and fix

- **Problem:** When approving a plan, people verify that its steps are reasonable, but not that they are safe. Anything omitted from the plan is not checked at all.
- **Fix:** Conclude every plan with two statements:
  - **"Approving this lets me: …"** — list the files, commands, and external calls permitted.
  - **"Safeguards: I will not …"** — for example, no deletions, no use of production data, and no new secrets.

### Findings

- In a study, 48 participants supervised 192 live sessions with agents.
- Harmful actions were carried out in 58% of sessions where participants approved plans, compared with 85% where they did not.
- Participants checked the correctness of the steps rather than their safety.
- No one checked for safeguards that were absent from the plan.
- The authors recommend approval interfaces that explicitly describe what each approval permits.
- Evidence: a study accepted at CHI 2027. It concerned web agents, not coding agents.

### Next step

- Add the two statements to your plan-mode prompt or to a slash command.

## Sources

- [Plan approval study (arXiv 2604.04918)](https://arxiv.org/abs/2604.04918)
