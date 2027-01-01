# PIPE-075: Pipeline: permissions/ACL — separate whether a memory may be used from whether it is loaded

## Summary

Today's permissions angle, from the Dec 30 review: store two separate values for each memory: whether it may be used, and whether it's loaded for the current task. You can then unload old memories and bring them back later without approving them again. The accuracy gains were small in SQCAD.

## Details

From a Dec 30 review (Practice of the day: permissions) (stage: permissions/ACL, after indexing yesterday; next: retrieval & reranking). Repo: Topps-2025/SQCAD (MIT). Related: METH-477 (a memory is not a permission).

## Source notes

### Practice

- Audience: architects and developers.
- Keep two independent properties for every memory entry:
  - Whether the memory is permitted to be used.
  - Whether the memory is currently loaded for the task at hand.
- With this distinction, older memories can be unloaded and restored later without requiring another approval.

### Limitation

- The improvement in accuracy reported by SQCAD (arXiv, Dec 24) was small.
- The SQCAD code is available under the MIT license.

## Sources

- [SQCAD (arXiv, Dec 24)](https://arxiv.org/abs/2612.40302)
- [SQCAD repo (MIT)](https://github.com/Topps-2025/SQCAD)
