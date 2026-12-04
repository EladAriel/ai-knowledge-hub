# METH-229: KnowledgeClaw: when a file changes, the facts built from it change too

## Summary

Graph and memory systems pull facts out of documents but never clean up. Edit or delete the source and the old facts stay, so the agent answers from things that are no longer true. The fix: every node in the graph remembers which files it came from. An agent handles each add, delete or refresh along those links. In 2,000 edits, no leftover fact survived, while an add-only store built up 10,148 of them. One refresh took 2.6 seconds, versus 118 seconds to rebuild everything. Why it matters: your connectors probably handle edits for chunks, but not for the summaries, entities and links made from them. This shows the fix is cheap. Caveat: it was built for a personal knowledge base, on an academic benchmark. The repo is MIT-licensed, with 2 stars, and the last code push was Nov 20. Next step: pick 5 deleted docs and check whether any entity or summary built from them is still in your store. For: architects. arXiv 2611.24294.

## Details

Reported Nov 29. Complements the ingestion practice in PIPE-044. See also METH-047 (AfterDeleteBench) and METH-027 (Tether: withdraw memories when their sources break). Dec 3 update: the indexing practice (PIPE-048) and tombstone test (EVAL-056) are about the same delete path — derived items should list their source docs, and stale text should not remain in the top 10 after a sync. This row stays the KnowledgeClaw system and its 2,000-edit figures.

## Sources

- [KnowledgeClaw](https://arxiv.org/abs/2611.24294)
- [LHRLAB/KnowledgeClaw](https://github.com/LHRLAB/KnowledgeClaw)
