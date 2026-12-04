# PIPE-042: Pipeline: feedback and monitoring — one trace per answer, and a weekly thumbs-down review tagged by the stage that broke

## Summary

The feedback-and-monitoring angle (Nov 27): log every answer as one trace — the question, the retrieved document IDs with scores, the answer, and the user's feedback. Each week, review the thumbs-down answers and tag the stage that broke. Treat feedback as a noisy hint, not a score.

## Details

This differs from earlier feedback-and-monitoring angles (PIPE-006, PIPE-015, PIPE-025, PIPE-033), which were about a capture-and-score loop, logging what the model saw, routing a versioned fix, or mining content gaps. The practice is the minimum trace plus a weekly review that treats thumbs-down as a hint, not a quality score.

See also EVAL-050 (feedback trust check).

## Sources

- [PIPE-006: feedback and monitoring loop](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-006.md)
- [PIPE-015: feedback & monitoring v2 (log what the model saw) + unsupported-claim monitor](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-015.md)
- [PIPE-025: feedback and monitoring (trace → score → route fix → versioned write)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-025.md)
- [PIPE-033: feedback and monitoring — the gap-mining loop (cluster real failures, route to owners, re-answer, close)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-033.md)
- [EVAL-050: feedback trust check](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-050.md)
