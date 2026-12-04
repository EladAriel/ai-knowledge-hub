# PIPE-043: Pipeline: end-to-end — route by data type, not everything into vectors

## Summary

The end-to-end angle (Nov 28): route by data type, not "everything into vectors." Give each tool a short description of what it covers and what it doesn't. Run every call as the user. Return small, cited results so the main agent's context stays clean.

## Details

This differs from earlier end-to-end angles (PIPE-007, PIPE-016, PIPE-026, PIPE-034), which were about the connector flow, question-type routing, a compiled wiki, or gate-then-score tests. The practice is per-source tools, run as the signed-in user, with tight cited returns.

See also METH-228 (deepsense.ai SensAI) and EVAL-051 (cross-source join test).

## Sources

- [PIPE-007: end-to-end company brain](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-007.md)
- [PIPE-016: end-to-end with question-type routing](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-016.md)
- [PIPE-026: end-to-end search plus a compiled wiki](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-026.md)
- [PIPE-034: end-to-end — gate, then score](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-034.md)
- [METH-228: deepsense.ai SensAI: one agent, each source searched its own way](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-228.md)
