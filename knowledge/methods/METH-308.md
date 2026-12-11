# METH-308: Finding the right tool among thousands of MCP tools (Adopt-pattern)

## Summary

When an enterprise gateway exposes thousands of tools, the agent finds the right tool in the candidate list, but not in first place. The fix (255 servers, 3,021 tools): a limited preference for tools the user is used to. With it, the right tool comes first on 74% of queries instead of 36%. An LLM rerank raises that to 86% (an extra 324ms). Scanning every tool without retrieval reaches only 57%, at about 100× the token cost. Further recommendations: allow a tool to be called by its exact name, and keep tool descriptions identical between calls (so the cache and the permissions do not break). Why it matters: a production-proven recipe for any product with many tools. Continues the tool-overload topic (TagOut, 4 December). Next: Adopt-pattern, medium effort. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 7.

Dec 8 update: the source note covers the same paper (a production gateway with 255 MCP servers, no code). It adds the cap on the usage boost: the boost applies only within the top 20 results, at most 6% of the top score. Boosting tools by how often they are used had pushed familiar tools above the correct one. With the cap, getting the right tool first rose from 36% to 74%. Adding a yes/no LLM reranker, merged with the search order, raised it to 86% at about +324 ms. The reranker alone swung between 50% and 88% depending on prompt wording, and merging the two orders kept it steady. Keep tool descriptions identical byte for byte, because clients key permissions and prompt caches on that text. Caveat: only 50 test questions. Next step from that source note: if you boost anything by usage, cap the boost. Who adopts: devs.

## Sources

- [Finding the right tool among thousands of MCP tools](https://arxiv.org/abs/2612.06553)
