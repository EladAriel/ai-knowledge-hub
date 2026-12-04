# EVAL-049: Eval: part-level coverage test

## Summary

A half-day eval (Nov 26). Write 20 three-part questions where your docs cover 0, 1, 2 or 3 of the parts. Label each part of the answer: answered from the docs, answered plus an extra claim, correctly says "not covered," or filled in from the model's own knowledge. Track the fill-in rate and the extra-claim rate before and after the prompt rule. You can reuse the first paper's repo labels and judge prompt.

## Details

What it catches: answers that quietly fill in uncovered parts from the model's own knowledge, and answers that overstate what the docs actually say.

Related: METH-155 tests whether a citation came from memory, not this part-by-part coverage check. Complements the answer-layer practice in PIPE-041 and METH-218.

## Sources

- [METH-155: Cited but Unused: citations look fine even when the answer came from the model's memory](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-155.md)
- [PIPE-041: the answer layer — split the question into parts, cite the covered ones, and name the parts the docs don't cover](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-041.md)
- [METH-218: When the docs cover only part of the question](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-218.md)
