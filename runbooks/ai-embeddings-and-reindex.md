# AI Embeddings and Knowledge-Base Reindex Runbook

**Status:** Living Document
**Last Updated:** 2027-01-02
**Audience:** Backend operator / on-call engineer

---

# Purpose

Configure the embedding provider, apply vector-schema changes, and rebuild the
AI knowledge base without mixing vectors from different models. The current
embedding model is `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions)
through the Hugging Face Inference Providers router.

The chat model is configured separately and is unaffected by an embedding
change.

---

# Required configuration

| Variable | Value |
|---|---|
| `LLM_EMBEDDING_PROVIDER` | `huggingface` (hosted router), `tei` (local/self-hosted Text Embeddings Inference), or `offline` (tests only) |
| `LLM_EMBEDDING_BASE_URL` | `https://router.huggingface.co/v1` |
| `LLM_EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` |
| `LLM_EMBEDDING_MODEL_API_KEY` | Hugging Face token with Inference Providers access |
| `AI_KB_DATABASE_URL` | `ai_kb_app` connection used by the API and reindex verifier |
| `AI_INGESTION_TICK_MS` | Non-zero so the in-process worker processes jobs |

Store the Hugging Face token in the deployment secret store, not in source or
image layers. The token needs permission to make Inference Providers calls and
the account needs available inference credits; without credits the router
returns HTTP 402 and the job fails honestly.

## Local alternative without hosted credits

The development compose stack includes a local Text Embeddings Inference
container serving the same MiniLM weights:

```bash
docker compose -f infrastructure/docker-compose.dev.yml up -d embeddings
```

Point the API at it (no token is needed):

```dotenv
LLM_EMBEDDING_PROVIDER=tei
LLM_EMBEDDING_BASE_URL=http://localhost:8080/v1
LLM_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
LLM_EMBEDDING_MODEL_API_KEY=
```

Hosted and local TEI produce vectors for the same model identity, so the model
can be moved between them without changing the stored identity. Production
still requires the hosted provider and an API key when `AI_REQUIRED=true`.

With `AI_REQUIRED=true`, production boot fails if the embedding key is absent
or the provider is `offline`. With `AI_REQUIRED=false`, a missing key produces
a loud startup warning and the offline adapter is used; do not use that mode
for real clinic answers.

The API records the embedding model identity on every chunk. Retrieval only
compares vectors with the current model identity, so stale or offline vectors
are ignored rather than silently mixed with MiniLM vectors.

---

# Model and dimension invariant

`ai_kb.chunks.embedding` is `vector(384)`, matching MiniLM. The database check
constraint requires the vector and `embedding_model` columns to be populated or
cleared together.

Whenever the embedding model changes—even to another 384-dimensional model—all
active documents must be reindexed. Changing to a model with a different
dimension also requires a new migration that:

1. stops API/worker writers;
2. clears embeddings and drops the vector index;
3. changes the pgvector column dimension;
4. updates the dimension constant and adapter validation in code;
5. restarts the API and reindexes every active document.

Never update only `LLM_EMBEDDING_MODEL`. A same-dimension model change leaves
old vectors excluded by the model filter until reindexing completes.

---

# First-time setup or local upgrade

1. Confirm the provider credentials and endpoint with a single 384-dimensional
   embedding request before touching the database.
2. Stop the API so the ingestion worker cannot write vectors while the schema
   changes.
3. Apply migrations with the database-owner connection:

   ```powershell
   pnpm prisma migrate deploy
   ```

4. Start the API with the configuration above and `AI_INGESTION_TICK_MS` greater
   than zero.
5. Reindex all active documents and wait for verification:

   ```powershell
   pnpm ai:reindex
   ```

The command logs in as the configured admin, triggers
`POST /admin/ai/documents/{id}/reindex` for every active document, waits for the
new ingestion jobs, and fails if a job failed or any active chunk lacks a
384-dimensional vector for the configured model. Document content and status
are not changed, so existing active duplicates are reindexed as well.

---

# Production procedure

## 1. Prepare

- Schedule a maintenance window. During reindexing, a document has no
  retrievable vectors until its job succeeds, so answers may be incomplete
  while the rebuild runs.
