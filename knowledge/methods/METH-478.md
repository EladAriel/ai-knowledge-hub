# METH-478: Lodge: open-source take on Palantir Foundry

## Summary

Problem: company data sits in silos, with no shared meaning or access rules. Solution: map it to real business objects with links, permissions and approved actions. Agents connect through MCP. Limit: very new. The repo was created Dec 25, and v0.1.1 came out early Dec 26 (Israel time). Next: borrow the design ideas. To try it, use Docker (needs 8 GB RAM) and the sample supply-chain files.

## Details

From a Dec 27 review (architects). Repo: lodge-data/lodge (Apache-2.0 core, paid enterprise folder, 12 stars).

## Source notes

### Overview

- Audience: architects.
- **Problem:** A company's data is divided among separate silos and lacks a shared meaning or common access rules.
- **Solution:** Lodge maps that data onto actual business objects, which have relationships, permissions, and a set of approved actions. Agents access these objects through MCP.
- Licensing: the core is under Apache-2.0, and there is a paid enterprise folder. The repository has 12 stars.

### Limitations and next step

- The project is very new: the repository was created on Dec 25, and version v0.1.1 was released early on Dec 26 (Israel time).
- **Next step:** Adopt useful ideas from its design. To evaluate it directly, run it with Docker, which requires 8 GB of RAM, and use the provided sample supply-chain files.

## Sources

- [Lodge repo](https://github.com/lodge-data/lodge)
