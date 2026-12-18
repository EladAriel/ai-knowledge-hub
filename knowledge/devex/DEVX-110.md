# DEVX-110: OpenTelemetry for the Claude Platform (generally available)

## Summary

OpenTelemetry is a common standard for tracing app requests. Claude Platform tracing now works with any tool that supports it, including tracing batch requests, following tool use into MCP servers, and tracking token use and errors per end user. Only if you already trace your app with OpenTelemetry, or want to see where Claude calls slow down or fail. Example: a Python API that calls Claude can show each Claude request in the same trace as the rest of the request.

## Details

From the Claude changelog (Dec 16).

## Sources

- [OpenTelemetry for the Claude Platform](https://claude.com/changelog/opentelemetry-for-claude-platform-is-generally-available)
