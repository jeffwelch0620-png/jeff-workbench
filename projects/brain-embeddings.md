Last updated 2026-12-08 by Grok Bot

## Goal

Replace the Brain's Supabase `gte-small` (384-dim) embeddings with Voyage `voyage-context-4` at 1024 dimensions. Status: task ready, not started. The work belongs in `jeffwelch0620-png/jmax-knowledge`.

## Decided

- Model: `voyage-context-4` at 1024 dims, with `voyage-4` as the fallback if the contextualized request shape is too much for this pass.
- No reranker yet.
- Hybrid search stays, using Reciprocal Rank Fusion (RRF) over full-text and vector ranks.
- New `embedding_v2` column; the old column stays for a week as rollback.
- Evaluate on 10–15 real questions before cutover.

This is a working plan, not an approved Brain decision.

## Open questions

- Who owns the Voyage account.
- Whether to embed sensitive items.
- `voyage-context-4` vs `voyage-4` if Jeff wants to override the default (`voyage-context-4`).

## Next step

Jeff answers the open questions. Until then the task is written and not started. Do not approve it in the Brain or treat it as current truth.

## Links

- Brain item `plan-switch-brain-indexing-to-voyage-voyage-context-4-not-started` (v2, not approved)
- [Task](brain-embeddings/task.md)
- Repo for the work: https://github.com/jeffwelch0620-png/jmax-knowledge
