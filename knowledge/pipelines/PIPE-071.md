# PIPE-071: Pipeline: ingestion — keep the plain summary, and add situation and task tags for "have we handled this before?"

## Summary

Today's ingestion angle (meetings), from the Dec 26 review: keep the plain summary for broad questions, and add separate situation and task tags for "have we handled this before?". Searching by tags alone, the right past case came first 64% of the time, vs 36% with generic tags. Early result: only 28 questions.

## Details

From a Dec 26 review (Practice of the day: ingestion (meetings)) (stage: ingestion, after end-to-end yesterday; next: parsing and chunking). The review notes it was a quiet holiday and the items are from Dec 10–24, newly included in that review. Source: the meeting archives paper (arXiv, Dec 23). This differs from earlier ingestion angles such as PIPE-063 (rewrite "my", "you" and "we" into explicit owners). The "no winner" eval from the same review is EVAL-081.

## Source notes

### Practice for ingesting meetings

- Retain the ordinary summary for answering broad questions.
- Add distinct tags describing the situation and the task, to support questions of the form "have we handled this before?"

### Evidence and limitation

- When searching only by tags, the correct previous case ranked first for 64% of questions with these tags, compared with 36% with generic tags.
- This is an early result, based on only 28 questions, from a paper on meeting archives (arXiv, Dec 23).

## Sources

- [Meeting archives paper (arXiv, Dec 23)](https://arxiv.org/abs/2612.38552)
