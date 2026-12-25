# DEVX-121: openai/codex-action@v1: isolated PR review in two jobs

## Summary

OpenAI's official Action for running codex exec in CI, with a split between a job that analyzes and a job that writes a comment on the PR. In the official example the first job runs with contents: read, persist-credentials: false and permission-profile: ":workspace" (no network), and the second job (post_feedback) only posts the final-message as a comment. By default only users with write permission run the action. You can sign in with GitHub Actions OIDC without storing OPENAI_API_KEY, but only in versions after v1.14 (v1.16 as of Dec 21) (official repo/action). Practical tip: one YAML file with two jobs, alongside Claude Code. To remove it, delete the file.

## Details

Reported Dec 21. Next step: try a lean two-job PR review workflow (contents: read, then post_feedback), with OIDC instead of a static API key, as a light template that is easy to copy and remove. Related: METH-348 (GPT-6.3 Astra, which names openai/codex-action as a verified CI integration).

## Sources

- [openai/codex-action](https://github.com/openai/codex-action)
