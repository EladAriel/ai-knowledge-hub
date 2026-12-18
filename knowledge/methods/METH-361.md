# METH-361: AI Hulud: a worm that attacks the agent's config files (Adopt)

## Summary

Claude Code, Cursor and Gemini CLI run hooks and rules from the repo as soon as the folder is opened. What happens: a variant of Shai-Hulud uses stolen GitHub tokens and plants a SessionStart hook and an alwaysApply rule that run a password stealer. About 385 repos were hit, 345 of them within 44 minutes. As of Dec 10 it is still spreading. Why it matters: `.claude/` and `.cursor/` files are code that runs, and need to be reviewed like code. Recurs: agent supply chain (GitLab on Dec 11, PostHog on Dec 13). Recommendation: Adopt, low effort: scan the agent files in the PR and block unknown hooks.

## Details

Reported Dec 14. Related earlier rows: DEVX-082 (pre-trust peek at a cloned repo's agent config); run only managed hooks, since a live worm plants repo hooks. Related follow-up: a trust check of the project's agent config before opening it.

## Sources

- [AI Hulud, AIR Security](https://www.air.security/blog-posts/ai-hulud)
