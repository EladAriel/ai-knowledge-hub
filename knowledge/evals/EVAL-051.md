# EVAL-051: Eval: cross-source join test

## Summary

A half-day eval (Nov 28). Write 20 questions that need two sources, such as "what did Slack decide about ticket X?", and 20 that need only one. Run both sets and compare accuracy. Also log whether the agent called both tools. A big gap means the joining step is your weakest link, not search.

## Details

What it catches: an agent that can search each source but fails when the answer lives in two of them, or that never calls the second tool.

Complements the end-to-end practice in PIPE-043 and METH-228.

## Sources

- [PIPE-043: end-to-end — route by data type, not everything into vectors](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-043.md)
- [METH-228: deepsense.ai SensAI: one agent, each source searched its own way](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-228.md)
