# Task: Switch Brain meaning-search from gte-small to Voyage voyage-context-4

**Repo:** `jeffwelch0620-png/jmax-knowledge` (work in this repo; do not change other JMax repos).
**Status:** Ready to implement after Jeff confirms the open decisions below. Do not approve, validate, or export this as current truth.
**Related Brain item:** slug `plan-switch-brain-indexing-to-voyage-voyage-context-4-not-started` (plan, area `apps`, store ALL). First written 2026-11-26 as "not started." Updated 2026-12-01 with the Grok Bot recommendation and this task. Do not create a second plan with a new slug.
**Quiet window:** Deploy with the four pending connector fixes in `pending-connector-fixes-from-data-flow-review-1-run-during-quiet-time` only when Jeff says the connectors are quiet. Deploying replaces the live connector.

---

## Goal

Replace the Brain's in-function `gte-small` (384-dim) embeddings with Voyage `voyage-context-4` at 1024 dimensions, called over HTTP from the Edge Function / a one-off backfill script. Keep keyword search working the whole time. Dual-run the new column until Jeff signs off on a side-by-side eval of 10–15 real questions, then cut over, keep the old column for one week as rollback, and only then drop `gte-small`.

Do **not** add a reranker in this task. Do **not** start Drive-file or warehouse indexing in this task. This is Phase 0 of a later RAG path: better embeddings and hybrid search on the Brain chunks we already have.

---

## Decision (Jeff, 2026-12-01)

- **Model:** `voyage-context-4` at **1024** dimensions, `float` (default). Document chunks use `input_type=document`; queries use `input_type=query` on the **same** model. Do not mix context-4 vectors with the Voyage 4-series vectors; they are not documented as compatible.
- **Fallback if the contextualized request shape is too much for this pass:** `voyage-4` at 1024, same account and secret, standard `/v1/embeddings` endpoint. `voyage-4` sits in a shared embedding space with `voyage-4-large`, `voyage-4-lite`, and open-weight `voyage-4-nano`, which would let a later upgrade skip a full re-embed of that family. Switching from context-4 to `voyage-4` (or the other way) **does** mean a re-embed.
- **No reranker yet.** Add `rerank-3` / `rerank-3-lite` later only if the evals show the right chunk retrieved but ranked low, or after the corpus (including Drive docs) grows large. A reranker does not require re-embedding.
- **Hybrid search stays,** and should get better: keep Postgres full-text (`tsvector` / `ts_rank`) and add Reciprocal Rank Fusion (RRF) over the full-text and vector ranks, instead of the current "add the two scores" mix. Re-tune or drop the hard cosine-distance cutoff of `0.25` (that number was chosen for `gte-small`).

---

## Current state (verified in this repo and the live schema notes)

### What runs today

- **Model:** Supabase built-in `gte-small`, 384 dimensions, English-only, 512-token context. It runs **inside** the Edge Function:

```ts
const embedder = new Supabase.ai.Session("gte-small");
```

  Text is sliced to 2,000 characters, then `mean_pool: true, normalize: true`.

- **Why it is failing:** the Edge Function has a roughly 2 s CPU budget. In-function `gte-small` caused failed saves, HTTP 546 errors, and about 200 background CPU kills. Saves therefore store chunks **without** embeddings; a once-a-minute `pg_cron` job calls `/backfill`.
- **Chunking:** ~1,500 characters per chunk, at most 12 chunks per item (`MAX_CHUNKS`). Only the first chunk carries the title in practice (chunks are built from `title + summary + body`, but tails of long items lose context). About 45 long items have tails that are not in meaning search because of the 12-chunk cap.
- **Search is already hybrid:** `brain.search(p_query, p_embedding vector(384), …)` adds `ts_rank` to the best chunk cosine similarity. A vector hit only counts if cosine distance `< 0.25`. Keyword search still works if the embed call fails; keep that fallback.

### File paths in this repo

