# Threat Notes (M15)

Short engineering threat notes for the highest-risk API surfaces. This is a
code-level review aid, not a substitute for a security assessment.

## Prescription authorisation (Rx)

- Only veterinarians with `rx:review` can approve/reject/query; owner-facing
  responses never expose another client's prescription or pet.
- Pharmacy decisions are append-only audited and enforced at the database
  level; approve-then-pay means no charge exists before clinical authorisation.
- Mixed carts remain one order; ownership checks use the authenticated user,
  never a body-supplied client/user id.
- Watch for IDOR on order/prescription ids, replay of decisions, and attempts
  to bypass prescription flags through admin/catalog updates.

## Uploads and media

- Presigned direct uploads are validated on confirmation: MIME sniffing, type
  allowlist, size cap, pixel cap, and image decoding via `sharp`; rejected
  objects are deleted.
- `MalwareScannerPort` is invoked before an asset becomes `ready`. The default
  `NoopMalwareScanner` is an explicit integration hook, **not** antivirus
  protection; wire a real scanner before accepting untrusted public uploads at
  scale.
- Signed URLs are short-lived; document download endpoints generate URLs on
  demand and are excluded from the public stale cache.

## Chat / Telegram bridge

- Telegram webhook verifies `X-Telegram-Bot-Api-Secret-Token`; payment webhook
  verifies the raw-body provider signature (never a parsed/serialized body).
- Chat sessions use a signed cookie/mobile token with expiry; origin checks use
  the strict `CORS_ORIGINS` allowlist for HTTP and Socket.IO.
- Emergency/private-data safety classifiers run before any retrieval/LLM call.
  Outbox events carry ids only, never message bodies or PHI. Logs avoid message
  text and tokens.
- Outbound Telegram failures persist the message once and surface an error;
  they do not silently diverge API state from provider state.

## Payments and signed URLs

- Hosted checkout keeps card data off the API (SAQ-A scope). Raw-body signature
  verification, provider event deduplication, amount/currency checks against
  the order, and reconciliation alerts guard webhook replay/forgery.
- Invalid signatures are limited/deduped and raise Operations alerts without
  exposing secrets. Provider payloads containing PII are not logged.
- Data-export signed URL TTL is configurable and capped at 7 days; exports are
  cleaned up after expiry and audit entries omit emails/tokens/archive data.

## Account lifecycle and privacy

- Password reset/email verification tokens are random, signed, purpose-bound,
  hashed at rest, single-use and expiring; reset bumps token version and
  revokes all refresh sessions. Responses are neutral to avoid account
  enumeration.
- Deletion immediately disables/revokes sessions and fans out
  `AccountDeletionRequested` to owner-local consumers; retention rules are in
  `runbooks/data-retention-and-deletion.md` and open legal questions remain
  owner-owned.
- Export generation and cleanup are queued and owner-scoped; no cross-account
  reads through facade payloads.

## Configuration, secrets, and supply chain

- `assertProductionConfig()` fails closed on development secrets, mock
  payments, console/JSON email, incomplete SMTP, wildcard CORS, and missing AI
  provider credentials when `AI_REQUIRED=true`: `OPENAI_API_KEY` for chat and
  `LLM_EMBEDDING_MODEL_API_KEY` for the hosted embedding provider (unless the
  embedding provider is the local TEI deployment).
- Helmet headers, strict CORS, explicit request-body limits (413
  `PAYLOAD_TOO_LARGE`), shared Redis throttling (fail-closed 503), dependency
  audit allowlist with expiry, and CI secret scanning reduce common exposure.
- Never commit real credentials; `.env.example`, test fixtures, and CI values
  are development-only placeholders.
