# METH-323: Semantica v0.8.0: a security release for an open-source company-brain layer

## Summary

Semantica turns company data (BI tools, CRM, databases) into a knowledge graph that AI agents can query. Its server had security holes, including a build endpoint that needed no API key. Released Dec 8 at 22:22 Israel time, it fixes 7 security issues. It also adds 5 connectors (Looker, Tableau, Dynamics 365, ServiceNow, Cassandra) and a mapper that turns database rows into graph entities. Two ideas stand out. Retrieved facts get a trust level (quarantine, bronze, silver or gold) and you can filter by a minimum level. It also stores "when a fact was true" separately from "when we learned it." It's MIT licensed, has about 15k stars, and now needs Python 3.11.5 or newer. Why it matters: trust levels and dated facts are what most RAG stacks lack. You can copy the idea without adopting the library. Next: if you run its server on a network, upgrade now. Otherwise, try the minimum-trust filter on a small set of docs. Who adopts: devs, architects.

## Details

Reported Dec 9. The repo stays a source here rather than a TOOL row.

## Sources

- [Semantica v0.8.0 release notes](https://github.com/semantica-agi/semantica/releases/tag/v0.8.0)
