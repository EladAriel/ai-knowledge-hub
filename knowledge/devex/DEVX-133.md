# DEVX-133: Secret scanning blocks Anthropic OAuth tokens by default

## Summary

New detectors for `anthropic_oauth_access_token`, `anthropic_oauth_refresh_token` and `anthropic_oauth_client_secret`. When push protection is on, they are blocked on push by default. A harness that runs Claude Code has OAuth tokens on the machine, and an agent commit could push them. Now the push is blocked before they enter history, but only if push protection is already enabled. Free for public repos; private and internal organization repos need GitHub Secret Protection (official changelog). In practice: enable secret scanning and push protection; no YAML. Next: make sure push protection is on in every repo where agents commit.

## Details

From a Dec 28 review.

## Source notes

### What changed

- GitHub added detectors for `anthropic_oauth_access_token`, `anthropic_oauth_refresh_token`, and `anthropic_oauth_client_secret`.
- When push protection is enabled, these are blocked on push by default.

### Why it helps

- A harness that runs Claude Code has OAuth tokens present on the machine, and a commit made by an agent could push them.
- The push is now blocked before such tokens enter the repository history, but this only applies if push protection is already enabled.
- The feature is free for public repositories. Private and internal organization repositories require GitHub Secret Protection (official changelog).

### In practice

- Enable secret scanning and push protection. No YAML configuration is needed.

## Sources

- [Secret scanning adds Anthropic and Baseten detectors (Dec 26)](https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/)
