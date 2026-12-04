# METH-259: DoorDash DSG: one search gateway, separate from the model (Adopt-pattern)

## Summary

Built-in web search in the model is expensive, you cannot control it, and agents cannot share results. It also breaks structured output: Sonnet 4 ignored the instruction "answer only" in 78.1% of cases. DoorDash's DSG is one MCP-compatible search gateway for all agents, with an exact cache and a semantic cache. Search providers are swapped in a YAML file, and results come back as a structured tool reply. Search cost fell from $7.90 to $0.11 per 1,000 queries, and accuracy stayed almost the same (93.9% vs 93.4%). They note a limit themselves: on questions about fresh information (FreshQA), built-in search is still better. The post is from October and reached Hacker News on Dec 1. Recommendation: Adopt-pattern. Effort: medium.

## Details

Reported Dec 1. Term: search-induced verbosity (when built-in search is on, the model stops following the output format). Next: put search behind one shared gateway, and keep the model's output contract out of the search path.

## Sources

- [DoorDash DSG: search costs down 98%](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)
