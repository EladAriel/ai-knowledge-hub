# DEVX-134: gh event listen: an agent waits for PR events without polling

## Summary

What it is: a command added in GitHub CLI v2.105.0 that prints each pull request event as a JSON line, such as a submitted review, a branch change, a merge conflict or the end of a check suite. Why it helps: by default it exits after the first event, so an agent can open a PR, wait for an event and continue. It also has --count, --follow, --timeout and --jq. Caveat: public preview, with access through the Event Streams waitlist. In practice: replace a polling loop in a coding-agent harness with this command. After each event, read the current state, because events can repeat or be lost. Each PR usually has several check suites, so check with gh pr checks whether all CI has finished.

## Details

From a Dec 31 review. Evidence: official repo/action.

Example command:

```bash
gh event listen --resource <PR-URL> --event com.github.pull_request.review.submitted.v1 --timeout 30m
```

## Source notes

### Overview

- This command was added in GitHub CLI v2.105.0. It prints every pull request event as a JSON line, for example a submitted review, a change to a branch, a merge conflict, or the completion of a check suite.
- By default, the command exits after the first event. An agent can therefore open a PR, wait for an event, and then continue.
- It also supports `--count`, `--follow`, `--timeout`, and `--jq`.

### Limitations

- The command is in public preview. Access requires joining the Event Streams waitlist (official repo/action).

### In practice

Replace a polling loop in a coding-agent harness with:

```bash
gh event listen --resource <PR-URL> --event com.github.pull_request.review.submitted.v1 --timeout 30m
```

- After each event, read the current state, because events may be repeated or lost.
- A PR usually has several check suites. To find out whether all of CI has finished, check with `gh pr checks`.

## Sources

- [GitHub changelog, Nov 18](https://blog.github.com/changelog/2026-11-18-wait-for-pull-request-events-with-github-cli/)
- [gh event listen manual](https://cli.github.com/manual/gh_event_listen)
