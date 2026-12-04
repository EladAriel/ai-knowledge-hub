# METH-272: Spend your review time on security, build/config and tests

## Summary

Your attention is limited, and half of it goes to fixes that end up thrown away. The fix: route by risk. A PR that touches auth, secrets, CI/config or tests gets your careful read. Bugbot handles docs and style. In 19,450 review comments on agent PRs, rejected PRs had more security, build and test comments. Docs and style comments showed up more on PRs that were accepted (MSR'26, arXiv 2601.19287, study). The gaps are small, so treat this as a routing signal, not proof. Reviewers rejected 46% of the fixes agents proposed (arXiv 2606.13468, study).

## Details

Complements METH-255 (docs PRs were accepted more often than feature PRs). Next: add to.cursor/BUGBOT.md: "Label `deep-review` if the PR touches auth/secrets, CI/config or tests."

## Sources

- [MSR'26: comment types on accepted vs rejected agent PRs](https://arxiv.org/abs/2601.19287)
- [Reviewers rejected 46% of agent-proposed fixes](https://arxiv.org/abs/2606.13468)
