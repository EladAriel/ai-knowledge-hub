# METH-507: "All tests passed" in a PR description can fool the AI reviewer

## Summary

Problem: claims the reviewer can't check ("all tests passed", "reviewed by a senior maintainer", "safe to merge") lower the approval bar of some reviewer models. Fix: allow no outside-validation claims in the description unless they link to the actual run. Don't hide the description and don't tell the reviewer to "ignore claims". Both made things worse. Evidence: 50 known-bad and 50 known-good patches. The three claims raised approval of bad patches by 13.6–14.8 points on Llama-3.3-70B and Qwen2.5-72B (to 42% and 33%), and also in 5 of 6 smaller models. Claude Sonnet and two newer open models were not affected. Telling the reviewer to "ignore claims" made it reject far more good code. Removing the description raised approval of buggy code (study, accepted at ICSE 2027). Next: if you use GLM or Gemini through pi as a reviewer, test it once: the same bad diff, with and without those three lines.

## Details

From a Dec 30 review on processing agent output. A corresponding pre-review gate based on the same study would block such claims in the PR description unless they link to an actual run or a verification receipt, and ask the agent to replace them with a link while keeping the description itself. Another related practice is to distrust the description and then inspect the risky part. Related: METH-250 (claims-to-diff check).

## Source notes

### Problem and fix

- **Problem:** Statements that a reviewer cannot verify, such as "all tests passed", "reviewed by a senior maintainer", or "safe to merge", make some reviewing models more willing to approve changes.
- **Fix:** Do not permit claims of external validation in the pull request description unless the claim links to the actual execution.
- Neither hiding the description nor instructing the reviewer to "ignore claims" is a good alternative; both approaches produced worse results.

### Evidence

- The experiment used 50 patches known to be defective and 50 known to be good.
- For Llama-3.3-70B and Qwen2.5-72B, the three statements increased approval of defective patches by 13.6–14.8 points, reaching 42% and 33%, respectively. The effect also appeared in 5 of 6 smaller models.
- Claude Sonnet and two more recent open models showed no effect.
- Instructing the reviewer to disregard such claims caused it to reject substantially more good code.
- Removing the description increased the approval of code containing bugs.
- Evidence: a study accepted at ICSE 2027.

### Next steps

- If GLM or Gemini is used as a reviewer through pi, run a one-time test using the same defective diff, once with and once without the three statements.
- Add the comparison between the specification and the planning conversation to the plan approval step (METH-506).
- Test any reviewer that is not a Claude model once, using fabricated claims.
- A third item about tagging handoff notes was omitted from the original review because the Dec 28 review had already covered the same finding.

### Gate: unsubstantiated test claims in pull request descriptions

- **Problem:** An agent can write in a pull request description that all tests passed, that a senior developer reviewed the change, or that the change is safe to merge. In the study, these three claims led some open reviewing models to approve more defective code. For the two large 70B models, the increase was 14–15 points.
- **Solution:** Before the review, a short gate examines the pull request description. If such a claim lacks a link to an actual run or to a verification receipt, block it and instruct the agent to replace the claim with a link. Retain the description itself, because hiding the description or telling the model to ignore the claims worsened results in the study.
- **Relevance:** The effect varies by model. It was not observed in Claude Sonnet or in two newer open models, but any inexpensive reviewing model added through pi or OpenRouter could be susceptible.
- **Effort:** Low, approximately 20 minutes.
- **Source:** arXiv 2612.36207, accepted at ICSE 2027.

## Sources

- [PR description claims and AI reviewers (arXiv, ICSE 2027)](https://arxiv.org/abs/2612.36207)
