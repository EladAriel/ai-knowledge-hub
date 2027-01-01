# METH-468: Fix the request before the plan-mode questions start

## Summary

Problem: a rough request leaves things out, so the interview spends questions on basics. Fix: the agent rewrites your request first and marks what it added. You correct the rewrite, then the questions begin. Why it matters: 26 students and professionals wrote 130 requirements, and GPT-4o rewrote them. People rated the rewrites better on all four measures, including match with their intent. 43% of rewrites brought up something the person hadn't mentioned. About 5% added a mistake, so read the additions. Strength: small user study. It tested written requirements, not finished code or shorter interviews. Try: "Before asking anything, rewrite my request in 5 lines or fewer. Mark everything you added with [added]. Wait for my corrections."

## Details

From a Dec 25 review on faster plan-mode Q&A. Suggested next step there: add the prompt lines from METH-468 and METH-469 to your existing grilling prompt.

## Source notes

### Problem and fix

- **Problem:** When a request is rough, it omits information, and the subsequent interview uses its questions to cover basic points.
- **Fix:** The agent begins by rewriting your request and identifying what it has added. You correct the rewritten version, and only then does the questioning start.

### Findings

- 26 students and professionals wrote 130 requirements, which GPT-4o then rewrote.
- Participants gave the rewritten requirements higher ratings on all four measures, including how well they matched the participants' intent.
- 43% of the rewrites introduced a point that the person had not mentioned.
- Roughly 5% introduced an error, so the additions need to be read carefully.

### Evidence and prompt to try

- Evidence: a small user study. It evaluated written requirements, rather than completed code or the length of interviews.
- Suggested prompt:

> Before asking anything, rewrite my request in 5 lines or fewer. Mark everything you added with [added]. Wait for my corrections.

## Sources

- [Supporting Stakeholder Requirements Expression with LLM Revisions (paper)](https://arxiv.org/abs/2601.16699)
