# METH-355: Split work by code clusters and give shared "hub" files to one owner

## Summary

Splitting work by file or by feature still makes agents wait on each other, and conflict warnings arrive after the wasted edit. Fix: before the agents start, list each agent's scope. Keep widely used files (shared schemas, constants, error types, top-level entry points) with one integration owner who works last. Split the rest by code that depends on itself. Why: Co-Coder used this approach and beat a plain sequential agent, file-based splitting and Claude Code Agent Teams. It raised pass rates by up to 14%, ran up to 2.1x faster and cut cost by up to 35%, with the biggest gains on tightly linked projects. Agent Teams was fastest but scored below a single sequential agent on quality (preprint, 28 tasks). In NP-Bench, planning scopes up front took clean merges from 1 of 9 scenarios to 9 of 9 and cut conflicts from 13 to 0. Reacting with warnings during the run did not help (preprint, small benchmark). Tomorrow: in the planner's brief, require a "Scopes" table (agent, folders it owns, hub files: read-only) before any worker starts.

## Details

Reported Dec 11 (managing multiple agents). Related: METH-254 (one writer per module).

## Sources

- [Co-Coder (arXiv 2606.00953)](https://arxiv.org/abs/2606.00953)
- [NP-Bench scopes (arXiv 2610.07261)](https://arxiv.org/abs/2610.07261)
