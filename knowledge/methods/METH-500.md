# METH-500: Weekly harness OpenRouter routing (Dec 29): keep last week's models, trial SubQ Savant 1.5

## Summary

From a Dec 29 review of coding models. Bottom line: keep last week's models in a coding-agent harness. Their OpenRouter prices are unchanged. One cheap model is worth a trial, and the main thing to watch is not to turn on privacy or quantization filters globally. `subquadratic/subq-savant-1.5` (Dec 21) costs $0.05 / $0.25 per 1M tokens in / out and reads up to 4M tokens; its list price is $0.10 / $0.50. OpenRouter's current coding agent score from Artificial Analysis is 51, versus 47 for Mistral 5 Flash. Subquadratic is a US-based company. Try it on non-sensitive code for codebase Q&A and long-log triage. Only Subquadratic serves it, and it isn't on OpenRouter's ZDR list. Mistral 5 Flash is still slightly cheaper for output tokens ($0.24).

## Details

Other changes since last week: Verified ZDR (Dec 21) limits requests to providers with stronger data-retention checks; Google Vertex, Amazon Bedrock and OpenAI are among the providers that qualify. It is optional: check that your models still work before turning on Verified ZDR only in privacy settings. `:tee` routes only to hardware-isolated endpoints; it is mostly for open-weight models and isn't needed for the current picks. `anthropic/claude-haiku-5.5` jumps from $0.10 / $0.50 to $0.50 / $2.50 at 100k prompt tokens: keep long-context work off Haiku.

Model routing per track (unchanged, $ per 1M in / out):
- Gates / reviewers / judges: `anthropic/claude-sonnet-5.6` at low effort, $2 / $10; cheap fallback `openai/gpt-6.1-terra`, $1 / $5; high-stakes checks `anthropic/claude-opus-5.6`, $4 / $20. Sonnet catches most bugs even at low effort; Terra gives a second opinion from another model family at half the price.
- Factory / orchestrator / coder: planning on `anthropic/claude-opus-5.6`, coding on `anthropic/claude-sonnet-5.6`; cheap fallback `google/gemini-helium`, $1.50 / $7.50.
- Cheap tier: `mistralai/mistral-5-flash`, $0.084 / $0.24; fallbacks `mistralai/mistral-5-nano`, $0.042 / $0.12, for formatting and triage, or `anthropic/claude-haiku-5.5`, $0.10 / $0.50. Mistral 5 Flash is still the cheapest capable default for summaries; its lowest price comes from Mistral's discounted contributor endpoint.
- CI/CD & GitHub Actions: `anthropic/claude-sonnet-5.6` at low effort for PR review and autofix; diff summaries and flaky-test logs `mistralai/mistral-5-flash`; nightly sweeps `google/gemini-helium:batch`, $0.75 / $3.75.

Settings for a coding-agent harness:
- Quantization: don't apply `quantizations: ["fp8","bf16","fp16"]` globally. The endpoints for Claude 5.6, Gemini Helium, GPT-6.1 Terra and Mistral 5 report `unknown`, so that filter would block them.
- Privacy: use `data_collection: "deny"` and `zdr: true` per route, not globally. Opus 5.6 still has no ZDR endpoint. Sonnet 5.6 has ZDR only through Google and Amazon Bedrock, so don't also pin it to `order: ["anthropic"]`. Self-serve accounts also allow Safety Retention by default, which lets providers keep some data for abuse monitoring.
- Routing: keep `require_parameters: true` for tool calls. Optionally use `sort: "price"` for CI and `"throughput"` for interactive coding, and block flaky endpoints with `ignore`.
- Prompt cache: keep a stable `session_id` per agent session, and check `usage.cached_tokens` for cache hits.
- Fallbacks: keep `models: ["anthropic/claude-sonnet-5.6", "google/gemini-helium", "openai/gpt-6.1-terra"]`.
- Spend caps and BYOK: no change. Keep separate workspace keys with credit limits, and include BYOK spending in those limits.

Previous weekly review: METH-430 (Dec 22). Related: METH-440 (Verified ZDR as a new term). A related practice is to set an OpenRouter price ceiling and check parameters for each role.

## Source notes

### Conclusion as of Dec 29, 2026

- Continue using the previous week's model selection in a coding-agent harness, since those models' prices on OpenRouter have not changed.
- One inexpensive model deserves a trial. Above all, avoid enabling privacy or quantization filters across all requests.

### Changes since the previous week