| Path | What it is |
| --- | --- |
| `60_schemas/brain/001_brain_core.sql` | Core schema. `brain.chunks.embedding extensions.vector(384)` with HNSW `vector_cosine_ops`. `brain.items.search` is a weighted `tsvector` (title A, summary B, body C). `brain.search` is the hybrid function (signature is 384-dim). Comment at the top: "Embedding model: Supabase built-in gte-small (384 dims), approved by Jeff." |
| `60_schemas/brain/005_embedding_backfill_job.sql` | `pg_cron` + `pg_net` job `brain-embedding-backfill` (`* * * * *`). Calls `https://syjcxvjbrchqrllatiwr.supabase.co/functions/v1/brain-mcp/backfill` with Vault secret `brain_backfill_key`. `public.brain_backfill_next` / `public.brain_backfill_store` fill `embedding` when it is null (limit 6, max 20). |
| `brain/connector/supabase/functions/brain-mcp/index.ts` | Connector. `MAX_CHUNKS = 12`, `CHUNK_CHARS = 1500`, `Supabase.ai.Session("gte-small")`, `embed()`, `chunks()`, `backfillEmbeddings()`, `/backfill` handler, search RPC that passes `p_embedding`. Inline `backfillEmbeddings` on light POSTs is one of the pending quiet-window fixes; do not rely on it for the new model. |
| `40_inference/2026-11-23_ALL_ops_brain-schema_v1.md` | Schema proposal / inference note. |

### Volume (estimate, not a live count)

The 2026-11-26 plan estimated ~1,100 pieces and ~450k tokens. The Brain has grown since. Plan the backfill for **3,000–5,000 chunks** and a safe ceiling of **~5M tokens**. At list price that is well under a dollar; inside Voyage's 200M free-token allotment it should be $0. Confirm live counts with a read-only SQL query before the backfill (`count(*)` of `brain.chunks`, and how many have `embedding is null`).

### Related Brain items (read, do not duplicate)

- This chain: `plan-switch-brain-indexing-to-voyage-voyage-context-4-not-started`
- `proposal-rag-retrieval-layer-add-on-not-accepted-direction` — later RAG direction, not accepted; this task is only the Brain-index upgrade
- `pending-connector-fixes-from-data-flow-review-1-run-during-quiet-time`
- `jmax-documents-warehouse-jmax-owned-google-shared-drive-server-mirror-and-vector` — out of scope for this task

---

## Prerequisites (Jeff, before code is deployed)

1. **Company-owned Voyage account** (Voyage is a MongoDB company; a MongoDB Atlas account plus an AI Model API key is the path described in the Nov 26 plan). Not a personal login.
2. **Opt out of training and retention.** Voyage lets an org admin turn on zero-day retention / opt out of using API data for training. This requires a payment method on file and an Admin user. Do this **before** any Brain text is sent. Dashboard: Organization → Terms of Service. Docs: https://docs.voyageai.com/docs/faq
3. **Add the key as a Supabase Edge Function secret** named `VOYAGE_API_KEY`. The implementer must never handle, print, or commit the key. Jeff (or whoever owns the account) sets the secret in the Supabase dashboard.
4. **Open decisions below should be answered** (account owner, whether `sensitive=true` items are embedded, context-4 vs `voyage-4` if Jeff wants to override the default). If they are still open, stop after the schema + script are written and wait.

Use the **standard** Voyage API, not the Batch API, so the 200M free tokens apply. Batch is 33% off list but free tokens do not apply to it.

---

## Out of scope

- Do not touch other repos.
- Do not call Brain `approve`, `hand_over`, or save items as validated.
- Do not drop `brain.chunks.embedding` (the 384-dim column) or delete `gte-small` code until the one-week rollback window has passed **and** Jeff says to clean up.
- Do not index Google Drive / warehouse files, app data, or add `docs.chunks`.
- Do not add a Voyage reranker endpoint in this pass.
- Do not embed or quote sensitive pay, labor, or roster content in commit messages, PR text, logs, or eval write-ups. If a test question would require that, skip it or use a non-sensitive stand-in.

---

## Step-by-step work

### A. Confirm prerequisites and live counts

- Confirm `VOYAGE_API_KEY` is present as an Edge Function secret (existence only; do not read the value into logs).
- Read-only: count `brain.chunks`, how many lack `embedding`, and approximate token volume if a tokenizer is available.
- Confirm Jeff's answers to the open decisions. If "do not embed sensitive items" is yes, the backfill and the save path must skip those rows (keyword search still covers them).

