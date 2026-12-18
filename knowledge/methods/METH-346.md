# METH-346: Decision models as a judge of agent conversations: Grafana Gavel-1 (Pilot)

## Summary

An agent can fail quietly. Nobody reads all the conversations, and judging with a commercial model is expensive. Solution: Grafana launched Gavel-1, a model that gives each conversation a probability of failure, partial success or success. The Flash and Nano versions are open and run on your own machines. In parallel, a paper shows decision models are too confident when information is missing. Its fix is an extra option, "not enough evidence", which lowers confidently wrong answers from 33–39% to 2–4%. Why it matters: you can check 100% of conversations at low cost. Grafana's numbers are the vendor's. The topic recurs (Oct 10, Nov 23). Recommendation: Pilot, medium effort.

## Details

Reported Dec 11. On Dec 13, decision models came back as a gatekeeper for tool calls (METH-353).

## Sources

- [Grafana announcement](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)
- [arXiv 2612.16699](https://arxiv.org/abs/2612.16699)
