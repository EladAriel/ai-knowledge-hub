# METH-459: Remnant: "delete" may not really forget

## Summary

Problem: you delete a user's city, but "I live near [famous landmark]" stays in memory. Numbers: when one leftover clue pointed to the city, a reader asked to guess recovered the deleted city in 98.5% of requests. That held even after every copy and summary based on the deleted entry was removed. Limits: the users are fictional, it used one 27B model, and the clues were built to almost give the city away. No code is linked. Next: on delete, show the user related memories and let them choose what else goes.

## Details

From a Dec 25 review (product, architects). The review says Dec 16 covered clearing copies and derived items; this paper shows that unrelated leftover clues can still reveal the fact. Related: METH-324 (deleted docs keep living in agent memory), METH-337 (MemCtrl), PIPE-062 and EVAL-071 (forget, then probe).

## Source notes

### Problem

- Audience: product teams and architects.
- Deleting information from agent memory may leave behind clues. For example, a user's city is deleted, but the statement "I live near [famous landmark]" remains in memory.

### Findings

- When a single remaining clue indicated the city, a reader asked to guess it recovered the deleted city in 98.5% of requests.
- This remained true after removing every copy and every summary derived from the deleted entry.

### Limitations

- The users in the study were fictional.
- Only one 27B model was used.
- The clues were designed so that they nearly revealed the city.
- No code is linked.

### Relevance and next step

- An earlier item on Dec 16 dealt with removing copies and derived entries. This paper demonstrates that leftover clues, otherwise unrelated, can still expose the deleted fact.
- **Next step:** When a user deletes something, show them related memories and allow them to decide what else to remove.

## Sources

- [Remnant: deletion residue in agent memory (arXiv, Dec 24)](https://arxiv.org/abs/2612.41075)