### B. Schema (new migration; do not rewrite 001 in place)

Add a new numbered migration under `60_schemas/brain/` (next unused number after the existing files). It should:

- Add `embedding_v2 extensions.vector(1024)` and `embedding_model text` on `brain.chunks`. Leave `embedding vector(384)` in place.
- **Do not** create the HNSW index on `embedding_v2` until after the bulk backfill (or create it `CONCURRENTLY` after a substantial fill). Empty or half-filled HNSW indexes are a waste and can slow writes.
- Add `brain.search_v2` (or an equivalent new function name) that takes `p_embedding extensions.vector(1024)`. Keep `brain.search` unchanged so the live connector can roll back.
- Add `public.brain_backfill_next_v2` and `public.brain_backfill_store_v2`, same key check as the existing pair (`brain._backfill_key_ok` / Vault `brain_backfill_key`), but selecting `where embedding_v2 is null` and writing `embedding_v2` + `embedding_model`. Reuse the existing backfill key; do not invent a second secret.
- Grant/revoke the same as the existing backfill functions (execute for `anon` / `authenticated` on the `public` wrappers; no open grants on the `brain` schema).

`search_v2` ranking:

- Run full-text and vector retrieval separately, then merge with **Reciprocal Rank Fusion** (a typical constant is `k = 60`: `score = 1/(k + rank_fts) + 1/(k + rank_vec)`). Do not keep the current "add `ts_rank` to cosine similarity" mix.
- Re-tune the `0.25` cosine-distance cutoff, or drop the hard cutoff and take top-k from the vector side. Document the choice in the migration comment or README.
- Keep filters (`store`, `type`, `area`, `include_history`, latest-vs-matched-version behavior) aligned with `brain.search` unless a comment explains a deliberate change.
- For filtered vector search (store, sensitive), consider `SET hnsw.iterative_scan` so HNSW does not under-recall after `WHERE` filters. pgvector HNSW supports `vector` up to 2000 dimensions, so 1024 as `vector(1024)` is fine; do not use `halfvec` for this size.

### C. One-off backfill script (bulk fill, not the connector)

- Add a script under `tools/` (for example `tools/backfill_voyage_embeddings.py` or `.ts`) that:
  - Reads chunks that still have `embedding_v2 is null` (and honors the sensitive skip if Jeff said so).
  - Groups chunks **by item** and calls Voyage `POST https://api.voyageai.com/v1/contextualizedembeddings` with each item as one inner list of chunk texts, `model=voyage-context-4`, `input_type=document`, `output_dimension=1024`. Prepend the item title to chunk 0 if it is not already there.
  - If Jeff chose the fallback `voyage-4`, use `POST https://api.voyageai.com/v1/embeddings` instead, `input_type=document`, same dimension, still prepend the title to each chunk (or at least chunk 0).
  - Respect Voyage request limits: at most 1,000 inputs and 120K tokens per request for context-4 (and 16K chunks). Batch accordingly. Retry 429s with backoff.
  - Writes through `brain_backfill_store_v2` or an equivalent service-role path that only fills null `embedding_v2` rows (idempotent; safe to re-run).
  - Reads the API key from the environment (`VOYAGE_API_KEY`). Never log the key or raw sensitive item bodies.
- Run this **once** for the existing corpus. Expect minutes, not hours, at current scale. Do **not** use Voyage Batch API for the pilot (free tokens would not apply).
- The existing once-a-minute cron can later call a v2 `/backfill` path for new saves; the one-off script is for the historical fill so we are not waiting on 6 chunks per minute.

### D. Connector changes (brain-mcp)

