# METH-435: Rashomon Recall: which memory system wins depends on the benchmark (Adopt)

## Summary

Problem: the same memory system wins on one benchmark and loses on another. Finding: vector search leads by 11.1 points on LongMemEval, and ICE leads by 17.4 on real chats. What decides it is whose words the question asks about: on questions about the assistant's answers, ICE leads by 18.5, and the reranker carries the lead. Why it matters: don't choose a memory system from one benchmark. Caveat: single author. Recurring topic: memory reliability (Dec 18, Dec 21). Next: Adopt, low effort: test on real questions, including questions about the assistant's answers.

## Details

Reported Dec 22. The code is in the ice-research repo.

## Sources

- [Rashomon Recall (arXiv 2612.34986)](https://arxiv.org/abs/2612.34986)
- [ice-research code](https://github.com/Deepnar/ice-research)
