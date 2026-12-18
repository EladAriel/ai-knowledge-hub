# PIPE-057: Pipeline: indexing — index relationships, not just text (shared fields for related docs)

## Summary

The indexing angle (Dec 11): index relationships, not just text. Save shared fields on every doc as index fields: owner, team, customer, linked tickets and tags. Then "related to this doc" means items that share those values, ranked with simple scoring and no model training. Who adopts: architects and devs.

## Details

Based on Learning-Free Attribute Hypergraphs (arXiv 2612.15128), which found this matched or beat a trained graph model on patents and book recommendations. It's weaker for new items that have few links.

This differs from earlier indexing angles (PIPE-011, PIPE-029, PIPE-038, PIPE-048), which were about alias switching, hybrid indexes, filtering during search, or source ids on derived items. The related-doc lookup eval is EVAL-065.

## Sources

- [Learning-Free Attribute Hypergraphs](https://arxiv.org/abs/2612.15128)
