# METH-316: A tool that failed and was recorded as a success (Adopt-check)

## Summary

In Microsoft Agent Framework, Google ADK, LlamaIndex and BeeAI, when a tool result is converted from one format to another, the error text stays but the status becomes "success". An empty error message is also treated as success. Impact: retries, error budgets and policies are not triggered, and the agent continues as if everything is fine. Why it matters: a silent bug in a layer everyone trusts. The study is based on controlled runs, not only a claim. Next: Adopt-check, low effort: a test that fails a tool on purpose, and checks that the error reaches the model and the policy.

## Details

Reported Dec 8. An empty exit with a non-zero code counts as failure.

## Sources

- [A tool that failed and was recorded as a success](https://arxiv.org/abs/2612.10809)
