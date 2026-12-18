# METH-367: Evidence-Traceable RAG: a right answer isn't a traceable answer

## Summary

With RAG on, a fine-tuned Qwen3-14B got 80% of answers right, but only 4% had citations that software could verify. The base model scored 83% right and 90% traceable. Solution: the model returns only the answer plus local IDs like E1 and E2. Software then maps those IDs to the doc, page and clause. Check 3 things separately: was the evidence found, is the answer correct, and do the citations resolve. Caveat: the paper was submitted Sep 21, so it isn't new this week. The code is a small demo. Why it matters: auditability matters in enterprise deployments. Never let the model write the source details itself. Next: run `examples/run_demo.py`. It needs no GPU and no API key. Then copy the idea of resolving citations in software. Who adopts: architects and devs.

## Details

Reported Dec 15 (feedback & monitoring). Code: Qingchuan-ZHU/evidence-traceable-rag, Apache-2.0, synthetic data only, 0 stars.

## Sources

- [Evidence-Traceable RAG paper (arXiv)](https://arxiv.org/abs/2612.17422)
- [Evidence-Traceable RAG code (Apache-2.0)](https://github.com/Qingchuan-ZHU/evidence-traceable-rag)
