# METH-264: GovernRAG: lock the AI to the documents a human approved

## Summary

In safety work (maintenance manuals, SOPs), someone approves "these docs, this version." Then files change, the index is rebuilt, and the assistant quietly answers from something nobody approved. GovernRAG (arXiv 2612.02208) saves a fixed snapshot of approved doc/chunk IDs, file hashes, and search settings. Search only inside it. If any file or index stops matching, block answers until a person re-approves. Then check that the answer is backed by the evidence: one retry, otherwise "I don't know." Normal dense and hybrid search returned 9 out-of-scope chunks out of 50 and went outside the approved docs in 6 of 10 live questions. GovernRAG: 0 out of scope, and it caught all 5 simulated file changes. Limits: very small pilot (10 + 40 questions), no official code, and the simple checker refused 4 of 8 answerable questions (task success 50%).

## Details

Reported Dec 2. The source note says this matches engineering settings, where an answer from an old revision is a real risk. Next step: steal the idea. Save a hash manifest per index build and refuse answers when it doesn't match. For: architects.

## Sources

- [GovernRAG](https://arxiv.org/abs/2612.02208)
