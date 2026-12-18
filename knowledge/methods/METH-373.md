# METH-373: CertMem: memory that says "not sure" when facts conflict

## Summary

Agent memory always picks one answer. Example: "Chicago", then "moved to the suburbs", then an undated "Boston now". The memory confidently returns one of them, even when the evidence doesn't decide. Solution: it saves every version with its source and time. It answers only when every valid reading agrees. Otherwise it says the answer isn't determined, and why. Numbers (the authors' own): on MEME it got 84–95% right and 4–7% wrong. The baselines, including Mem0, BM25 and full context, were wrong 19–51% of the time. It reads 2–46x fewer tokens than full context. Limit: the repo is brand new. Only the engine runs with no API key; reproducing the paper's experiments needs one. Why it matters: when a user's facts change, like their role, project or owner, the brain stops giving stale answers with confidence. Next: run the quick-start sample on 5 of your own conflicting facts. Who adopts: devs and architects.

## Details

Reported Dec 16 (end-to-end). Code: EonHao/CertMem, MIT, Python, 0 stars, created Dec 15.

## Sources

- [CertMem paper (arXiv)](https://arxiv.org/abs/2612.24625)
- [CertMem code (MIT)](https://github.com/EonHao/CertMem)
