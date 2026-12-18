# METH-340: Alibaba DMS: a gate between agents and databases

## Summary

When agents write SQL, they either get blocked with no explanation or run unsafe queries. Solution: the agent only sees the database tables and columns it's allowed to see. Each query gets one of four answers: Allow, Ask, Approve, or Deny, plus a reason the agent can use to fix the query and send it again. Permissions are checked again after an approval. It runs more than 12,000 agents inside Alibaba. It decided correctly whether a query could run right away 99.62% of the time, against 95.28% for ProxySQL. No code was released. Next: use the four answers plus a reason for any agent tool that changes data. Who adopts: architects and product.

## Details

Reported Dec 12 (permissions/ACL).

## Sources

- [Alibaba Cloud DMS gateway paper (arXiv)](https://arxiv.org/abs/2612.10717)