- **`subquadratic/subq-savant-1.5`** (Dec 21): priced at $0.05 per 1M input tokens and $0.25 per 1M output tokens, and able to read up to 4M tokens. Its list price is $0.10 / $0.50. The current Artificial Analysis coding agent score shown on OpenRouter is 51, compared with 47 for Mistral 5 Flash.
  - Subquadratic is headquartered in the United States.
  - Trial it with non-sensitive code for answering questions about a codebase and triaging long logs.
  - Subquadratic is the only provider serving this model, and the model does not appear on OpenRouter's zero-data-retention list. Output tokens remain slightly cheaper with Mistral 5 Flash, at $0.24.
- **Verified ZDR** (Dec 21): restricts requests to providers that apply stricter checks on data retention. Qualifying providers include Google Vertex, Amazon Bedrock, and OpenAI. This setting is optional; confirm that your models continue to function before enabling a Verified ZDR-only requirement in the privacy settings.
- **`:tee`**: sends requests exclusively to endpoints isolated by hardware. It is intended mainly for open-weight models and is unnecessary for the current selection.
- **`anthropic/claude-haiku-5.5`**: its price rises from $0.10 / $0.50 to $0.50 / $2.50 at 100k prompt tokens, so avoid using Haiku for work involving long contexts.

### Routing by type of task

Prices below are in dollars per 1M input / output tokens. The routing is unchanged.

| Track | Recommended models | Rationale |
|---|---|---|
| Gates / reviewers / judges | `anthropic/claude-sonnet-5.6` at low effort ($2 / $10); cheap fallback `openai/gpt-6.1-terra` ($1 / $5); high-stakes checks `anthropic/claude-opus-5.6` ($4 / $20) | Sonnet detects most bugs even at low effort. Terra supplies an independent opinion from a different model family for half the price. |
| Factory / orchestrator / coder | Planning with `anthropic/claude-opus-5.6` ($4 / $20); coding with `anthropic/claude-sonnet-5.6` ($2 / $10); cheap fallback `google/gemini-helium` ($1.50 / $7.50) | Opus is better at planning, while Sonnet handles routine coding for half the token cost. |
| Cheap tier | `mistralai/mistral-5-flash` ($0.084 / $0.24); fallbacks `mistralai/mistral-5-nano` ($0.042 / $0.12) for formatting and triage, or `anthropic/claude-haiku-5.5` ($0.10 / $0.50) | Mistral 5 Flash remains the least expensive capable default for summaries. Its lowest price is offered by Mistral's discounted contributor endpoint. |
| CI/CD & GitHub Actions | PR review and autofix with `anthropic/claude-sonnet-5.6` at low effort ($2 / $10); diff summaries and flaky-test logs with `mistralai/mistral-5-flash` ($0.084 / $0.24); nightly sweeps with `google/gemini-helium:batch` ($0.75 / $3.75) | More expensive reviews are reserved for changes to code, while tasks involving only text use cheap models. |

### OpenRouter settings

- **Quantization:** Do not set `quantizations: ["fp8","bf16","fp16"]` for all requests. Endpoints serving Claude 5.6, Gemini Helium, GPT-6.1 Terra, and Mistral 5 list their quantization as `unknown`, and this filter would exclude them.
- **Privacy:** Apply `data_collection: "deny"` and `zdr: true` to individual routes rather than globally.
  - Opus 5.6 continues to have no ZDR endpoint.
  - Sonnet 5.6 offers ZDR only via Google and Amazon Bedrock, so do not combine ZDR with pinning it to `order: ["anthropic"]`.
  - Self-serve accounts also enable Safety Retention by default, allowing providers to retain certain data for detecting abuse.
- **Routing:** Continue using `require_parameters: true` when making tool calls. Optionally, set `sort: "price"` for CI and `sort: "throughput"` for interactive coding, and exclude unreliable endpoints with `ignore`.
- **Prompt cache:** Use a consistent `session_id` throughout each agent session, and inspect `usage.cached_tokens` to verify cache hits.
- **Fallbacks:** Continue using `models: ["anthropic/claude-sonnet-5.6", "google/gemini-helium", "openai/gpt-6.1-terra"]`.
- **Spend caps and BYOK:** No changes. Continue to use separate workspace keys that have credit limits, and count bring-your-own-key spending toward those limits.

## Sources

- [SubQ Savant 1.5](https://subq.ai/subq-savant-1-5)
- [OpenRouter ZDR endpoints](https://openrouter.ai/api/v1/endpoints/zdr)
- [OpenRouter Verified ZDR](https://openrouter.ai/blog/announcements/verified-zdr/)
- [OpenRouter ZDR docs](https://openrouter.ai/docs/guides/features/zdr)
- [OpenRouter provider routing docs](https://openrouter.ai/docs/guides/routing/provider-selection)
