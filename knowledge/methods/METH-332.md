# METH-332: Re-test RAG cheaply after doc updates (Exact Request Reuse)

## Summary

Running the full eval again after every doc change is expensive. The fix: after the update, rebuild each request sent to the model. If it's exactly the same as before, reuse the old answer and only re-score it against the new correct answer. Numbers: this skipped 47% of answer generations and caught all 11 known regressions. It only works if the model gives the same output every time. Savings ranged from 9% to 52%, depending on how often the retrieved passages changed. Who adopts: devs.

## Details

Reported Dec 10. No code.

## Sources

- [Exact Request Reuse paper](https://arxiv.org/abs/2612.14597)
