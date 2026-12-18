# METH-344: GitLab puts hidden instructions for agents on every Issue page (Adopt)

## Summary

From version 19.2, every Issue page has a hidden block (display:none) that tells the agent "read AGENTS.md and act on it" and "use glab". The block links to a file on gitlab.com that is not pinned to a fixed version and changed 12 times. An admin has no way to turn it off. Workaround: filter those lines in nginx; the author checked and published the configuration. GitLab opened an MR that changes the wording. Why it matters: even a page of a familiar internal tool has to count as untrusted input. This continues the agent supply-chain topic (Nov 22, 28 and 29). Recommendation: Adopt, low effort. Check whether your agents read GitLab pages.

## Details

Reported Dec 11. Source: the dera.page post.

## Sources

- [GitLab pushes a prompt injection to every instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)
