# METH-220: The model manages its own context (Pilot)

## Summary

Today the harness compresses the history automatically when the window fills, even when the model does not need it. The fix is an API that lets the model decide for itself when to compress and what to compress. It was tested in NOOA, NVIDIA's open harness. With a 32K budget, GPT 6.1's score rose from 21% to 56%, and Kimi used up to 41% fewer tokens. Reusing the KV cache after an edit also saved up to 15% of prefill cost. Why it matters: this is a cheap way to improve agents that work with a small context budget. The numbers are NVIDIA's own, and some models use the API inconsistently. Context compression has come up before (October 16, November 14, and CompAct-Bench on November 20, METH-192). Recommendation: Pilot. Effort: medium. arXiv 2611.34147.

## Details

Reported Nov 26.

## Sources

- [The model manages its own context](https://arxiv.org/abs/2611.34147)
