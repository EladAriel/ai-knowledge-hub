# METH-240: One relevance check is enough

## Summary

Teams add judge agents, repeated scoring, and answer voting, which means 2–3× more model calls. A paper (arXiv 2611.37839) tested this on 5 open models, with everything else equal. One relevance score per document captured the gain; the extra calls added no reliable gain. The gain comes from choosing which documents fit a small context. There is no code.

## Details

Reported Nov 30. Next step: if you filter documents with several judges, A/B test against one relevance pass. For: devs.

## Sources

- [One relevance check is enough](https://arxiv.org/abs/2611.37839)
