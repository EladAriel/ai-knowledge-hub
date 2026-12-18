# DEVX-103: Claude status page uptime now counts successful requests

## Summary

Uptime is now the share of requests that succeed in each five-minute window, instead of being based on posted incidents. It's shown separately for each Claude API model class, claude.ai, and Claude Code. Server errors count as failures, including 529 (overloaded). Client errors like 429 (rate limited) don't count. The old incident-based numbers are still on the page, and customer SLAs don't change. Only if you track reliability for an app that calls Claude: the per-model number is a better check when you're judging an outage. Example: a Python app that calls Sonnet can compare the Sonnet uptime with its own error logs before blaming its own code.

## Details

From the Claude changelog (Dec 11).

## Sources

- [Status page uptime from successful requests](https://claude.com/changelog/status-page-uptime-from-requests)
