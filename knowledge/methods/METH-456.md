# METH-456: Quiz yourself before approving important agent work

## Summary

Problem: feeling in control doesn't mean you know what the agent decided. Fix: before a big approval, answer three short questions about the agent's main decisions, then check them against the diff. Why it matters: OpenAI quizzed 94 of its researchers on their own Codex sessions. On the decisions they rated most important, 51% of attempted answers were right; guessing would give 33%. Codex had disclosed only 60% of those decisions. People who felt more in control did not score significantly better. Caveat: company report. It measured the gap; the quiz as a fix is this note's suggestion and is untested. Next: on one risky PR, ask: "Quiz me on the 3 decisions that are hardest to undo. Take them from the diff and session, not your summary. Show answers with file:line after I reply." A wrong answer means reading that part before merging.

## Details

Reported Dec 24 (reports that help you decide faster). The quiz is an untested manual habit.

## Sources

- [OpenAI: human oversight of AI research](https://openai.com/index/human-oversight-of-ai-research/)
