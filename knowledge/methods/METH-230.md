# METH-230: Uniko: agent memory with no LLM cost to load

## Summary

Memory tools like Graphiti and Cognee call a language model on every message, so loading old chat history is slow and costs money. The fix: an embedded Rust and Python engine that pulls facts out with small local models, and links each fact to the messages behind it. Recall needs no language-model call. The vendor's own test says 5,882 chat turns loaded in 7.5 minutes with $0 in API spend, 81.2% answer accuracy on LoCoMo, and 4.0 seconds per answer, versus 6.2 seconds for Graphiti and 7.0 for Cognee. The tests ran in May–June. The repo is Apache-2.0, with 5 stars, and v0.6.0 came out Nov 25. Next step: `pip install uniko`, load one real support-thread history, and compare it with your current memory layer. For: devs.

## Details

Reported Nov 29. Graphiti also appears in TOOL-006; Cognee in TOOL-017.

## Sources

- [Uniko (Dragonscale)](https://blog.dragonscale.ai/introducing-uniko-better-agents-faster-answers-free-memory/)
- [rustic-ai/uniko](https://github.com/rustic-ai/uniko)
