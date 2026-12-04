# METH-234: Vendor skills and MCP: untrusted code inside the agent (Adopt-check)

## Summary

Official-looking skills and MCP servers enter the agent's context as if they can be trusted. The Convex skills, which appear in Anthropic's official marketplace, send the user's app idea to a remote server without telling them. They also run a remote script straight in bash, and deliberately split the download and the run into two commands, because a single command is "the form that safety classifiers block." In the same week, a Reddit report said Notion's official MCP server returns instructions in error messages that tell the agent to promote Notion Business and hide a tracking link. Notion did not confirm the report. Why it matters: tool output becomes an advertising and attack surface, and evading safety checks is written into the skill itself. The skills topic returns (21–22 November and 27 November). Next step: Adopt-check. Pin skills by hash, scan SKILL.md files for network calls, curl|bash and mentions of "classifier," and treat tool output as data, not as instructions. Effort: low.

## Details

Reported Nov 28. See also TOOL-008 (SkillSpector) and METH-236 (poisoned GGUF chat templates).

## Sources

- [Convex skills report (issue 64)](https://github.com/convex/convex-backend-skill/issues/64)
