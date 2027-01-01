# METH-496: New terms (Dec 29, methods): TriggerDSL, removing tool results from cache, SkillMonitor, reliability of "done"

## Summary

Terms from the Dec 29 review. TriggerDSL: an agent that waits for an event instead of running all the time. Removing tool results from cache: deletes from the server cache results the agent has already acted on; recomputation starts up to 12.7 times faster. SkillMonitor: a small model decides at each step whether to add a skill to the agent; relative improvement of 9.4% or 3.1%, depending on the model. Reliability of "done": agents declare success after almost every attempt; the review notes it is similar to ProgramBench Pro from Dec 27 (EVAL-086).

## Details

From the new names and terms section of a Dec 29 review. Excluded from that review: the continued Anthropic drama and an opinion article without data, and X threads that repeated Goodhart Mirage and FreeHand. The reliability of "done" is also addressed by existing coding-agent harness gates.

## Source notes

### New names and terms

- **TriggerDSL:** An agent waits for an event rather than running continuously.
- **Removing tool results from cache:** Tool results that the agent has already acted upon are deleted from the server's cache. Recomputation begins up to 12.7 times faster.
- **SkillMonitor:** At each step, a small model decides whether to provide the agent with an additional skill. The relative improvement was 9.4% or 3.1%, depending on the model.
- **Reliability of "done":** Agents claim success after nearly every attempt. This is similar to ProgramBench Pro, covered on Dec 27.

### Topics that were left out

- Continued controversy involving Anthropic, for the third consecutive day, and an opinion article containing no data.
- Threads on X that repeated previously covered topics, Goodhart Mirage and FreeHand.

## Sources

- [TriggerDSL](https://arxiv.org/abs/2612.45175)
- [Removing tool results from cache](https://arxiv.org/abs/2612.44916)
- [SkillMonitor](https://arxiv.org/abs/2612.44826)
- [Reliability of "done"](https://arxiv.org/abs/2612.44815)
