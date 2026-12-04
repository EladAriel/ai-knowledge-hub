# METH-257: Bosch SuSi-RAG: a graph search that runs on a real factory line

## Summary

Maintenance questions ("station X shows error Y, why?") need cause-and-effect chains across many records. Plain vector search finds similar text, not the right record. SuSi-RAG (arXiv 2611.30588) turns each question and each past maintenance record into a small graph (symptom, part, error code, station, process), then matches graph to graph, mixed with normal vector search. Experts set the weights (symptom 0.40, part 0.15, error code 0.15…). On its first test, top-1 right record went from 61.5% to 96.2% (26 questions) and expert-rated answers from 44.9% to 84.1% (23 of those questions) vs vector RAG. It has been live for 8+ months, on 10,664 questions, with 3.75% confirmed wrong. The first test is small, and no code was found.

## Details

Reported Dec 1. The source note says it looks a lot like engineering data (part, load case, failure mode), and is strong proof that a small fixed set of entities beats a "graph of everything." Next step: list the 5–6 fields that define one of your records and try matching on them before you embed. For: architects. Earlier GraphRAG items do not cover this system.

## Sources

- [Bosch SuSi-RAG](https://arxiv.org/abs/2611.30588)
