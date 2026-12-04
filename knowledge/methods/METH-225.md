# METH-225: AWS lets agents act for employees through Okta

## Summary

An agent signed into your app still needs its own way into AWS, which means extra keys or a consent screen for each user. The fix is Enterprise-Managed Authorization, an MCP extension. The company's identity provider decides which AI apps may act for which employees, and normal IAM permissions still apply. Why it matters: a company brain needs agents that act as the user, with only the user's rights. AWS now supports this as a standard feature, and your stack is already on AWS. Next step: read the setup section and check whether it fits your agent-to-AWS MCP path. For: architects.

## Details

Reported Nov 27. See also PIPE-030 (two identities on every call, filter before the model).

## Sources

- [AWS: Enterprise-Managed Authorization](https://aws.amazon.com/blogs/security/secure-agentic-access-to-aws-with-enterprise-managed-authorization/)
