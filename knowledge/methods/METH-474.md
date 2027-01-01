# METH-474: Cursor: harness changes cut 7% of token cost

## Summary

What it is: less fixed context on every turn, and a more stable prefix. Why it saves: about 66% of the system prompt was cut; rarely used tools load only when needed, which cut the tokens of tool descriptions in the fixed context by 60%; changing content moved past the cache boundary, as part of changes that cut cold cache misses by 20%; a line number only on every tenth line cut cache-read tokens by 1.6%. Per Cursor, agent quality wasn't hurt. Strength: company report (production A/B, no raw data). For a coding-agent harness: keep only read, search, edit and shell fixed. Date, environment and task details move to the user message, not the system prompt.

## Details

From a Dec 27 review.

## Source notes

### What changed

- Cursor reduced the fixed context sent on every turn and made the prompt prefix more stable.

### Specific changes and savings

- Approximately 66% of the system prompt was removed.
- Infrequently used tools are loaded only when they are needed. This reduced the tokens used by tool descriptions in the fixed context by 60%.
- Content that changes was moved beyond the cache boundary. This was one of several changes that reduced cold cache misses by 20%.
- Showing a line number only on every tenth line reduced cache-read tokens by 1.6%.
- According to Cursor, agent quality did not suffer.

### Evidence and application

- Evidence: a company report on a production A/B test, without raw data.
- **For a coding-agent harness:** Keep only read, search, edit, and shell as fixed tools. Put the date, environment, and task details in the user message instead of the system prompt.

## Sources

- [Cursor: improved token efficiency](https://cursor.com/blog/improved-token-efficiency)
