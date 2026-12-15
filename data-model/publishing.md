# Publishing Data Model

> **ruby-veterinary Documentation**
>
> **Document:** Publishing Data Model
>
> **Version:** 1.2.0
>
> **Status:** Living Document
>
> **Owner:** Publishing Bounded Context
>
> **Classification:** Core Domain
>
> **Schema:** `publishing`

---

# Purpose

Defines the tables behind the clinic's educational blog: articles and rich text bodies, categories and tags, author references to clinic staff, embedded media, SEO metadata, newsletter subscribers, and related-article links. Content is written by clinicians and managed through the staff back office without code changes.

---

# Responsibilities

The Publishing context owns:

- Articles, drafts, and publish state
- Categories and tags
- Article authorship (references to staff profiles by id)
- Media assets attached to articles
- Per-article SEO metadata
- Newsletter subscriber list and subscribe endpoint state
- Related-article associations

It does **not** own staff profile records (Clinic Content) or email delivery mechanics (Notifications). Publish raises `ArticlePublished`; cache invalidation and newsletter dispatch hang off that event.

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| Article | `articles` | Body, SEO metadata, category links, and publish state move together |
| Taxonomy | `categories` / `tags` | Small, staff-managed vocabularies |

---

# Entities

## articles

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `art_…` |
| slug | text | no | Unique current slug; historical slugs live in `article_slug_history` (M14) |
| title | text | no | |
| excerpt | text | yes | Card/listing summary |
| body_md | text | no | Markdown with embedded media refs |
| cover_object_key | text | yes | SeaweedFS key |
| status | text | no | `draft` \| `published` \| `archived` |
| category_id | uuid | yes | FK → `categories.id` (same schema) |
| author_profile_id | uuid | yes | Cross-schema ref by id → `content.staff_profiles.id` |
| published_at | timestamptz | yes | Set on first publish |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |
| seo_metadata_id | uuid | yes | FK → `seo_metadata.id` |

**Indexes**

- `uq_articles_slug` unique on `(slug)`
- `ix_articles_status_published` on `(status, published_at desc)`
- `ix_articles_category` on `(category_id, status)`

**Invariants**

- Only `published` articles appear in public reads
- `published_at` is set on the first publish and never moves on edits or re-publishes (cache and sitemap stability)
- Author points at an existing published staff profile when present; the byline is optional and a missing/unpublished profile projects as `null`

## categories

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| name | text | no | e.g. `Dog Care` |
| slug | text | no | Unique |
| description | text | yes | |
| sort_order | integer | no | |
| created_at | timestamptz | no | |

**Indexes**

- `uq_categories_slug` unique on `(slug)`

## tags

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| name | text | no | e.g. `Nutrition` |
| slug | text | no | Unique |
| created_at | timestamptz | no | |

**Indexes**

- `uq_tags_slug` unique on `(slug)`

## article_tags

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| article_id | uuid | no | FK → `articles.id` |
| tag_id | uuid | no | FK → `tags.id` |

**Indexes**

- PK `(article_id, tag_id)`; `ix_article_tags_tag` on `(tag_id)`

## seo_metadata

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| meta_title | text | yes | ≤ 60 chars preferred; stored as given |
| meta_description | text | yes | ≤ 160 chars preferred |
| canonical_path | text | yes | Relative path override |
| og_image_object_key | text | yes | Social share image |
| no_index | boolean | no | Default false |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

## media_assets

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| object_key | text | no | SeaweedFS key (ADR-0016) |
| mime_type | text | no | `image/jpeg`, `image/png`, `image/webp` |
| byte_size | integer | no | |
| alt_text | text | no | Accessibility: required for every embedded image |
| width_px | integer | yes | |
| height_px | integer | yes | |
| uploaded_by | uuid | yes | Cross-schema ref by id → staff user |
| created_at | timestamptz | no | |

**Invariants**

- Public serving uses WebP (or the original where conversion failed) through CDN/object URLs
- `alt_text` non-empty is enforced on upload into article bodies

## article_relations

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| article_id | uuid | no | FK → `articles.id` |
| related_article_id | uuid | no | FK → `articles.id` |
| weight | smallint | no | Ordering for "related" block |

**Invariants**

- No self-links; both sides must be published when surfaced

## newsletter_subscribers

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| email | citext | no | Unique |
| status | text | no | `pending` \| `confirmed` \| `unsubscribed` (legacy `active` rows migrate to `confirmed`) |
| consented_at | timestamptz | no | Double opt-in timestamp |
| confirmed_at | timestamptz | yes | |
| source | text | yes | e.g. `footer`, `article` |
| created_at | timestamptz | no | |

**Indexes**

