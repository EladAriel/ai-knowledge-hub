# METH-362: ToolVisor (Microsoft): try write actions without touching the real system (Pilot)

## Summary

Mocks don't reflect the real state, and a real write can't be undone. Solution: writes are saved in a private log per session and merged into the real reads. Why it matters: it runs in production in Copilot Tuning, with 713 tools and 12.28 million calls in November. In tree search on AutomationBench, success rose from 48.6% to 77%. It fits evals, training and safe planning. Recommendation: Pilot, medium-high effort (about 600 lines of handler per server). 4/5, 2/5.

## Details

Reported Dec 14.

## Sources

- [ToolVisor (arXiv 2612.17637)](https://arxiv.org/abs/2612.17637)
