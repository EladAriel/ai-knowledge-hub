# EVAL-060: Eval: re-ask signal check

## Summary

Half a day (Dec 7). From your logs, find cases where the same user asks a similar question again within 2 minutes. Hand-label 30: did the first answer actually fail? If most did, track re-ask rate weekly per source as a free failure alarm. If not, tighten the matching rule.

## Details

This is the eval to try from the Dec 7 feedback-and-monitoring notes. The matching pipeline practice is PIPE-052 (tag every trace with versions).

## Sources

- [PIPE-052: feedback & monitoring — tag every trace with versions](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-052.md)