- `uq_newsletter_subscribers_email` unique on `(email)`

**Invariants**

- Subscribe endpoint is rate-limited; duplicates return a neutral success without leaking subscriber state
- A pending subscriber becomes `confirmed` only after the signed confirmation token is accepted
- Unsubscribe is one-click (GET and RFC 8058 POST) and immediate; the Notifications suppression list is upserted unconditionally
- Confirmation and unsubscribe tokens are HMAC-signed, single-purpose, expiring, and bound to the address and consent timestamp

---

# M7 Implementation Notes

The API surface is implemented by the Publishing module and keeps these
projection rules:

- Public list order is `published_at desc, id desc`; the staff list order is
  `updated_at desc, id desc`. Both use opaque `art_…` cursors and 1..100 limits.
- `author_profile_id` is optional. On create, an explicit id must reference a
  published staff profile; otherwise the acting user's published profile is
  used, and when neither exists the byline is `null`. Author lookups go through
  `ClinicContentFacadePort`; no cross-schema FK exists.
- `article_relations` is the explicit related feed. A write with
  `relatedArticleIds` replaces the full set (max 10, no duplicates, no
  self-links). Public detail surfaces only published relations; when none
  remain, it falls back to the latest three published articles in the same
  category. Staff detail shows the explicit set without category fallback.
- Publishing is idempotent: the first publish stamps `published_at`, repeated
  publishes raise no second `ArticlePublished`, and a published row moved back
  to `draft`/`archived` raises `ArticleUnpublished`. `PATCH` carries the same
  transition path.
- Slugs are generated from the title when omitted and validated as lowercase
  kebab-case when supplied. They remain editable after publish; M14 records
  every previous slug in `article_slug_history` and serves `301` redirects and
  a cacheable mapping list (see M14 notes below).
- Cover images reuse the existing `cms_media` presign flow (`POST /uploads/sign`)
  and are projected as `coverObjectKey` plus a short-lived `coverUrl`. A storage
  signing failure degrades `coverUrl` to `null`; it never fails the read.
  `media_assets` registration and body-image alt-text enforcement are deferred
  with the CMS body editor.
- Newsletter capture is subscribe-only: rows land `pending` with `consented_at`
  set, duplicates return a neutral `201` without revealing state, and an
  `unsubscribed` address returns to `pending`. Confirmation and unsubscribe
  email are implemented in M9.
- No schema migration was required; all publishing tables already existed. The
  integration events (`ArticlePublished`, `ArticleUnpublished`,
  `NewsletterSubscribed`) are the audit trail for M7; no generic
  `operations.audit_log` rows are written.

---

# M9 Implementation Notes

- `POST /newsletter/subscribe` creates or refreshes a `pending` row and raises
  `NewsletterSubscriptionRequested` with subscriber id, email, source,
  confirmation URL, unsubscribe URL, and consent version.
- The confirmation and unsubscribe links carry HMAC tokens over purpose,
  subscriber id, address, consent timestamp, and expiry. A token for one
  purpose or address is rejected for another.
- `GET /newsletter/confirm` verifies the token, moves `pending` → `confirmed`,
  and redirects to `NEWSLETTER_CONFIRM_REDIRECT_URL`. Invalid, expired, or
  tampered tokens redirect neutrally without exposing subscriber state.
- `NewsletterSubscribed` is emitted only on a real `pending` → `confirmed`
  transition; repeat confirmations do not re-send welcome mail.
- Unsubscribe works through the signed GET link and RFC 8058 one-click
  `POST /newsletter/unsubscribe` with `List-Unsubscribe` and
  `List-Unsubscribe-Post` headers. The Notifications marketing suppression is
  upserted even when the subscriber row was already `unsubscribed`.
- Newsletter confirmation mail is transactional and bypasses marketing
  suppression; the welcome mail and future campaigns are marketing and honour
  it.
- Admin subscriber listing with filters, counts, and audited CSV export shipped
  in M14 (see M14 notes below).

---

# Cross-Context References

