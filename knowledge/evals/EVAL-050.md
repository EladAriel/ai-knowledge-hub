# EVAL-050: Eval: feedback trust check

## Summary

A half-day eval (Nov 27). Take 30 thumbs-down answers and 30 answers nobody rated, and mark each one right or wrong yourself. Check two numbers: how many thumbs-down answers were really wrong, and how many wrong answers got no thumbs-down. If most wrong answers go unrated, feedback alone can't tell you how good the answers are.

## Details

What it catches: treating thumbs-down as a quality score when many wrong answers are never rated, or when some thumbs-down answers were actually right.

Complements the feedback-and-monitoring practice in PIPE-042. Related: EVAL-013 builds a regression suite from past failures, and EVAL-042 mines content gaps; this eval checks whether the feedback signal itself is trustworthy.

## Sources

- [PIPE-042: feedback and monitoring — one trace per answer, and a weekly thumbs-down review tagged by the stage that broke](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-042.md)
- [EVAL-013: regression suite from past production failures](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-013.md)
- [EVAL-042: content-gap mining from failed queries (gap rate and time-to-close)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-042.md)
