# PIPE-065: Pipeline: enrichment — check that every extracted entity or relation appears in its source text

## Summary

The enrichment angle (Dec 19): before an extracted entity or relation goes into the graph or index, check that it appears in its source text. Unsupported facts fall from about 10% to near 0%, according to the ontology-anything README.

## Details

This goes with METH-395 (ontology-anything). This differs from earlier enrichment angles (PIPE-010, PIPE-019, PIPE-028, PIPE-037, PIPE-047, PIPE-056), which were about extraction and entity resolution, keeping what the source said apart from what we concluded, dating changed facts, and a versioned rulebook for entity rules. The schema-shift check eval is EVAL-074.

## Sources

- [ontology-anything repo (Apache-2.0)](https://github.com/gogoymh/ontology-anything)
