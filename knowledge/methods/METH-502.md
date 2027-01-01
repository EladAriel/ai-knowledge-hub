# METH-502: Privasis Enterprise: same document, different reader

## Summary

Problem: one reader may need a fact that another shouldn't see. Models asked to remove sensitive parts often cut useful information or leave secrets in. Numbers: a small trained model did better than larger models, but when it had to work out the sharing rules itself, it still leaked protected information in 84.1% of requests. Limits: synthetic company documents. No code link found. Why it matters: don't rely on an LLM to remove secrets after retrieval. Next: decide who can see each sensitive field, and filter those fields before the content reaches the model.

## Details

From a Dec 30 review (product, architects). Related: PIPE-021 (permissions for derived knowledge and agent identity).

## Source notes

### Problem and findings

- Audience: product teams and architects.
- **Problem:** Different readers of the same document may have different access needs: one reader may require a fact that another reader should not be allowed to see.
- When models are instructed to delete sensitive content, they frequently remove useful information or fail to remove secrets.
- A small trained model outperformed larger models. However, when that model had to infer the sharing rules by itself, it still disclosed protected information in 84.1% of requests.

### Limitations and next step

- The evaluation used synthetic company documents.
- No link to code was found.
- **Relevance:** An LLM should not be relied upon to strip secrets from content after it has been retrieved.
- **Next step:** Determine which users are permitted to see each sensitive field, and remove those fields before passing the content to the model.

## Sources

- [Privasis Enterprise paper (arXiv, Dec 29)](https://arxiv.org/abs/2612.45799)
