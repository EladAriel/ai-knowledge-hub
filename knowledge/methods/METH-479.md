# METH-479: ThreadAtlas: keep every fact tied to its source

## Summary

Problem: Graph RAG pulls facts out of docs, merges them and summarizes them. The link to the original source gets lost, so neither the agent nor a person can check a claim. Solution: each document keeps its own facts, and every quote is pinned to its exact spot in the source. Search returns each fact with its source passage. The store can also be browsed as a wiki. Numbers: on LongMemEval, with 24,071 pooled docs and a 2,000-token budget, it scored 45.2% vs 33.6% for standard RAG. On separate histories the gain was only 3.8 points. Walking the graph across hops added 0.2 points. Limits: the chat histories are synthetic, the text is English only, and one model family built the graph. Adding or deleting documents over time is not built yet. The code is research notebooks from a master's project. The gain came from keeping the evidence, not from walking the graph. Next: check that each stored fact keeps its source ID and the text span it came from.

## Details

From a Dec 28 review (architects, devs). Related: PIPE-065 (check that every extracted entity or relation appears in its source text).

## Source notes

### Problem and solution

- Audience: architects and developers.
- **Problem:** Graph RAG extracts facts from documents and then merges and summarizes them. This breaks the connection to the original source, leaving neither an agent nor a person able to verify a claim.
- **Solution:** ThreadAtlas keeps each document's facts separate and anchors every quotation to its exact location in the source. Search results include the source passage along with each fact. The stored content can also be navigated as a wiki.
- The code is released under the MIT license; the repository has 1 star.

### Results

- On LongMemEval, using a pool of 24,071 documents and a budget of 2,000 tokens, ThreadAtlas scored 45.2%, compared with 33.6% for standard RAG.
- When histories were kept separate, the improvement was only 3.8 points.
- Traversing the graph over multiple hops contributed an additional 0.2 points.
- The improvement therefore resulted from preserving the evidence, not from traversing the graph.

### Limitations and next step

- The conversation histories are synthetic, and the text is only in English.
- A single family of models was used to construct the graph.
- Incremental addition or deletion of documents over time has not yet been implemented.
- The code consists of research notebooks from a master's project.
- **Next step:** Verify that every fact stored in your system retains the ID of its source and the span of text from which it was taken.

## Sources

- [ThreadAtlas paper (arXiv, Dec 21)](https://arxiv.org/abs/2612.33760)
- [ThreadAtlas repo (MIT, 1 star)](https://github.com/jhffmn82/threadatlas)
- [ThreadAtlas wiki demo](https://jhffmn82.github.io/threadatlas/wiki/)
