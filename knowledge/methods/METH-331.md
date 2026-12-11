# METH-331: BadCarrier: GraphRAG can pass a hidden instruction to your agent

## Summary

In a graph, an entity can match the question, but the system then gives the model the whole source document. That includes any text an attacker planted in it. Numbers: a harmless test instruction showed up in 52–93% of answers across Microsoft GraphRAG, HippoRAG 2 and PropRAG. Splitting sources into 200-token chunks cut that to 2–26%. An adapted attack still got through 26–65% of the time. Why it matters to you: every page your brain pulls in from Slack or Confluence could carry an instruction. Next step: send the model only the matched passage, never the full source document. Who adopts: architects.

## Details

Reported Dec 10. Paper: AAAI-27; code is Apache-2.0. The injection marker test is EVAL-064.

## Sources

- [BadCarrier paper (AAAI-27)](https://arxiv.org/abs/2612.14246)
- [BadCarrier code (Apache-2.0)](https://github.com/st4ckoverf1ow/BadCarrier)
