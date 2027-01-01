# METH-475: CacheLint: most prompt-cache bugs are silent

## Summary

What it is: an analysis of 120 prompt-caching bugs from 10 open-source agents, and a tool that finds them. Why it saves: 90% of the bugs showed no error at all; 19% were in the usage counting itself: the cache worked, and the report was wrong; example: a gateway that rebuilt the system prompt on every turn raised cost by about 75%. Strength: paper (18 fixes accepted in projects, including Anthropic's official SDK). For a coding-agent harness: turn on caching by the provider's capability, not by the model name. This matters especially in OpenRouter and pi, where the same code meets different providers. Next step there: a cache check per provider: send two consecutive requests with the same long prefix. On the second request cache read should be greater than 0, and the count in the harness should match the raw usage.

## Details

From a Dec 27 review. Related: METH-417 (Where the Tokens Go: silent prompt-cache bugs).

## Source notes

### Overview

- CacheLint comprises an analysis of 120 prompt-caching bugs found in 10 open-source agents, together with a tool that detects such bugs.

### Findings

- 90% of the bugs did not produce any error.
- 19% occurred in usage accounting itself: caching functioned correctly, but the reported usage was incorrect.
- Example: a gateway that reconstructed the system prompt on every turn increased costs by approximately 75%.

### Evidence and application

- Evidence: a paper; 18 fixes were accepted by projects, including Anthropic's official SDK.
- **For a coding-agent harness:** Enable caching based on the provider's capabilities rather than the model's name. This is especially important for OpenRouter and pi, where the same code interacts with different providers.

## Sources

- [Silent and Costly (CacheLint)](https://arxiv.org/abs/2610.34817)
