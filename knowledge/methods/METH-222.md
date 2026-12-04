# METH-222: Partial Routing: a lead model hands subtasks to a cheap worker (Pilot)

## Summary

Routing that picks one model for the whole task wastes money, because every task has easy parts and hard parts. The fix: analyze earlier runs, find recurring subtasks, and build a delegation instruction. The lead model decides during the run what to hand to the cheap worker, with no training of either model. On ViBench the score rose from 70.2 to 78.5, at 19% lower cost. Why it matters: cost savings with no training. This is a generalization of cascades, which has come up before (November 13). No code is mentioned, and the numbers are the authors' only. Recommendation: Pilot. Effort: medium. arXiv 2611.33402.

## Details

Reported Nov 26.

## Sources

- [Partial Routing](https://arxiv.org/abs/2611.33402)
