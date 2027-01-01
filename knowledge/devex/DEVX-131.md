# DEVX-131: GitHub App without a private key: authenticate with the workflow's OIDC

## Summary

An authenticated workflow gets a short-lived GitHub App installation token through OIDC, without storing a private key in secrets. Agents that use an App token for cross-repo access or to trigger workflows no longer depend on a long-lived secret that needs rotation. Each policy allows one repo, one workflow file, one branch and event types; up to 10 policies per App. Public preview. Supported only for a private App installed on the organization that owns it, and for workflows in the same organization (official changelog + practitioner). In practice: `actions/create-github-app-token` from `v3.5.0` up, with `client-id`, without `private-key`, and with `id-token: write`. After all workflows have moved, delete the secret.

## Details

From a Dec 28 review. Related: DEVX-121 (openai/codex-action, which can sign in with GitHub Actions OIDC).

## Source notes

### Overview

- **What it is:** An authenticated workflow obtains a short-lived GitHub App installation token using OIDC, so no private key needs to be stored in secrets.
- **Why it helps:** Agents that use an App token to access other repositories or to trigger workflows no longer rely on a long-lived secret that must be rotated.
- **Scope of each policy:** A policy permits one repository, one workflow file, one branch, and specific event types. Each App can have up to 10 policies.

### Limitations

- This is a public preview.
- It is supported only for a private App that is installed on the organization that owns it, and only for workflows in that same organization (official changelog and practitioner report).

### In practice

- Use `actions/create-github-app-token` version `v3.5.0` or later, with `client-id` and `id-token: write`, and without `private-key`.
- Once every workflow has migrated, delete the secret.

## Sources

- [GitHub Apps trust Actions workflows as credentials (Dec 18)](https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)
- [create-github-app-token v3.5.0](https://github.com/actions/create-github-app-token/releases)
- [The Workflow Is the Credential Now (Dec 27)](https://apievangelist.com/2026/12/27/the-workflow-is-the-credential-now/)
