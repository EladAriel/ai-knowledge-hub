# PIPE-053: Pipeline: end-to-end — build one thin slice first

## Summary

The end-to-end angle (Dec 8): pick one source, one question type and one user group. Build the full path (sync → parse → index with permissions → answer with citations → log → eval) and give it to 5 users before you add a second source. Problems usually show up where stages hand off to each other, and you only see that once the full path runs.

## Details

This differs from earlier end-to-end angles (PIPE-007, PIPE-016, PIPE-026, PIPE-034, PIPE-043), which were about the connector flow, question-type routing, a compiled wiki, gate-then-score tests, or routing by data type. The practice is to ship one thin vertical slice of the whole path, to 5 users, before adding a second source.

The citation support check is EVAL-061. See also METH-314 (OntologyBench).

Dec 16 update: the end-to-end angle is a new row, PIPE-062 ("forget" must work everywhere: a delete request has to clear the vector store, the raw graph storage and derived summaries, and is checked by trying to rebuild the fact from what's left). The forget, then probe eval is EVAL-071.

## Sources

- [EVAL-061: citation support check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-061.md)
- [METH-314: OntologyBench: AI-built semantic layers don't help yet, but human-checked ones do](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-314.md)
- [PIPE-062: end-to-end — "forget" must work everywhere](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-062.md)
- [EVAL-071: forget, then probe](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-071.md)
