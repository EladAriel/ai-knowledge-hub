# METH-233: Snap MCP Gateway: every agent call is checked against both the person and the agent (Adopt the pattern)

## Summary

When an agent calls a tool through a service account, the identity of the person who asked is lost along the way. The call fails, or the agent runs with broader permissions than it should. The fix: one gateway (built with Docker) that sits in front of more than 60 MCP servers and more than 1,100 tools, with about 1.6 million calls a week. Every call carries a token that identifies both the requester and the agent, and both need permission. An agent starts read-only. A destructive tool needs approval from both the agent's team and the tool's owners. A tool that has not been classified cannot be granted. OAuth tokens sit in a separate service run by the security team. Why it matters: a production playbook, with numbers, for agent permissions in a company. The idea (act as the user) is not new; the value is in the implementation. The topic returns after 18 November and 27 November. Next step: Adopt the pattern — dual checks, and classify every tool as read, write or destructive. Effort: medium.

## Details

Reported Nov 28. See also PIPE-030 (two identities) and METH-225 (AWS Enterprise-Managed Authorization).

Dec 4 update: Salesforce Agent Identity and AWS Context are now generally available (METH-284). The same user ∩ agent check, plus a logged agent actor, is becoming the vendor standard. This item stays the Snap MCP Gateway pattern.

## Sources

- [Snap MCP Gateway](https://eng.snap.com/mcp-gateway)
- [Vendor GA of agent identity (see METH-284)](https://www.salesforce.com/news/stories/agent-identity-business-context/)
