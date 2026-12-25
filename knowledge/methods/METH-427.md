# METH-427: On drift, edit the plan and reset, don't steer via chat

## Summary

Problem: when new constraints appear mid-build, chat corrections pile contradictions on the plan and drain attention. Fix: revert drifted code, update the plan file, and re-run clean. Before planning tricky code, spend one turn stating how you think it works and ask the agent to correct you against the repo. Why: Cursor's team reports reverting, editing .cursor/plans/, and re-running beats mid-run chat steering (company report). Stated-understanding checks catch wrong assumptions in one sentence, when verifiable in code and asked before the agent picks an approach (single practitioner). Tomorrow: next time a run drifts, revert, edit the plan file, and restart instead of sending a third correction prompt.

## Details

Reported Dec 21 (faster plan-mode Q&A). Next steps: add 5–10 recurring preference defaults to your global CLAUDE.md / Cursor rules; put the two-pass rule (Intent Q&A, Implementation Q&A, Plan) in your plan prompt; on your next mid-build drift, revert and edit the plan file instead of chatting fixes. Related: METH-388.

## Sources

- [Cursor dynamic planning](https://cursor.com/blog/dynamic-planning-agents)
- [Stated-understanding checks](https://agentpatterns.ai/human/stated-understanding-checks/)
