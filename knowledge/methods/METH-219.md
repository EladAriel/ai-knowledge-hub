# METH-219: Check support replies claim by claim, don't copy them

## Summary

Training a support agent on human operator replies teaches it their mistakes. About 1 in 4 factual claims in those replies had no full support in the knowledge base or tool records. The fix: split replies into claims. Claims with no support become fixes for the knowledge base and tools. Supported claims become training targets, scored against what the agent actually retrieved. Hallucination flags fell from 13.6% to 8.6% versus the fine-tuned baseline. In a live A/B test, chats closed without a human went from 63.3% to 80.8%. No code was released. Why it matters: "unsupported claim" works as a training signal and also as a list of content gaps in your knowledge base. For: architects and product. arXiv 2611.34341.

## Details

Reported Nov 26. Related: PIPE-015 already tracks unsupported claims as a monitoring signal; this row is about using them in training and as a content-gap list. Complements the practice of logging uncovered parts as gaps in PIPE-041.

## Sources

- [Check support replies claim by claim](https://arxiv.org/abs/2611.34341)
