# METH-460: Google: one rules layer for people and coding agents

## Summary

Problem: the answer is spread over 100+ data sources. Agents pick the wrong table or miss a required filter. Solution: each business term gets a versioned "contract" that says which tables to trust, which filters are required, and which source wins. The chat assistant and coding agents both use it through MCP, with the same access checks. Google says it caught a chiller shortage months early. Caveat: a company blog, with no measured baseline and no code. Next: write contracts for the 5 terms your users ask about most.

## Details

From a Dec 26 review (architects, product). The approach is relevant to MCP-based systems. Related: METH-174 (Living Context Graphs: an enterprise semantic layer learned from verified query outcomes) and METH-314 (OntologyBench).

## Source notes

### Problem and solution

- Audience: architects and product teams.
- **Problem:** The information needed for an answer is distributed across more than 100 data sources. Agents may choose the wrong table or overlook a required filter.
- **Solution:** Define a versioned "contract" for each business term. The contract specifies which tables are trustworthy, which filters must be applied, and which source takes precedence.
- Both the chat assistant and coding agents access these contracts through MCP, subject to identical access checks.

### Relevance and caveats

- The approach fits well with work based on MCP.
- Google reports that the system detected a chiller shortage several months in advance.
- The source is a company blog. It provides no measured baseline and no code.

### Next step

- Write contracts for the five terms that your users ask about most frequently.

## Sources

- [Google blog (Dec 22): one rules layer for people and coding agents](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)
