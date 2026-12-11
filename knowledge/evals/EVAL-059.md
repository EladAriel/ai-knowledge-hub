# EVAL-059: Eval: 4-way decision test (answer, re-check, ask, refuse)

## Summary

Half a day (Dec 6). Write 40 requests, 10 each where the right move is answer / re-check / ask / refuse (put stale facts in the re-check set). Count the 4×4 mix-up grid, and especially the unsafe rate: answered when it should have asked or refused.

## Details

What it catches: a gate that answers from stale or mixed-version records, or a small model that takes more unsafe actions when given a checklist.

Complements the freshness practice in PIPE-051. Related: EVAL-015 is a canary freshness and coverage test, not this 4-way decision grid.

## Sources

- [PIPE-051: agent/answer layer — a freshness gate before every answer](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-051.md)
