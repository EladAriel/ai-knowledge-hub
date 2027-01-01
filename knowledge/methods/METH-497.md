# METH-497: Check that you understood the plan, not just that the plan is complete

## Summary

Problem: a plan can state every rule and you can still get some of them wrong. You approve feeling sure, but you're not. Fix: the plan lists each rule as one line with a link to its file:line. For the 2–3 rules that matter most, the agent asks you to predict one real call, like `parse("") returns → ?`. After the build, it runs that same call and shows your guess next to the real result. Why: 24 developers checked an agent's task write-up before any code was written. With rules as source-linked lines over two rounds, the write-ups stated 70 of 72 rules, and correct answers rose 51.4% → 83.3%. With plain text they rose 62.5% → 72.2%. The adjusted gap was 17.2 points, which is not statistically significant. Even so, 11 answers were wrong both before and after the review. For 10 of them the plan stated the rule in full, and confidence on them still rose from 31% to 56%. The second round took a median of 46 seconds (small study, preprint, Dec 25). Next: add one line to your grill skill: "For the 2–3 riskiest rules, have me predict one input → output. After building, run it and show my guess vs the real result."

## Details

From a Dec 29 review on faster plan-mode Q&A. Based on the same study, an extension to a decisions contract could be limited to risky tasks: hide the result of 1–2 examples and have the user guess it before code is written. The study found the problem, but the prediction fix is an untested suggestion by the researchers. Related: METH-456 (quiz yourself before approving important agent work).

## Source notes

### Problem and fix

- **Problem:** Even if a plan includes every rule, the person reading it may misunderstand some of them and approve the plan with unwarranted confidence.
- **Fix:** Write each rule in the plan as a single line linked to its file and line. For the 2–3 most important rules, have the agent ask the user to predict the outcome of an actual call, for example `parse("")` returns → ?
- Once implementation is complete, the agent executes that same call and displays the user's prediction alongside the actual result.

### Findings

- 24 developers reviewed a task description written by an agent before any code was produced.
- When rules were presented as lines linked to source code across two rounds, the descriptions included 70 of 72 rules, and the proportion of correct answers increased from 51.4% to 83.3%. With ordinary text, correct answers increased from 62.5% to 72.2%.
- The adjusted difference was 17.2 points and was not statistically significant.
- Nevertheless, 11 answers were incorrect both before and after the review. In 10 of these cases, the plan fully described the rule, yet confidence in those answers increased from 31% to 56%.
- The median duration of the second round was 46 seconds.
- Evidence: a small study, published as a preprint on Dec 25.

### Next step

- Add this instruction to your grill skill: "For the 2–3 riskiest rules, have me predict one input → output. After building, run it and show my guess vs the real result."

### Gate: predict one result before approving

- **Problem:** A person can read a complete plan and confidently approve it while still misunderstanding a rule. In the study involving 24 developers, 11 answers were wrong both before and after reading. For 10 of them, the rule had been written in full, and the developers' confidence actually increased.
- **Solution:** Extend a decisions contract in which every decision comes with an example and a test. Only for risky tasks, the harness conceals the result of 1–2 examples and asks the user to predict it. If the prediction differs from the plan, stop and clarify before writing any code. At the end, show the prediction next to the actual result.
- **Relevance:** Approval then also verifies that the user understood the plan, rather than only checking that the plan appears good.
- **Limitation:** While the study identified the problem, the prediction step is a proposal by the researchers that has not yet been evaluated. It is therefore best to begin as an experiment and count how many errors it detects.
- **Effort:** Low, approximately 20 minutes.
- **Source:** arXiv 2612.41683.

## Sources

- [Plan comprehension study (arXiv, preprint)](https://arxiv.org/abs/2612.41683)
