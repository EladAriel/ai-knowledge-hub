# METH-470: Keep a way for the agent to ask you after planning ends

## Summary

Problem: new decisions come up during the build. If the agent has no clear way to reach you, it often guesses and says nothing. Fix: give it a direct way to ask, not just a notes file. Why it matters: across 15 models, agents that hit a planted issue finished without raising it 57% of the time with no way to reach anyone, and 25% with a dedicated tool. When the task left a decision open and there was no way to ask, 76% finished silently. With no planted issue, they almost never sent a message: 3 of 1,800 runs. Strength: preprint, simulated tasks. It didn't test Claude Code's own question tool. In Claude Code, --permission-prompts none removes the question tool (docs). Use it only when no decisions are left. Otherwise use a background session, where questions wait for your answer (docs).

## Details

From a Dec 25 review on faster plan-mode Q&A. Suggested next step there: check whether any of your unattended runs use --permission-prompts none. A related practice is to give the agent an explicit escalation command. Related: METH-321 (four named reasons to stop).

## Source notes

### Problem and fix

- **Problem:** Additional decisions arise while the work is being built. If the agent lacks a clear way to contact you, it frequently makes a guess without mentioning it.
- **Fix:** Provide the agent with a direct mechanism for asking questions, rather than only a notes file.

### Findings

- Across 15 models, when agents encountered an issue that had been deliberately planted, 57% finished without raising it if they had no way to contact anyone. With a dedicated tool, this dropped to 25%.
- When the task left a decision unresolved and the agent could not ask questions, 76% finished without saying anything.
- When no issue was planted, agents rarely sent messages: only 3 of 1,800 runs.
- Evidence: a preprint using simulated tasks. The study did not evaluate Claude Code's built-in question tool.

### Application in Claude Code

- According to the documentation, `--permission-prompts none` removes the question tool.
- Use that setting only when there are no remaining decisions. Otherwise, use a background session, in which questions wait until you answer.

### Next steps

1. Add the prompt lines for rewriting the request (METH-468) and identifying questions that need a prototype (METH-469) to your existing grilling prompt.
2. Check whether any unattended runs use `--permission-prompts none`.

## Sources

- [Flag or Proceed: when AI agents reach out to humans (paper)](https://arxiv.org/abs/2612.18640)
- [Claude Code headless docs: permission prompts](https://code.claude.com/docs/en/headless)
