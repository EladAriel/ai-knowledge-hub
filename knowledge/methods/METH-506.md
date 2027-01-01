# METH-506: Review the plan together with the planning chat

## Summary

Problem: a fresh reviewer that sees only SPEC.md checks whether the plan is clear. It doesn't check whether the plan kept what you agreed on, so decisions that got dropped slip through. Fix: give one reviewer the spec plus the Q&A transcript, presented as its own earlier chat. Skip multi-stage review pipelines. Evidence: 47 design docs, each with 9 planted defects, reviewed by Opus. With the chat, it caught 94.8% of dropped decisions. With the doc alone, it caught 62.4%. Defects visible in the doc were caught at the same rate either way (87.5% vs 88.4%). Google's 5-stage Elephant-Goldfish plugin took 9.03 vs 1.81 minutes and found fewer defects than one reviewer (preprint, single author, AI judges). Next: before approving SPEC.md, run one subagent with this prompt: "Here's our planning chat and the spec. List every agreed decision that is missing or changed in the spec."

## Details

From a Dec 30 review on processing agent output. A corresponding development-workflow step based on the same study: one reviewer receives the spec and the Q&A as its own previous conversation and returns only the agreed decisions that are missing or changed.

## Source notes

### Problem and fix

- **Problem:** A new reviewer given only SPEC.md evaluates whether the plan is clear, rather than whether it preserves the decisions that were agreed upon. Decisions that were omitted can therefore go unnoticed.
- **Fix:** Provide a single reviewer with both the specification and the transcript of the questions and answers, framing the transcript as that reviewer's own previous conversation.
- Avoid using review pipelines that consist of multiple stages.

### Evidence

- Opus reviewed 47 design documents, each containing 9 deliberately inserted defects.
- With the conversation available, Opus detected 94.8% of omitted decisions. With only the document, it detected 62.4%.
- Defects that were apparent within the document itself were detected at essentially the same rate in both conditions (87.5% versus 88.4%).
- Google's Elephant-Goldfish plugin, which uses 5 stages, took 9.03 minutes compared with 1.81 minutes for a single reviewer, and detected fewer defects.
- Evidence: a preprint by a single author, evaluated by AI judges.

### Next step

- Before approving SPEC.md, run one subagent with:

> Here's our planning chat and the spec. List every agreed decision that is missing or changed in the spec.

### Implementation in a development workflow

- **Problem:** A reviewer that sees only the specification checks its clarity, not whether it retained the decisions made during the planning conversation. Omitted decisions pass through unnoticed.
- **Solution:** One reviewer receives the specification and the question-and-answer conversation as though it were its own earlier conversation. It returns only a list of agreed decisions that are missing or have been changed. Do not build a multi-stage review pipeline.
- **Relevance:** In the study, a reviewer with the conversation found 94.8% of omitted decisions, compared with 62.4% without it. There was no difference for defects visible in the document itself. A five-stage pipeline took five times as long and found fewer defects.
- **Limitation:** The study has a single author, and models assigned the scores.
- **Effort:** Low, approximately 20 minutes.
- **Source:** arXiv 2611.32668.

## Sources

- [Spec review with the planning chat (arXiv, preprint)](https://arxiv.org/abs/2611.32668)
