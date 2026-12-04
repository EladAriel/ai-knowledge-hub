# PIPE-041: Pipeline: the answer layer — split the question into parts, cite the covered ones, and name the parts the docs don't cover

## Summary

The answer-layer angle (Nov 26): split each question into parts. Match evidence to each part. Answer the covered parts with citations, and say plainly which parts the docs don't cover. Log the uncovered parts as content gaps.

## Details

This differs from earlier answer-layer angles (PIPE-005, PIPE-014, PIPE-024, PIPE-032), which were about structured disposition, code checks, or deciding whether to speak at all. The practice is partial coverage: answer what the docs support, name what they don't, and turn the uncovered parts into a gap list.

See also METH-218 (when the docs cover only part of the question) and EVAL-049 (part-level coverage test).

## Sources

- [PIPE-005: agent and answer layer](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-005.md)
- [PIPE-014: gated agent/answer layer with code checks](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-014.md)
- [PIPE-024: the answer layer (structured disposition + code checks)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-024.md)
- [PIPE-032: decide before you speak (already handled, threshold in code, verify before declining, cite-check)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-032.md)
- [METH-218: When the docs cover only part of the question](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-218.md)
