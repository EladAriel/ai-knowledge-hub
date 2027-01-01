# METH-493: FastAPI now supports MCP: add an MCP server with separate authentication (Pilot)

## Summary

Problem: agents needed a separate MCP server to use your app's data and actions. Solution: since FastAPI 0.169.0 (Dec 27), `app.mcp()` adds an MCP server to the same app. One function can serve both your API and agents. It bundles the existing FastMCP library. Warning: FastAPI's login checks don't apply to MCP tools. By default, anyone who can reach the MCP server can call them. A login parameter set only with `Depends()` may even become an argument the client can fill in. Next: try it locally and pass an authentication provider with `app.mcp(auth=...)` before exposing it.

## Details

From a Dec 29 review (devs, architects): using FastAPI and MCP, you can run fewer services, but permissions need their own setup. Another Dec 29 review covered the same feature: an official FastMCP-based add-on puts an MCP server inside a FastAPI app, and simple functions can serve both. That review calls this convenience only, not a new method, and repeats the documentation warning that existing FastAPI authentication does not apply to MCP tools, which need separate authentication. Suggested next step: Pilot in a side project, low effort (3/5, hype 2/5).

## Source notes

### Feature overview

- Audience: developers and architects.
- **Problem:** Previously, agents required a separate MCP server in order to use an application's data and actions.
- **Solution:** Starting with FastAPI 0.169.0, released Dec 27, `app.mcp()` adds an MCP server to the same application. A single function can serve both the API and agents.
- Internally, this feature packages the existing FastMCP library.
- **Relevance:** Applications that use FastAPI and MCP can operate fewer services, but permissions must be configured independently.

### Security warning

- FastAPI's authentication checks do not extend to MCP tools.
- By default, anyone able to access the MCP server can invoke its tools.
- An authentication parameter specified only through `Depends()` may even turn into an argument that the client is able to supply.
- **Next step:** Test the feature locally, and provide an authentication provider using `app.mcp(auth=...)` before making the server accessible.

### Second review

- **Problem:** Exposing an existing API to agents requires maintaining a separate MCP server.
- **Solution:** An official add-on built on FastMCP places an MCP server inside a FastAPI application, and simple functions can serve both purposes.
- **Relevance:** It eliminates one server from the working environment. This is purely a convenience, not a new technique.
- **Warning from the documentation:** By default, anyone who reaches the server can invoke the tools. Existing FastAPI authentication does not apply to MCP tools, so separate authentication must be configured for them.
- **Next step:** Pilot in a side project, low effort. Ratings: 3/5; hype 2/5.

### Additional security note

- If trying FastAPI's new MCP support, remember that the application's existing authentication does not apply to MCP tools. Configure separate authentication for those tools before exposing them.

## Sources

- [FastAPI docs: MCP](https://fastapi.tiangolo.com/tutorial/mcp/)
- [Hacker News discussion](https://news.ycombinator.com/item?id=51086720)
