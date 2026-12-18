# PIPE-061: Pipeline: feedback & monitoring — draw fresh test questions each round

## Summary

The feedback-and-monitoring angle (Dec 15): testing every change against the same fixed eval set quietly overfits it. Draw fresh test questions each round, or accept a change only if it beats the current score by a clear margin.

## Details

Why: in one test with random labels, the benchmark score rose from 48.9% to 57.1% in 8 rounds, while the real test stayed near chance. Source: Illusion of Progress (arXiv 2612.18423).

This differs from earlier feedback-and-monitoring angles (PIPE-006, PIPE-015, PIPE-025, PIPE-033, PIPE-042, PIPE-052), which were about logging what the model saw, tracing and routing fixes, gap mining, weekly thumbs-down review, or tagging traces with versions.

## Sources

- [Illusion of Progress](https://arxiv.org/abs/2612.18423)
