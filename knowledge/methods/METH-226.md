# METH-226: CA-RAG: search for what each report section requires, not only for the topic

## Summary

Compliance-style reports have required clauses. A topic search can miss the evidence a clause needs. The fix: add each section's required items, taken from an ontology or rules graph, to the search query. With the top 6 results, recall went from 0.54 to 0.60. You need a good rules model first, and no code was released. Why it matters: it's worth a read if you generate structured engineering reports. Next step: skim the paper and see whether your report sections already have a required-items list you could add to search. For: architects and product. arXiv 2611.33497.

## Details

Reported Nov 27.

## Sources

- [CA-RAG](https://arxiv.org/abs/2611.33497)
