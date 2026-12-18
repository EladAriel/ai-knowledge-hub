# METH-385: Gemini Decision 2: fast decisions with probabilities, no text (Pilot)

## Summary

Problem: fast judging (routing, guardrails, RAG ranking, screen checks) with a regular LLM is slow and expensive. Solution: a model that returns probabilities for yes/no, choice and score questions, without generating text. It answers in 120–170ms, with 256K tokens of context, and accepts text, image, audio, video and PDF. Price: $0.10 per million input tokens, no charge for output. Why it matters: it jointly leads the Artificial Analysis decision index (79, up 13). These are the maker's claims. On Dec 13, Decision 1 was found to block too much (6.1%). Decision models come up for the fifth time (Dec 11, 13, 15, 16). Recommendation: Pilot, low-to-medium effort: run it on your guardrails or routing set, against the current model.

## Details

Reported Dec 17. Earlier decision-model rows: METH-139 (Gemini Decision 1), METH-353 (decision models as a gatekeeper for tool calls).

## Sources

- [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)
