# METH-330: ReDefiNER: pull out entities using a plain-English rulebook

## Summary

Every team defines "customer", "product" or "ticket ID" differently, and those definitions keep changing. Retraining a model each time is slow, and sending every doc to a big LLM is expensive. The fix: a small 0.8B model that runs on a CPU. You write a rulebook with entity types, numbered rules, which rule wins, and exclusions. The model marks the exact spans in the text. To change what it extracts, you edit the rulebook, not the model. Numbers: across 13 datasets it averages 59.8 F1, against 58.1 for GoLLIE 34B. But 7 of those datasets were used to pick the released model. On the other 6 it scores 48.0 against 55.7, so it's weaker than the headline. It often ignores rules that go against common sense, like "only revenue amounts." English only. Next step: run it on 50 of your tickets with a 3-type rulebook and compare it with your current LLM extraction. Who adopts: devs.

## Details

Reported Dec 10. ReDefiNER on GitHub: Apache-2.0, 10 stars. The matching enrichment practice (a versioned rulebook) is PIPE-056. The repo stays a source here rather than a TOOL row.

## Sources

- [ReDefiNER on GitHub (Apache-2.0)](https://github.com/jungroo-ai/redefiner)
- [ReDefiNER paper](https://arxiv.org/abs/2612.14592)