- Stop embedding with `Supabase.ai.Session("gte-small")` on the **new** path. New indexing and query embeddings call Voyage over HTTP using `VOYAGE_API_KEY`.
- **Saves must not index inline** (this is also pending fix #1 / #2). New chunks are stored with `embedding_v2` null; the cron v2 job or a short `/backfill` handler fills them within a minute. Similar-item checks on save should stay keyword-only if that pending fix is in the same deploy.
- Search: embed the query with the same model as documents, `input_type=query`, and call `search_v2`. If the Voyage call fails, fall back to keyword-only search (same as today).
- Add or extend `/backfill` (or `/backfill-v2`) to fill `embedding_v2` using the v2 SQL functions, small batches, so we stay inside the Edge CPU/time budget. Waiting on an external HTTP call should be much cheaper than running `gte-small` in-process; still keep batches small and test with a handful of chunks first.
- Keep the old `embed()` / 384 path compiling and callable until cleanup, so rollback is a search-function switch, not a revert of the whole function.
- Lift `MAX_CHUNKS` only **after** cutover is accepted (the 12-piece cap existed because of inline `gte-small`). Then re-chunk the ~45 long items whose tails are missing. That re-chunk can be a follow-up in the same quiet window if time allows; it is not a blocker for the first cutover.
- Update `brain/connector/README.md` and any schema comments that still say "gte-small / 384 only."

### E. Eval set (do this before switching search)

Compare old (`brain.search` + `gte-small`) and new (`search_v2` + Voyage) on **10–15 real questions**. Judge them with Jeff (or write a short scored table for him). Suggested questions, drawn from the Nov 26 plan and known Brain topics:

1. Fryer oil protocol (Bert's / Rudd's)
2. Philly sub
3. Rudd's Cuban portion
4. Prep windows (Rudd's bulk prep window, or a similar current prep note)
5. Pizza sauce (there are conflicting drafts: sugar amounts and a PAP tag issue — retrieval should surface both, not invent a winner)
6. Southwestern egg rolls (Bert's)
7. Mac sauce (Rudd's; there is a known duplicate-slug situation)
8. Premier Ribeye portion (Bert's)
9. Who can approve a Brain rule, or how validation / export works
10. Station vs employee permissions / scheduling a station (if present)
11. Documents warehouse / where invoices and contracts live
12. Brain's own Supabase project decision
13. Suggested order quantity is a reference only (purchasing rule)
14. Grill cook role breakdown
15. One recent prep-run note (e.g. a current "what was made / manifests issued" item)

For each question, record: top hits on old vs new, whether the expected item is in the top 3 / top 10, and a short pass/fail. Do not paste sensitive bodies into the write-up. Do not switch search to v2 if the new index clearly loses on the questions that matter.

### F. Cutover

- In a quiet window (with the pending connector fixes if Jeff is running them together), deploy the connector so search uses `search_v2`.
- Keyword search never turns off.
- Keep `embedding` (384) and the old `brain.search` in place.
- Watch a save, a search, and a reconnect, plus the v2 backfill for a newly saved item.

### G. One-week rollback window

- Rollback = point search back at `brain.search` + `gte-small` query embeddings. The old column is the rollback.
- After about a week of good results, **and only with Jeff's go-ahead**, drop `embedding` / the old HNSW index / `gte-small` code, and update README and schema comments. Optionally then lift `MAX_CHUNKS` and re-chunk long items if that was not done at cutover.

---

## Acceptance criteria

- [ ] New 1024-dim column and `search_v2` exist; the 384-dim column and `brain.search` still exist and work.
- [ ] Existing chunks (except any Jeff excluded as sensitive) have `embedding_v2` filled with `voyage-context-4` (or `voyage-4` if that fallback was chosen). `embedding_model` is set.
- [ ] New saves get `embedding_v2` within about a minute via the backfill job, and saves do not embed inline in the request path.
- [ ] Search uses Voyage query embeddings + `search_v2` (RRF hybrid). If Voyage is down, keyword search still works.
- [ ] Eval table for 10–15 named questions is written (in the PR or a note), and Jeff has agreed the new results are at least as good as the old ones on the questions that matter.
- [ ] No API keys, no sensitive item bodies, and no pay/labor/roster content in the repo, logs, or eval write-up.
- [ ] Training/retention opt-out was confirmed before the first production embed.
- [ ] After cutover, rollback to the old column is still possible for a week.
- [ ] Cleanup (drop old column and `gte-small` code) is a separate, later step after Jeff says so.

---

## Risks and tradeoffs

- **Vendor lock-in:** switching models later means re-embedding. At Brain scale that is minutes and cents; the cost grows if a large Drive corpus is added later. Mitigate by storing raw chunk text (already stored) and `embedding_model` on every row.
- **Sensitive text leaves the project:** embeddings send chunk text to Voyage. Opt out of training/retention first. Prefer skipping `sensitive=true` items unless Jeff explicitly says to include them.
- **Eval is the real quality check.** Vendor NDCG numbers are not a substitute. Pizza-sauce conflicts and duplicate recipes are good tests that retrieval surfaces the right *set* of items.
- **Cutoff and ranking:** leaving the `0.25` `gte-small` cutoff on a 1024-dim Voyage index can hide good hits or let bad ones through. RRF + a documented top-k is the safer default.
- **Latency:** every meaning-search adds one Voyage round trip. Keep the keyword fallback. I did not have a published p50 latency number; measure it on the eval queries.
- **Edge CPU:** the current failures are from running `gte-small` in-process. An outbound Voyage fetch should not cost the same CPU, but this is unproven here — test a small backfill batch before a full deploy.
- **Free-token / billing:** first 200M tokens of current Voyage 4 / context-4 models are free per account; after that `voyage-context-4` is $0.12 per 1M tokens (`voyage-4` is $0.06). Estimated one-time fill is well under 5M tokens; monthly incremental use at Brain scale is a few million tokens. Use the standard API so free tokens count. The Voyage account should be company-owned.
- **pgvector:** 1024 fits in `vector` HNSW (limit 2000). No need for `halfvec`.

---

## Open decisions for Jeff

Answer these before the first production embed (or the implementer should stop after writing schema + script):

1. **Who owns the Voyage / MongoDB Atlas account and API key?** It should be company-owned, not a personal login.
2. **Should `sensitive=true` items be embedded at all?** Recommendation: no — leave them keyword-only until there is a clear need and the opt-out is confirmed.
3. **Stay with `voyage-context-4`, or use `voyage-4` for a simpler first pass?** Recommendation: `voyage-context-4` at 1024. Use `voyage-4` only if the contextualized request shape is blocking the cutover.

---

## Suggested implementation order for a Claude Code session

1. Read the files in "Current state" and the two related Brain slugs above (read-only on the Brain: `search` / `get` only unless Jeff has already approved a write for a status note).
2. Draft the new SQL migration and the one-off backfill script locally. Do not apply the migration until Jeff has set `VOYAGE_API_KEY` and answered the open decisions.
3. Apply the migration in a quiet moment. Run the one-off backfill. Build the eval table.
4. Wire `search_v2` and the v2 backfill into the connector behind a clear switch (or deploy search to v2 only after the eval is accepted).
5. Cut over in the quiet window. Leave cleanup for a week later.

Keyword search must keep working in every step, so the Brain is never down for meaning-search work.

---

## Sources (pricing and specs checked 2026-12-01)

- Voyage pricing: https://docs.voyageai.com/docs/pricing
- Voyage text embeddings: https://docs.voyageai.com/docs/embeddings
- Voyage contextualized chunk embeddings (context-4): https://docs.voyageai.com/docs/contextualized-chunk-embeddings
- Voyage rate limits: https://docs.voyageai.com/docs/rate-limits
- Voyage FAQ (data retention / training opt-out): https://docs.voyageai.com/docs/faq
- Voyage 4 model family: https://blog.voyageai.com/2026/01/15/voyage-4/
- voyage-context-4 announcement: https://blog.voyageai.com/2026/06/29/voyage-context-4/
- OpenAI pricing (runner-up ecosystem / comparison): https://platform.openai.com/docs/pricing
- pgvector dimensions and HNSW: https://github.com/pgvector/pgvector
- Supabase automatic embeddings pattern: https://supabase.com/docs/guides/ai/automatic-embeddings
- Supabase Edge Function AI models (`gte-small`): https://supabase.com/docs/guides/functions/ai-models

Task file written 2026-12-01 (America/New_York) from the Grok Bot embedding recommendation. Implement in `jmax-knowledge`; do not treat this file as already applied in the repo.
