# [Pitfall] Trie incremental iterator seek skips intermediate leaves

**Trigger condition**: `TrieNodeIter::try_next()` in `crates/trie/trie/src/node_iter.rs` when the trie walker advances to a stored branch node that is deeper than the seek prefix (e.g. there is an inserted hashed leaf between the prefix and the stored branch).

**Root cause**: Using `starts_with(&seek_prefix)` to decide whether to skip the hashed-cursor seek is too broad. A stored branch at a key that merely *contains* the seek prefix as a prefix can still have unvisited hashed entries before it.

**Symptom**: Incremental state root diverges from a full rebuild. EVM execution is correct; the error occurs in the commitment layer. Reproducible with the regression test `inserted_leaf_before_deeper_stored_branch_is_included`.

**Fix**: Change the condition to `key == &seek_prefix` (exact match). Only skip the seek when the walker is positioned at exactly the seek prefix node. Backport from upstream paradigmxyz/reth#28264.

**References**:
- https://github.com/paradigmxyz/reth/pull/28264
- XLOP-1245
