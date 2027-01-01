# METH-487: New terms (Dec 28, methods): SkillWeave, perm-rl / DojoGrant, Authorization-Preserving Context, deletion residue

## Summary

Terms from the Dec 28 review. SkillWeave: learns a library of skills, facts, and when to trigger each skill from user feedback. perm-rl / DojoGrant: training rewarded only by the outcome treats a "correct guess" like a check; in 8 of 32 runs the agent did not check permissions consistently. Authorization-Preserving Context: attaches to each context piece its permission, scope and validity, even when it passes between agents. Deletion residue: a fact the user asked to delete can still be recovered from summaries in the agent's memory.

## Details

From the new names and terms section of a Dec 28 review. Excluded from that review: the Anthropic drama (a "trojan" in Claude Desktop that is actually fraud detection), hype around the Superintelligence-1 repo, and skills lists from GitHub trending. Deletion residue is the same paper as METH-459 (Remnant: "delete" may not really forget).

## Source notes

### New names and terms

- **SkillWeave:** Uses user feedback to learn a library of skills, a set of facts, and the conditions under which each skill should be activated.
- **perm-rl / DojoGrant:** Training that rewards only the final outcome gives a "correct guess" the same credit as an actual check. In 8 out of 32 runs, the agent failed to check permissions consistently.
- **Authorization-Preserving Context:** Attaches permissions, scope, and validity to each piece of context, preserving them even when the context is transferred between agents.
- **Deletion residue:** A fact that the user requested to delete can still be reconstructed from summaries stored in the agent's memory.

### Topics that were left out

- The controversy involving Anthropic, concerning an alleged "trojan" in Claude Desktop that is actually fraud detection.
- Hype about the Superintelligence-1 repository.
- Skill lists from GitHub trending.

## Sources

- [SkillWeave](https://github.com/bebr2/SkillWeave)
- [perm-rl / DojoGrant](https://arxiv.org/abs/2612.40924)
- [Authorization-Preserving Context](https://arxiv.org/abs/2612.40743)
- [Deletion residue](https://arxiv.org/abs/2612.41075)
