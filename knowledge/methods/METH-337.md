# METH-337: MemCtrl: does your agent's memory actually forget?

## Summary

Users say "don't save this," "forget that," or "ignore that for now." Memory systems get tested on what they keep, not on what they're told to drop. MemCtrl is a benchmark with 3 tests: Incognito (don't store new info), Forget (delete stored info), and Withhold (ignore for now, use again once lifted). It tests 6 memory systems plus ChatGPT and Claude. No system passed all three, and the more a system remembered, the worse it was at control. ChatGPT and Claude still used restricted info in 39.4%–64.7% of the restricted cases, on average. Why it matters: a company brain with memory will get "forget this customer detail" requests, and getting those wrong is a trust and compliance risk. Next step: run one MemCtrl test persona against your memory layer. Who adopts: architects and devs.

## Details

Reported Dec 11. Code: ethz-spylab/memctrl, MIT, 0 stars, posted Dec 10. The eval to try is EVAL-066. MemCtrl is also listed under new terms (METH-347).

## Sources

- [MemCtrl paper (arXiv)](https://arxiv.org/abs/2612.16892)
- [MemCtrl code (MIT)](https://github.com/ethz-spylab/memctrl)
