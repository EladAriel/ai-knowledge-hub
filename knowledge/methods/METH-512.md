# METH-512: CATOM: handing control between a cheap and an expensive agent (Pilot)

## Summary

Problem: coding agents consume many tokens of an expensive model. Solution: a cheap agent explores the task and decides when to hand it to the expensive agent. The expensive agent does the work itself or returns part of it, and decides whether the result needs review. Why it matters: estimated cost fell by 33.7%–79.6% compared with the expensive model alone, on two coding benchmarks. Caveat: this is a more flexible version of the familiar idea of combining cheap and expensive models. The share of solved tasks fell by 0.9–7.9 points in 4 of 8 configurations. No code found. Next: Pilot, medium effort (3/5, hype 2/5).

## Details

From a Dec 31 review. The review notes that cost reduction recurred on Dec 28 and Dec 30. Related: METH-415 (harness bloat and cheap workers) and EVAL-090 (CodeRouteBench).

## Source notes

### Problem and solution

- **Problem:** Coding agents use a large number of tokens from expensive models.
- **Solution:** An inexpensive agent investigates the task and chooses when to transfer it to the expensive agent.
- The expensive agent either completes the work itself or sends part of the work back, and determines whether the outcome requires review.

### Results and caveats

- On two coding benchmarks, estimated costs decreased by 33.7%–79.6% relative to using the expensive model alone.
- This is a more adaptable variant of the well-known approach of combining inexpensive and expensive models.
- In 4 out of 8 configurations, the percentage of solved tasks decreased by between 0.9 and 7.9 points.
- No code was found.

### Context and next step

- Reducing costs was also discussed on Dec 28 and Dec 30.
- **Next step:** Pilot, medium effort. Ratings: 3/5; hype 2/5.

## Sources

- [CATOM paper (arXiv)](https://arxiv.org/abs/2612.47866)
