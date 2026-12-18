# METH-384: Frames: the prompt cache as a third category of agent context (Pilot)

## Summary

Problem: in long agents, 89.9% of tokens come from the cache ("the hit rate looks great"), but cache writes (9.3% of tokens) are 54–68% of input spend. Solution: a Frame is a fixed prompt prefix, with a name and version (FRAME.md), like a skill. Next to it, a log of cost and resets, and a replay on recorded traffic to price a change before publishing it. Why it matters: the cache hit rate is a misleading metric, and what costs money is rewriting the prefix. The data is from a single developer (206K calls). The stable-prefix idea is known; what's new is the log and the replay. Recommendation: Pilot, low effort: measure spend on cache writes, not only the hit rate.

## Details

Reported Dec 17. Also noted (Dec 17): in one developer's agent logs, 89.9% of input tokens came from the cache, but cache writes, only 9.3% of tokens, were 54–68% of input spend; keeping the start of the prompt stable means real savings; no code released.

## Sources

- [Frames (arXiv 2612.25352)](https://arxiv.org/abs/2612.25352)
