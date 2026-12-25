# METH-449: Saved lessons can fail silently when a rule changes: scoped updates

## Summary

Problem: one rule changes, but the agent keeps trusting its old note. On both policy tests, it got 0 of 48 affected cases right. The other side: rewriting the note too broadly broke nearby rules that were still correct, dropping them to 0 of 36. Solution: write down when each lesson applies, and update only the part that changed. On the tax test, a scoped fix scored 78 of 120, against 53 of 120 with the old note left unchanged. Limits: it changed one rule at a time, and the linked code repo was empty on Dec 24. Next: add "applies when" and "source" fields to your agent's saved lessons.

## Details

Reported Dec 24; aimed at architects and devs. Paper: "When Useful Experience Fails Silently" (arXiv, Dec 23). This is the main risk if you copy Qubot (METH-448). The neighbor-damage test (EVAL-079) checks whether a fix breaks nearby cases.

## Sources

- [When Useful Experience Fails Silently (arXiv, Dec 23)](https://arxiv.org/abs/2612.38409)
