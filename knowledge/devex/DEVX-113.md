# DEVX-113: Claude can now see images returned through the MCP connector (beta)

## Summary

Before, when a remote MCP tool returned an image, Claude on the Messages API only got a line of text saying an image came back. Now, in beta, Claude gets the actual image. To turn it on, send `mcp-client-2026-11-21` as your only MCP beta header. Only if your app connects to remote MCP servers that return charts, screenshots, or other images. Example: a Python support app calls an MCP tool that returns a screenshot of a failed checkout, and Claude can now read the screenshot instead of a placeholder line. Use it to let Claude judge a chart a reporting tool returns. Use it to check a UI screenshot an MCP browser tool returns.

## Details

Reported Dec 19; Claude changelog entry from Dec 18.

## Sources

- [MCP tool images](https://claude.com/changelog/mcp-tool-images-on-the-messages-api)
