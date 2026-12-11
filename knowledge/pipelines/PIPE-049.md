# PIPE-049: Pipeline: permissions/ACL — an agent acting for a user may do only what both allow

## Summary

The permissions angle (Dec 4): check every retrieval and tool call against both the user's access and the agent's own scope, and only allow what both allow. Log the agent and the user as separate actors. Never let an agent use a shared service account that sees everything.

## Details

This differs from earlier permissions angles (PIPE-003, PIPE-021, PIPE-030). PIPE-021 already said to search as the user, not the agent, and to give derived items the intersection of their sources' access. METH-233 and METH-225 already described a gateway that checks both the person and the agent. The added rule is the on-behalf-of check at every retrieval and tool call, with the agent and the user logged as separate actors, and no all-seeing service account.

Who owns it: Architects require the intersection check and the two-actor audit log. Devs implement it on each retrieval and tool path. Product reviews the revocation-lag test (EVAL-057).

See also METH-284 (Salesforce Agent Identity and AWS Context, now GA) and EVAL-057.

## Sources

- [PIPE-021: permissions for derived knowledge and agent identity](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-021.md)
- [METH-233: Snap MCP Gateway: every agent call is checked against both the person and the agent (Adopt the pattern)](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-233.md)
- [EVAL-057: revocation-lag test](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/evals/EVAL-057.md)
- [METH-284: Salesforce and AWS: agents get their own identity next to a shared context graph](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-284.md)
