# METH-284: Salesforce and AWS: agents get their own identity next to a shared context graph

## Summary

Agents often log in as the employee, so you can't tell who did what, and every team builds its own memory and retrieval. Salesforce Agent Identity gives each agent its own login with set limits, and it never goes beyond what the employee it works for can do. Agent Memory is a shared graph that agents read based on their permissions (GA now; Agent Identity is GA Dec 8). AWS Context (now GA, Dec 1) builds a context graph over S3, Redshift, SharePoint, Confluence, Salesforce and more. Agents reach it through MCP, see only what their user may see, and every answer shows its sources. User access ∩ agent access, plus a logged agent actor, is becoming the standard. No independent quality numbers (launch posts). Salesforce cites internal lifts of 32% task success and 22% cost savings.

## Details

Reported Dec 4. For: architects. Complements PIPE-049, METH-233 (Snap MCP Gateway) and METH-225 (AWS Enterprise-Managed Authorization). TOOL-011 is an older AWS ontology accelerator repo, not this Context GA launch.

## Sources

- [Salesforce Agent Identity + Agent Memory](https://www.salesforce.com/news/stories/agent-identity-business-context/)
- [AWS Context generally available](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
