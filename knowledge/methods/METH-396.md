# METH-396: CapProof: stop agents from treating documents as permission

## Summary

Problem: agents read untrusted docs, memory or tool output and treat them as permission to send messages, edit files or run commands. Solution: a checker makes sure every action that changes something traces back to a real grant and matches that exact action. It then issues a one-time pass, called an `ExecutionLease`. Numbers: 185 of 200 attacks ended safely. The other 15 were crash or retry cases, and each got at most one pass. On a separate sealed set, 0 of 50 attacks caused an unauthorized effect. Caveats: there is no public GitHub repo. The paper links an anonymous review copy, but that page returned 401 when checked. Coverage is limited to foreground MCP message, file and command paths. Next: at your MCP boundary, never let retrieved context grant write permission. Require a one-time pass tied to the specific action. Who adopts: architects, devs.

## Details

Reported Dec 19 (stage: enrichment).

## Sources

- [CapProof paper (arXiv, Dec 17)](https://arxiv.org/abs/2612.28569)
