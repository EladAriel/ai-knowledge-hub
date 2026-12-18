# PIPE-051: Pipeline: agent/answer layer — a freshness gate before every answer

## Summary

The answer-layer angle (Dec 6): pass each passage to the agent with its date and version. In code, block answers that mix records from different versions, and re-fetch anything older than your freshness rule. Allow 4 outcomes: answer, re-check, ask, refuse.

## Details

This differs from earlier answer-layer angles. PIPE-005 already said to enforce an evidence contract in code (reject citations that are not exact substrings). The added rule is time consistency: records must fit together in date and version before an answer is allowed. The studies are on METH-297 and METH-298. The 4-way decision test is EVAL-059.

Who owns it: Architects require valid_at and version on every chunk returned to the agent, and the mixed-version block in code. Devs implement the four outcomes. Product reviews EVAL-059.

See also METH-175 (StaleBench) and EVAL-015 (canary freshness).

Dec 14 update: the answer-layer angle is a new row, PIPE-060 (put the user's known rules and preferences in a short "must apply" block at the top of the answer prompt, not mixed in with other retrieved memories). The know vs. act eval is EVAL-069.

## Sources

- [PIPE-005: agent and answer layer](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-005.md)
- [METH-297: Answers built from records that don't match in time](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-297.md)
- [METH-298: Answer, check, ask, or refuse? A freshness check matters most](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-298.md)
- [EVAL-059: 4-way decision test (answer, re-check, ask, refuse)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-059.md)
- [PIPE-060: agent/answer layer — put the user's rules in a short "must apply" block](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-060.md)
- [EVAL-069: know vs. act](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-069.md)
