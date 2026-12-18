# PIPE-058: Pipeline: permissions/ACL — every step that prepares what the model sees checks permissions

## Summary

The permissions/ACL angle (Dec 12): every step that prepares what the model sees should check permissions. That includes memory writes, merges and summaries, not just search. When the user changes, don't carry the earlier user's history or cache into the new answer.

## Details

A related paper found agents can refuse a request and still leak protected details from earlier chats: Authorization Is Not Enforcement (arXiv 2612.15113). That paper is also the Refusal-Leak Paradox term in METH-336.

This differs from earlier permissions angles (PIPE-012, PIPE-021, PIPE-030, PIPE-039, PIPE-049), which were about fail-closed checks, derived knowledge, filtering before the model, side paths, or acting on behalf of a user. The two-user write test is EVAL-067. The arXiv note: nothing new after Dec 10 because of the weekend; the items are from Dec 7–11 and weren't covered in earlier notes.

## Sources

- [Authorization Is Not Enforcement](https://arxiv.org/abs/2612.15113)
