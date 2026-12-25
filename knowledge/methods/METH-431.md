# METH-431: RepeatMem: questions that need every matching memory, not just the top few

## Summary

Problem: a question like "which customers asked for X, except Y?" needs every match. Normal top-k search returns only a few, and nothing shows that some are missing. Solution: as each session is saved, it is filed under reusable keys. A question is turned into an AND / OR / NOT filter over those keys, and the results are merged with your memory system's normal search. Numbers: the share of questions where all needed evidence reached the top 10 rose by 13.4 points on average, across LongMemEval, BEAM and MemBench with 3 memory systems. It improved in 8 of 9 combinations. Limits: it can't express order, number comparisons or relationships between things yet, and running it needs an OpenAI API key. Next: write 10 "list all…" questions with known full answers, and count how many your agent answers completely. Who adopts: devs, architects.

## Details

Reported Dec 23 (stage: agent/answer).

## Sources

- [RepeatMem paper (arXiv, Dec 21)](https://arxiv.org/abs/2612.34253)
- [RepeatMem repo (MIT)](https://github.com/asmath472/RepeatMem)