| Direction | Reference |
|-----------|-----------|
| → Clinic Content | `author_profile_id` → staff profile; read-only |
| → Notifications | `NewsletterSubscriptionRequested` and `NewsletterSubscribed` drive email; Notifications owns suppression |
| → Operations | Staff back office writes through this context only |

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../domain-model.md` | Publishing domain |
| `../domain-events.md` | `ArticlePublished` and related events |
| `../api-specification.md` | Publishing API endpoints |
| `../runbooks/email-notifications.md` | Newsletter confirmation, unsubscribe, and suppression operations |
| `../prd.md` | Blog/CMS and newsletter requirements |

---

# Acceptance Criteria

- Draft articles are invisible to public and CDN until published
- Publishing is idempotent under staff retries and raises exactly one `ArticlePublished`
- Every image in an article body has stored alt text
- Newsletter consent state is explicit; only `confirmed` addresses receive welcome/campaign mail
- Confirmation and unsubscribe tokens are single-purpose, expiring, and tamper-evident
- Unsubscribed addresses are suppressed immediately, while a requested confirmation mail may still be delivered

---

# Guiding Principle

> **Clinician-authored content is the trust engine. Ship it fast, keep it findable, and never let a draft leak into the public web.**

---

## M13 — Owner-local CMS images

### `publishing.article_images` (new)
One row per CMS/article image (never a shared media table):
`article_id`, `role` (`cover | inline`), `object_key`, `mime_type`,
`byte_size`, `width_px`, `height_px`, `checksum`, `alt_text`, `caption`,
`decorative`, `status` (`pending | ready | rejected`), `sort_order`,
`renditions jsonb`, `uploaded_by`, timestamps, `deleted_at`.

Partial unique `(article_id) WHERE role = 'cover' AND deleted_at IS NULL`;
index `(article_id, sort_order)`.

`publishing.articles.cover_object_key` is retained for one release. The public
presenter prefers a ready cover row and falls back to the legacy key. Existing
cover keys were backfilled as `role='cover'`, `status='ready'`, alt null; live
articles are not hidden, but the next publish surfaces the alt blocker.

### `publishing.media_assets`
Dropped. No Prisma model, code path, seed row, or raw SQL/FK referenced it.

---

## M14 — Slug history, delete/reassign, and newsletter admin

### `publishing.article_slug_history` (new)
Globally unique historical slugs (including edits made while a draft):

| Column | Type | Notes |
|---|---|---|
| `id` | uuid PK | default `gen_random_uuid()` |
| `article_id` | uuid | FK → `publishing.articles.id`, `ON DELETE CASCADE` |
| `slug` | text | globally unique (`uq_article_slug_history_slug`) |
| `created_at` | timestamptz | default `now()` |

Index `ix_article_slug_history_article` on `(article_id)`.

**Semantics**
- Every slug change records the previous slug in the same transaction as the
  article update.
- Current slugs and history rows are checked against new/updated slugs.
  Another article's current or historical slug returns `400 VALIDATION_FAILED`.
  Reclaiming the same article's historical slug removes that history row so it
  cannot self-redirect.
- `GET /articles/{slug}` resolves a current published slug (`200` envelope) or
  a history row whose owning article is published and whose canonical slug
  differs (`301` raw `{ canonicalSlug }`, `Location: /api/v1/articles/{canonicalSlug}`).
  History for draft/archived articles stays `404`.
- `GET /articles/redirects` returns deterministic published old→current
  mappings only, excludes self/stale rows, and is `public, max-age=60`.
- Migration `20261217090000_m14_publishing_identity` is additive.

### Deletion and reassignment
- `DELETE /admin/articles/{id}` requires `content:delete`, is audited as
  `article.delete`, and hard-deletes only when `publishedAt === null`. It
  removes article tags, relations in both directions, images (best-effort
  object removal), slug-history rows, and SEO metadata. A published/archived
  article returns `409 ARTICLE_PUBLISHED`.
- `DELETE /admin/categories/{id}` and `DELETE /admin/tags/{id}` require
  `content:delete` and are audited. Usage counts cover every article status. A
  used row without `reassignTo` returns `409 CATEGORY_IN_USE` / `TAG_IN_USE`
  with total and per-status counts in machine-readable `error.details`. With
  `reassignTo`, the target must exist and differ (`400` otherwise); links move
  in one transaction, tag links dedupe, and the source row is deleted.

### Newsletter admin
- `GET /admin/newsletter/subscribers` (`content:write`, `no-store`) supports
  `status`, `q` (email contains), `source`, `from`, `to`, `limit`, and
  `cursor`, and returns `meta.counts` for `pending`, `confirmed`,
  `unsubscribed`, and `total`.
- `GET /admin/newsletter/subscribers/export` (`content:write`, `no-store`)
  applies the same filters and returns RFC 4180 CSV (formula-prefix
  neutralisation; columns email, status, source, consented_at, confirmed_at,
  created_at) as an attachment. It is audited as
  `newsletter.subscribers.export` with redacted filters and row count only; no
  subscriber email is stored in the audit diff.
- `AccountDeletionRequested` suppresses/unsubscribes the matching subscriber by
  email idempotently. The export archive includes the account email's
  newsletter state.
- No new permissions are added: `content:write` covers newsletter admin and
  `content:delete` covers deletes/reassignment.
