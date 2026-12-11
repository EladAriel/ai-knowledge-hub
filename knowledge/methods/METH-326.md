# METH-326: OpenRouter State of AI 2026: how agents actually consume tokens (Adopt-check)

## Summary

It is hard to plan costs for an agent product without real usage data. In November, 79% of tokens came from agent keys. An average agent request contains 86.2K tokens, versus 3.5K in a human request. An input token that was not cached costs about 8 times a cached one, and an output token costs about 28 times. Open models handle 73%–78% of tokens, but closed models still get about 3/4 of the spend. Why it matters: cost is set by the cache-hit rate and how often the agent re-reads the same context, not by the model price. These are OpenRouter's own data. This is the fourth time the cost-and-cache topic comes up (2 December, 7 December, 8 December). Next: Adopt-check, low effort: measure in the product how many tokens are in a request and what the cache-hit rate is. Effectiveness 4/5, hype 3/5.

## Details

Reported Dec 9.

## Sources

- [OpenRouter State of AI 2026](https://openrouter.ai/state-of-ai/2026)
