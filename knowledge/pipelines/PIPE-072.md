# PIPE-072: Pipeline: parsing and chunking — don't index lonely pieces

## Summary

Today's parsing-and-chunking angle, from the Dec 27 review: index a paragraph or table together with its neighbors. In a test on 80 business reports, this raised the evidence found in the top 10 results from 37% to 79% with dense search. Those results also held more text, so compare at equal text size.

## Details

From a Dec 27 review (Practice of the day: don't index lonely pieces) (stage: parsing/chunking, after ingestion yesterday; next: enrichment). Source: arXiv 2612.38955. This differs from PIPE-045 (expand with nearby same-section passages at answer time): here the neighbors are part of the indexed piece itself. Related: PIPE-036 (chunk inside sections, keep tables whole). The nickname-test eval from the same review is EVAL-084.

## Source notes

### Practice

- Instead of indexing an isolated passage, index each paragraph or table along with the passages adjacent to it.

### Evidence and limitation

- In a test using 80 business reports, this approach increased the proportion of evidence retrieved within the top 10 results by dense search from 37% to 79%.
- The retrieved results also contained a larger amount of text. Comparisons should therefore use an equal amount of text.

## Sources

- [Test on 80 business reports (arXiv)](https://arxiv.org/abs/2612.38955)