- Back up the database, including the `ai_kb` schema and roles:

  ```bash
  pg_dump --format=custom --file=pre-ai-reindex.dump "$DATABASE_URL"
  ```

- Verify the Hugging Face token and provider credits from a staging shell. Do
  not paste the token into logs or tickets.
- Confirm `AI_INGESTION_TICK_MS > 0` and that only workers with the new code
  will process jobs.

## 2. Stop writers

Stop or scale down every API process (including workers) that can embed
chunks. Do not apply the dimension migration while an old worker is still
running.

## 3. Apply code and migration

Deploy the API version containing the adapter and migration, but keep it
stopped. Run migrations once with a database-owner connection:

```bash
pnpm prisma migrate deploy
```

The migration clears old vectors because their model/dimension identity cannot
be trusted, changes `embedding` to `vector(384)`, and adds `embedding_model`.
Document rows and chunk text are preserved.

## 4. Start the API and reindex

Start the new API revision and confirm boot logs show the Hugging Face
embedding provider is active. Then run from a trusted operator shell:

```bash
pnpm ai:reindex
```

The script exits non-zero on API errors, failed ingestion jobs, timeout, or
incomplete vectors. Re-running it is safe: it creates new reindex jobs and
replaces chunks from the stored content.

If only a subset needs rebuilding, call the admin reindex endpoint for those
document IDs instead. Continue to verify with the SQL below.

## 5. Verify

```sql
SELECT d.title, COUNT(c.id) AS chunks,
       COUNT(*) FILTER (
         WHERE c.embedding IS NOT NULL
           AND c.embedding_model = 'sentence-transformers/all-MiniLM-L6-v2'
           AND vector_dims(c.embedding) = 384
       ) AS valid_chunks
FROM ai_kb.documents d
LEFT JOIN ai_kb.chunks c ON c.document_id = d.id
WHERE d.status = 'active'
GROUP BY d.id, d.title
ORDER BY d.title;

SELECT status, COUNT(*)
FROM ai_kb.ingestion_jobs
WHERE created_at >= now() - interval '1 hour'
GROUP BY status;
```

Every active chunk must be valid, and no recent job should remain `queued`,
`running`, or `failed`. Then send a real chat question whose answer is present
in the knowledge base and confirm a grounded response with citations. Ask an
unknown question and confirm an honest unsure response rather than a fabricated
answer.

## 6. Resume and monitor

Restore normal traffic. Monitor:

- `ai_provider_failures_total` and `AiProviderUnavailable` events;
- failed ingestion jobs;
- active chunks with `embedding IS NULL`, a different `embedding_model`, or a
  failed reindex;
- Hugging Face rate limits, credits, and latency.

---

# Content changes and duplicates

Reindexing does not fetch changed source files. It rebuilds chunks and vectors
from content already stored in `ai_kb`.

To publish new content:

1. Upload the changed document through the admin ingestion API.
2. Review PII findings and approve the new document.
3. Reindex it if needed.
4. Archive the superseded document so retrieval cites only the current one.

A changed file with a new content hash creates a separate document; it does not
replace the old active document automatically. Periodically review active
documents for duplicates. Archive superseded records only after confirming the
replacement is active and embedded.

---

# Failure handling and rollback

- **Provider 401/403:** rotate or correct the Hugging Face token and confirm
  Inference Providers permission.
- **Provider 404:** confirm the base URL ends in `/v1`; the adapter appends
  `/embeddings`.
- **Dimension mismatch:** confirm the configured model is MiniLM (384) and that
  the migration was applied. Do not bypass validation.
- **429/5xx/timeouts:** the adapter retries transient failures with bounded
  backoff. If jobs still fail, check provider status and credits, then rerun
  `pnpm ai:reindex`.
- **Partial completion:** leave the API running with honest refusal behavior
  for missing chunks and rerun the reindex command. Do not insert vectors
  manually.

Avoid rolling back to code that expects the old 1536-dimensional schema. If a
full rollback is unavoidable, stop writers, restore the pre-change database
backup (which also restores old vectors), and deploy the matching old API
revision. Otherwise prefer rolling forward by fixing the provider and rerunning
the reindex.
