# DEVX-132: Workflow lockfiles: pin actions, including transitive ones

## Summary

`gh actions-lock` creates `.github/workflows/actions.lock`, which pins a commit for every action and every action it pulls in. The workflow keeps readable tags. An agent that adds a new `uses:` can't quietly bring in a moving tag. There is a stale-lockfile check that changes no files and can run as a CI gate. Dependabot updates the lock in the same PR, and there is a Require lockfile policy. Regular SHA pinning locks only the top level. The original write-up marked this as public preview per the Oct 14 announcement; it has been GA since Oct 28, 2026, on Free, Team and Enterprise Cloud (official + practitioner). In practice: `gh extension install github/gh-actions-lock`, then `gh actions-lock`, commit the lock file, and add a stale check in CI. To remove it, delete one file. Next: run `gh actions-lock` on one repo and add a stale-lockfile check as a fast CI gate.

## Details

From a Dec 28 review.

## Source notes

### Overview

- `gh actions-lock` generates `.github/workflows/actions.lock`, which locks every action, as well as every action that those actions pull in, to a specific commit. The workflow itself continues to use readable tags.

### Benefits

- An agent adding a new `uses:` cannot silently introduce a tag that moves.
- A check detects a stale lockfile without modifying any files, and can run as a CI gate.
- Dependabot updates the lock in the same PR, and a policy called Require lockfile is available.
- By comparison, ordinary SHA pinning locks only top-level actions.

### Availability

- The original write-up described this as a public preview, based on the announcement of Oct 14. It has actually been generally available since Oct 28, 2026, on the Free, Team, and Enterprise Cloud plans (official announcement and practitioner article).
- The practitioner article "Lock your GitHub Actions" received 337 points on Hacker News.

### In practice

1. Run `gh extension install github/gh-actions-lock`.
2. Run `gh actions-lock`.
3. Commit the lock file.
4. Add a stale-lockfile check to CI.

To remove it, delete a single file.

## Sources

- [Workflow lockfiles GA (Oct 28)](https://blog.github.com/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/)
- [gh-actions-lock](https://github.com/github/gh-actions-lock)
- [Lock your GitHub Actions (practitioner)](https://hugovk.dev/blog/2026/lock-github-actions/)
