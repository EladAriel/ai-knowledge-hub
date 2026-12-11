# METH-287: Drift Monitor: call a strong model only when the cheap agent drifts (Pilot)

## Summary

A cheap agent tends to drift from what the user asked, and checking every step with a strong model is too expensive. The fix: a small model (3.35B) reads the session and gives a drift score from 0 to 100. Only above a set threshold is a strong advisor called. AUROC rose from 0.55 to 0.96, and the false-alert rate fell to 5.4%. Frontier models with the same prompt gave 5–6× more false alerts. In a live agent, unrequested files fell from 2.48 per session to 0, and passing tests rose from 84% to 99%, with the advisor called on 29% of steps. The authors note failures on deletions and on agents that refuse a fix. This is a general form of cascades (13 and 26 November). Recommendation: Pilot. Effort: medium. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 4.

## Sources

- [Drift Monitor](https://arxiv.org/abs/2612.06122)
