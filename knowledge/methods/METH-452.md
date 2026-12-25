# METH-452: The Goodhart Mirage: the score goes up, quality barely does (Adopt)

## Summary

Problem: models are picked and agents improved by an automatic checker that makes mistakes. Solution: an audit of 20 benchmarks and about 50,000 runs. The official checkers rejected 31% of correct solutions, and 20% of what they approved was wrong. Why it matters: when picking the best of 32 attempts, one model's official score rose from 68% to 97%, while real success rose only from 12% to 15%. Caveats: this is company research (Fidian), and its own reference checker is only about 94% accurate. Checker reliability is a recurring topic (Dec 17, 20 and 23). Next: Adopt: manually check a sample of "passed" and "failed" runs before improving by the score; low-medium effort (4/5, 2/5).

## Details

Reported Dec 24.

## Sources

- [The Goodhart Mirage (arXiv 2612.39507)](https://arxiv.org/abs/2612.39507)
