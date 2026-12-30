# Phase 6 - Staff Clinical, Catalog and Content Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 6 - Staff Clinical, Catalog and Content Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Implemented
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-30

---

## 1. Purpose

This document is the implementation plan for Phase 6 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md),
and [Phase 1](./phase-1-public-site-and-auth.md),
[Phase 2](./phase-2-account.md),
[Phase 3](./phase-3-commerce.md),
[Phase 4](./phase-4-care.md) and
[Phase 5](./phase-5-staff-operations.md).

Phase 6 delivers the remaining staff clinical, catalog, and content workspaces
against the existing Nest API plus the small, explicitly approved companion API
changes:

- a prescription review queue, detail, approve/reject/query decisions with
  idempotency, state-conflict handling, `PRESCRIBER_REQUIRED` handling, and a
  refreshed prescription audit trail (new `GET /prescriptions/{id}/audit`);
- catalog onboarding for all sellable shapes: product shell, variants, options,
  stock ledger, media, categories, facets, composite slots, grouped members,
  download files, sellability blockers, and publish/unpublish/archive/restore;
- an article editor with image management, publish/unpublish/archive/restore,
  honest slug-redirect visibility, taxonomy management, and newsletter
  subscriber list/filters/counts/CSV export;
- clinic content administration deferred from Phase 5: services, staff profiles
  and photos, documents and versions; plus staff-account profile linking;
- Playwright coverage for veterinarian prescription approval against the real
  local API and an idempotent, reseed-resettable pending prescription seed
  fixture;
- unit/component/BFF tests, documentation of every API gap, and regenerated
  OpenAPI contract types.

Unsupported API behavior is omitted and documented, never faked. No metric,
status, filter, count, CSV row, publish result, upload confirmation, or success
state is invented.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Routes and shells | Keep staff routes inside `src/app/(staff)/staff/(protected)/` with `StaffShell` and the existing permission-aware `StaffNav`. Add four workspaces: prescriptions, catalog admin, publishing/newsletter admin, and clinic content. Extend staff accounts for profile linking. Keep `/staff/settings/clinic` unchanged. |
| Permission model | Navigation and page guards filter from the server session's `permissions` array and show `/staff/denied` for direct forbidden URLs. Every BFF handler independently enforces its permission via `createBffHandler({ auth: "staff", permission })` before calling upstream. Add missing permission constants (`rx:review`, `catalog:write`, `catalog:publish`, `catalog:restore`, `content:publish`) to `shared/config/permissions.ts`. |
| Role-aware actions | Prescriptions queue/detail/audit require `rx:review`; decision controls render only for sessions whose roles include `veterinarian`, because the API rejects non-veterinarians with `403 PRESCRIBER_REQUIRED`. Catalog read/write requires `catalog:write`; publish/unpublish/archive require `catalog:publish`; restore requires `catalog:restore`. Publishing, newsletter, and clinic content read/write require `content:write`; publish/unpublish/archive require `content:publish`; delete requires `content:delete`. `staff:admin` remains required for staff accounts. |
| Prescription decisions | Approve body `{ note?: string <=1000 }`; reject/query body `{ reasonCode?: string <=64, reasonText: string 1-2000 }`. The browser generates an `Idempotency-Key` per decision intent, reuses it for retries of identical input, and rotates it after editing or starting a new intent. The BFF requires a non-empty key (bounded length) and forwards it unchanged. |
| Prescription conflicts and refresh | Map `409 STATE_CONFLICT`, `409 IDEMPOTENCY_CONFLICT`, `403 PRESCRIBER_REQUIRED`, 404, and 5xx inline. After every decision attempt outcome that changes server state (success or state conflict), refetch the prescription detail and first audit page. Decisions are offered only while `status` is `pending` or `queried`. |
| Prescription audit | Consume the new `GET /api/v1/prescriptions/{id}/audit?limit=&cursor=` (`rx:review`, newest-first, existing `rx_audit_log` table, no migration). Fields: `id`, `prescriptionRequestId`, `actorUserId`, `action`, `details`, `requestId`, `createdAt`. UI labels known actions (`viewed`, `decision_recorded`, `queue_claimed`, `exported`, `client_responded`) and falls back to the raw action string; explicit **Refresh** only, no polling or focus refetch; refetch after decisions. Explain that viewing detail still appends a `viewed` row while reading audit does not. |
| Prescription enrichment | Primary data comes from `GET /prescriptions/{id}`. Optional enrichment calls existing staff BFF routes only when the session holds the required permission: order detail (`orders:read`) and pet plus medical history (`care:write`). Unavailable, denied, or failed sections are omitted with an honest note and never block the primary detail. |
| Catalog status transitions | Never send `published` or any status value through create/update payloads. Companion API removes `published` from product create/update DTOs and handlers; new products always start as drafts. UI/BFF use only the dedicated endpoints: `submit-review` (`catalog:write`), `publish`/`unpublish`/`archive` (`catalog:publish`), `restore` (`catalog:restore`). Map `422 PRODUCT_NOT_SELLABLE` (with blockers) and `409 INVALID_CATALOG_TRANSITION` (including the review-required publish message) inline from the API; never reimplement state checks. |
| Catalog shapes and editors | Cover all five `productType` values plus `is_virtual`/`is_downloadable` flags (the seven sellable shapes in the product coverage matrix). Forms mirror the API DTOs for product shell, variants, options replacement, stock adjustments/movements, media upload/confirm, categories, facets, composite slots/options, grouped members, and download files. Server validation and blockers remain authoritative. |
| Article publishing | The editor PATCHes `/articles/{id}` with only content/metadata fields after the companion API removes `status` from `UpdateArticleDto`. Publish, unpublish, archive, and restore use dedicated `content:publish` endpoints (`POST /articles/{id}/publish|unpublish|archive|restore`). Delete uses `DELETE /admin/articles/{id}` (`content:delete`) for never-published articles only. Publish-gate errors are shown from the API; image states are rendered from the API. |
| Article slug history | The admin article detail has no slug-history field. The editor shows the current slug plus a redirects panel read from `GET /articles/redirects` and filtered to the article's current slug (`canonicalSlug`). When the article is not published, the panel states that the API exposes redirects only for published articles and that no admin slug-history endpoint exists. No history is invented. |
| Newsletter admin | List with `status`, `q`, `source`, `from`, `to`, limit/cursor, and counts from `meta.counts` (`pending`, `confirmed`, `unsubscribed`, `total`). CSV export goes through the BFF, preserves the API CSV response as an attachment, handles JSON errors, never logs emails or CSV content, and is audited by the API. No subscriber mutation controls exist in the API. |
| Clinic content | Extend `clinic-content` with admin services, staff profiles/photos, and documents/versions. All reads/writes require `content:write`; publish/unpublish/archive require `content:publish`; delete requires `content:delete`. Companion API removes `published` from service/staff-profile/document write DTOs, adds document publish/unpublish endpoints, and keeps replacement publication state. New documents start unpublished. Publish gates (`MEDIA_NOT_READY`, `MEDIA_ALT_TEXT_REQUIRED`) are surfaced from the API. |
| Staff profile creation gap | Staff profile create requires a `userId`. Only `staff:admin` can list staff accounts, so managers get an account picker from the existing `/api/staff/accounts`; other `content:write` roles get a validated `usr_` ID input with explanatory copy. No new staff-directory endpoint is invented. |
| Staff account profile linking | Extend the existing staff-account edit/detail UI (manager-only route) to link or clear `staffProfileId` using the staff-profiles BFF list and existing `PATCH /api/staff/accounts/{id}` (`staffProfileId` nullable) for unlink. |
| Companion API changes | Implement the approved API companion changes: prescription audit endpoint; content publish permission hardening (remove status/published inputs, add article archive/restore, add document publish/unpublish); remove product `published` bypass from create/update; update API docs, OpenAPI, generated docs, and permission/behavior tests. No database migration. |
| API seed | Add one idempotent, reseed-resettable pending prescription seed fixture for Playwright veterinarian approval plus audit assertion. Because `pharmacy.prescription_decisions` and `pharmacy.rx_audit_log` are append-only by database trigger, reseed never updates or deletes those rows; it reuses an existing pending fixture request or creates a fresh pending request on the fixture order when the previous one was decided. No other seed changes. |
| No fake UI | Do not fake product delete, variant delete, download-file verification, slug-history admin data, Rx clinical history/prescriber identity, newsletter subscriber mutations, service/staff-profile restore states, document per-item GET, or CSV preview. Every absent endpoint or field is documented in section 4.2. |

---

## 3. Scope

### 3.1 In scope

**Frontend routes**

| Route | Group | Rendering / guard | Purpose |
|---|---|---|---|
| `/staff` (existing, extended) | `(staff)/(protected)` | Dynamic; any staff session | Adaptive home; workspace shortcuts automatically include new permitted links |
| `/staff/prescriptions` | protected | `rx:review` | Review queue (`status=pending\|queried`, cursor); rows show pet/client name when returned, status, owner note, requested/decided timestamps |
| `/staff/prescriptions/[id]` | protected | `rx:review` | Detail, decisions form only for `veterinarian`, optional order/pet/history enrichment, decision/responses timeline, audit trail with explicit refresh |
| `/staff/catalog` | protected | `catalog:write` | Product list filters (`status`, `type`, `category`, `q`, `published`, `hasBlockers`), cursor, sellability report panel, create link |
| `/staff/catalog/new` | protected | `catalog:write` | Create draft shell for simple, variable, grouped, external, or composite types with virtual/downloadable flags; redirect to detail |
| `/staff/catalog/[id]` | protected | `catalog:write` | Product workspace: details, variants, stock ledger, options, media, composite slots, grouped members, download files, facets, status actions and blockers; actions gated by `catalog:publish`/`catalog:restore` |
| `/staff/catalog/categories` | protected | `catalog:write` | Category tree with product counts, create/edit/delete (optional reassign target) |
| `/staff/catalog/facets` | protected | `catalog:write` | Facets by type (`pet_type`, `life_stage`, `health_condition`), create/edit/delete |
| `/staff/publishing` | protected | `content:write` | Staff article list (`status`, `q`, `category`, `tag`, cursor) across drafts/published/archived |
| `/staff/publishing/new` | protected | `content:write` | Create article draft (no status field) |
| `/staff/publishing/[id]` | protected | `content:write` | Article editor, SEO, references, image manager, slug-redirects panel, status actions (`content:publish`), delete (`content:delete`) |
| `/staff/publishing/taxonomy` | protected | `content:write` | Article categories and tags list/create/edit; delete gated by `content:delete` |
| `/staff/publishing/newsletter` | protected | `content:write` | Subscriber counts, filters, cursor list, and CSV export |
| `/staff/content/services` | protected | `content:write` | Service list (`status`, `q`, `category`, cursor) and create form |
| `/staff/content/services/[id]` | protected | `content:write` | Service editor, image upload/confirm/metadata/remove, publish/unpublish/archive (`content:publish`), delete (`content:delete`) |
| `/staff/content/staff-profiles` | protected | `content:write` | Staff profile list (`status`, `q`, cursor) and create form (`userId` picker for managers, validated ID input otherwise) |
| `/staff/content/staff-profiles/[id]` | protected | `content:write` | Staff profile editor, photo manager, publish/unpublish/archive (`content:publish`), delete (`content:delete`); slug locked notice when published |
| `/staff/content/documents` | protected | `content:write` | Document list/cursor, create flow (presign PDF, PUT, register), metadata edit, replace flow, versions panel, publish/unpublish (`content:publish`), delete (`content:delete`) |
| `/staff/staff-accounts` (existing, extended) | protected | `staff:admin` | Account detail/edit gains profile link/unlink picker (existing route, no new page) |
| `/staff/settings/clinic` (existing) | protected | `content:write` | Unchanged |

Navigation groups in `staff-nav-items.ts` (filtered per session):

- **Overview:** Staff home, Alerts (`ops:read`), Inbox (`ops:read`).
- **Clinical:** Prescriptions (`rx:review`).
- **Operations:** Orders (`orders:read`), Fulfilments (`orders:read`), Clients
  (`care:write`), Triage (`care:write`).
- **Catalogue:** Catalog (`catalog:write`).
- **Content:** Publishing (`content:write`), Newsletter (`content:write`),
  Services (`content:write`), Staff profiles (`content:write`), Documents
  (`content:write`).
- **Administration:** Audit trail (`audit:read`), Staff accounts
  (`staff:admin`), Clinic settings (`content:write`).

**BFF routes**

All route files under `src/app/api/**/route.ts` are thin re-exports of feature
handlers. Staff mutations use the existing BFF CSRF check; responses use the
standard request ID and error envelope; staff data uses `no-store`. Upstream
error envelopes (401/403/404/409/422) pass through the existing BFF error
mapping. IDs are validated for their expected prefix unless noted.

*Prescriptions (`features/prescriptions`)*

| BFF route | Upstream endpoint | Auth / permission | Validation and behavior |
|---|---|---|---|
| `GET /api/staff/prescriptions` | `GET /prescriptions/queue` | Staff + `rx:review` | Zod query: `status` (`pending \| queried`), `limit` 1-100, `cursor`; cursor pagination |
| `GET /api/staff/prescriptions/[id]` | `GET /prescriptions/{id}` | Staff + `rx:review` | Validate `rx_` id; upstream detail read appends `viewed` audit row |
| `POST /api/staff/prescriptions/[id]/approve` | `POST /prescriptions/{id}/approve` | Staff + `rx:review` | CSRF; strict body `{ note?: string <=1000 }`; require non-empty `Idempotency-Key` (bounded length) and forward unchanged; `PRESCRIBER_REQUIRED`/state conflicts pass through |
| `POST /api/staff/prescriptions/[id]/reject` | `POST /prescriptions/{id}/reject` | Staff + `rx:review` | CSRF; strict body `{ reasonCode?: string <=64, reasonText: string 1-2000 }`; require and forward `Idempotency-Key` |
| `POST /api/staff/prescriptions/[id]/query` | `POST /prescriptions/{id}/query` | Staff + `rx:review` | Same body/header rules as reject |
| `GET /api/staff/prescriptions/[id]/audit` | new `GET /prescriptions/{id}/audit` | Staff + `rx:review` | Validate `rx_` id; Zod query `limit` 1-100, `cursor`; newest-first; does not append an audit row |

Enrichment uses existing BFF routes without new endpoints:
`GET /api/staff/orders/[id]` (`orders:read`),
`GET /api/staff/pets/[id]` and
`GET /api/staff/pets/[id]/medical-history` (`care:write`).

*Catalog admin (`features/catalog-admin`)*

| BFF route | Upstream endpoint | Auth / permission | Validation and behavior |
|---|---|---|---|
| `GET /api/staff/catalog/products` | `GET /admin/products` | Staff + `catalog:write` | Zod query: `status` (`draft \| in_review \| published \| archived`), `type` (`simple \| variable \| grouped \| external \| composite`), `category`, `q`, `published` boolean, `hasBlockers` boolean, `limit`, `cursor` |
| `GET /api/staff/catalog/products/sellability-report` | `GET /admin/products/sellability-report` | Staff + `catalog:write` | Zod query `limit`, `cursor` |
| `POST /api/staff/catalog/products` | `POST /admin/products` | Staff + `catalog:write` | CSRF; strict create schema mirroring `AdminCreateProductDto` without `published`: `name <=200`, `slug?` kebab-case, `summary? <=500`, `categoryId`, `productType`, optional `isVirtual`, `isDownloadable`, `pricingMode` (`fixed \| sum`), `externalUrl` URL, `buttonText <=120`, `requiresPrescription`, `requiresPetClaim`, `featured`, `descriptionMd <=2000`; 201 returns `ProductDetailDto` (id only for navigation; UI refetches admin detail) |
| `GET /api/staff/catalog/products/[id]` | `GET /admin/products/{id}` | Staff + `catalog:write` | Validate product id; response `AdminProductDetailDto` includes `catalogStatus`, `published`, timestamps, blockers, download files, media, options, variants, facets, members, slots |
| `PATCH /api/staff/catalog/products/[id]` | `PATCH /admin/products/{id}` | Staff + `catalog:write` | CSRF; strict optional product fields from create (no `published`); no legacy `variantId`/price/stock maintenance fields (variants use dedicated routes below); response is `ProductDetailDto`, so UI refetches admin detail |
| `POST /api/staff/catalog/products/[id]/submit-review` | `POST /admin/products/{id}/submit-review` | Staff + `catalog:write` | CSRF; no body; draft `-> in_review` (idempotent when already `in_review`); 409 `INVALID_CATALOG_TRANSITION` otherwise |
| `POST /api/staff/catalog/products/[id]/publish` | `POST /admin/products/{id}/publish` | Staff + `catalog:publish` | CSRF; strict `{ note?: string <=500 }`; returns `{ product, blockers }`; 422 `PRODUCT_NOT_SELLABLE` (with blockers) and 409 `INVALID_CATALOG_TRANSITION` (including publish-from-draft when review is required, and archived products) passthrough |
| `POST /api/staff/catalog/products/[id]/unpublish` | `POST /admin/products/{id}/unpublish` | Staff + `catalog:publish` | CSRF; no body |
| `POST /api/staff/catalog/products/[id]/archive` | `POST /admin/products/{id}/archive` | Staff + `catalog:publish` | CSRF; strict `{ reason?: string <=500 }` |
| `POST /api/staff/catalog/products/[id]/restore` | `POST /admin/products/{id}/restore` | Staff + `catalog:restore` | CSRF; strict `{ note?: string <=500 }` |
| `POST /api/staff/catalog/products/[id]/variants` | `POST /admin/products/{id}/variants` | Staff + `catalog:write` | CSRF; strict schema mirroring `AdminCreateVariantDto`: required `name <=200`, `sku <=120`, `price` decimal; optional `compareAtPrice?` decimal, `currency? <=3`, `stockQuantity? >=0`, `lowStockThreshold? >=0`, `weightGrams? >=1`, `isDefault?`, `active?`, `optionValueIds? string[]` |
| `PATCH /api/staff/catalog/variants/[id]` | `PATCH /admin/variants/{id}` | Staff + `catalog:write` | CSRF; strict optional variant fields mirroring `AdminUpdateVariantDto` (`compareAtPrice`, `lowStockThreshold`, `weightGrams` nullable; same field bounds as create) |
| `POST /api/staff/catalog/variants/[id]/deactivate` | `POST /admin/variants/{id}/deactivate` | Staff + `catalog:write` | CSRF; optional `{ reason?: string <=500 }` |
| `POST /api/staff/catalog/variants/[id]/stock-adjustments` | `POST /admin/variants/{id}/stock-adjustments` | Staff + `catalog:write` | CSRF; strict `{ mode: "delta" \| "absolute", quantity: integer, reasonCode: "restock" \| "adjustment" \| "damage" \| "correction" \| "initial" \| "sale" \| "return", note?: <=500, allowBelowReserved?: boolean }`; 409 stock conflicts passthrough |
| `GET /api/staff/catalog/variants/[id]/stock-movements` | `GET /admin/variants/{id}/stock-movements` | Staff + `catalog:write` | Zod query `limit`, `cursor` |
| `PUT /api/staff/catalog/products/[id]/options` | `PUT /admin/products/{id}/options` | Staff + `catalog:write` | CSRF; replace `{ options: [{ name <=120, position? >=0, values: [{ value <=120, position? >=0 }] }] }`; `VARIANT_OPTIONS_IN_USE` passthrough |
| `POST /api/staff/catalog/products/[id]/slots` | `POST /admin/products/{id}/slots` | Staff + `catalog:write` | CSRF; `{ name <=120, description? <=1000, position? >=0, minSelect >=0, maxSelect >=1 }` |
| `PATCH /api/staff/catalog/slots/[id]` | `PATCH /admin/slots/{id}` | Staff + `catalog:write` | CSRF; optional fields from slot create; `description: string \| null` |
| `DELETE /api/staff/catalog/slots/[id]` | `DELETE /admin/slots/{id}` | Staff + `catalog:write` | CSRF |
| `POST /api/staff/catalog/slots/[id]/options` | `POST /admin/slots/{id}/options` | Staff + `catalog:write` | CSRF; `{ productId, variantId?, quantity? >=1, priceOverride? decimal, sortOrder? >=0 }` |
| `PATCH /api/staff/catalog/slot-options/[id]` | `PATCH /admin/slot-options/{id}` | Staff + `catalog:write` | CSRF; optional `variantId: string \| null`, `quantity? >=1`, `priceOverride: decimal string \| null`, `sortOrder? >=0` |
| `DELETE /api/staff/catalog/slot-options/[id]` | `DELETE /admin/slot-options/{id}` | Staff + `catalog:write` | CSRF |
| `PUT /api/staff/catalog/products/[id]/members` | `PUT /admin/products/{id}/members` | Staff + `catalog:write` | CSRF; `{ members: [{ productId, defaultQuantity? >=1, sortOrder? >=0 }] }` |
| `GET /api/staff/catalog/products/[id]/download-files` | `GET /admin/products/{id}/download-files` | Staff + `catalog:write` | List product download files |
| `POST /api/staff/catalog/products/[id]/download-files` | `POST /admin/products/{id}/download-files` | Staff + `catalog:write` | CSRF; `{ fileName <=255, fileSizeBytes >=1, mimeType <=120 }`; returns file record plus `uploadUrl`/`uploadExpiresIn`; client PUTs bytes to the URL (no verify endpoint) |
| `PATCH /api/staff/catalog/download-files/[id]` | `PATCH /admin/download-files/{id}` | Staff + `catalog:write` | CSRF; `{ fileName? <=255, sortOrder? >=0 }` |
| `DELETE /api/staff/catalog/download-files/[id]` | `DELETE /admin/download-files/{id}` | Staff + `catalog:write` | CSRF |
| `POST /api/staff/catalog/products/[id]/media/request-upload` | `POST /admin/products/{id}/media/request-upload` | Staff + `catalog:write` | CSRF; `{ fileName <=255, mimeType <=120, byteSize >=1, altText? <=500, decorative?, sortOrder? >=0, isPrimary? }`; returns `{ id, objectKey, uploadUrl, expiresIn }` |
| `POST /api/staff/catalog/products/[id]/media/[mediaId]/confirm` | `POST /admin/products/{id}/media/{mediaId}/confirm` | Staff + `catalog:write` | CSRF; no body; validates uploaded image and returns ready media |
| `PATCH /api/staff/catalog/products/[id]/media/[mediaId]` | `PATCH /admin/products/{id}/media/{mediaId}` | Staff + `catalog:write` | CSRF; `{ altText? <=500, decorative?, sortOrder? >=0, isPrimary? }` |
| `DELETE /api/staff/catalog/products/[id]/media/[mediaId]` | `DELETE /admin/products/{id}/media/{mediaId}` | Staff + `catalog:write` | CSRF |
| `PUT /api/staff/catalog/products/[id]/facets` | `PUT /admin/products/{id}/facets` | Staff + `catalog:write` | CSRF; `{ facetIds: string[] }` |
| `GET /api/staff/catalog/facets` | `GET /admin/catalog-facets` | Staff + `catalog:write` | Optional `facetType` (`pet_type \| life_stage \| health_condition`) |
| `POST /api/staff/catalog/facets` | `POST /admin/catalog-facets` | Staff + `catalog:write` | CSRF; `{ facetType, value <=120, slug? kebab-case, sortOrder? >=0, active? }` |
| `PATCH /api/staff/catalog/facets/[id]` | `PATCH /admin/catalog-facets/{id}` | Staff + `catalog:write` | CSRF; optional `value <=120`, `slug?`, `sortOrder? >=0`, `active?` |
| `DELETE /api/staff/catalog/facets/[id]` | `DELETE /admin/catalog-facets/{id}` | Staff + `catalog:write` | CSRF |
| `GET /api/staff/catalog/categories` | `GET /admin/product-categories` | Staff + `catalog:write` | Admin category tree with `productCount` and children |
| `POST /api/staff/catalog/categories` | `POST /admin/product-categories` | Staff + `catalog:write` | CSRF; `{ name <=120, slug? kebab-case, description? <=1000, parentId?, sortOrder? >=0 }` |
| `PATCH /api/staff/catalog/categories/[id]` | `PATCH /admin/product-categories/{id}` | Staff + `catalog:write` | CSRF; optional `name`, `slug`, `description: string \| null`, `parentId: string \| null`, `sortOrder? >=0` |
| `DELETE /api/staff/catalog/categories/[id]` | `DELETE /admin/product-categories/{id}` | Staff + `catalog:write` | CSRF; optional body `{ reassignToCategoryId?: pcat_... }` |

*Publishing and newsletter admin (`features/publishing-admin`)*

| BFF route | Upstream endpoint | Auth / permission | Validation and behavior |
|---|---|---|---|
| `GET /api/staff/publishing/articles` | `GET /admin/articles` | Staff + `content:write` | Zod query: `status` (`draft \| published \| archived`), `q`, `category`, `tag`, `limit`, `cursor` |
| `GET /api/staff/publishing/articles/[id]` | `GET /admin/articles/{id}` | Staff + `content:write` | Validate `art_` id; response includes body, SEO, related articles, images, but no slug history |
| `POST /api/staff/publishing/articles` | `POST /articles` | Staff + `content:write` | CSRF; strict create schema mirroring `CreateArticleDto`: `title 1-200`, `slug?` kebab-case, `excerpt? <=500`, `bodyMd 1-200000`, optional `coverObjectKey <=500`, `categoryId?`, `tagIds?` max 20, `authorProfileId?`, `relatedArticleIds?` max 10, `seo? { metaTitle? <=200, metaDescription? <=500, canonicalPath? <=500, noIndex? }`; no status |
| `PATCH /api/staff/publishing/articles/[id]` | `PATCH /articles/{id}` | Staff + `content:write` | CSRF; strict optional metadata/body fields; `excerpt`, `coverObjectKey`, `categoryId` nullable; `seo` merge object; **no `status`** |
| `POST /api/staff/publishing/articles/[id]/publish` | `POST /articles/{id}/publish` | Staff + `content:publish` | CSRF; no body; publish gate errors and state conflicts pass through |
| `POST /api/staff/publishing/articles/[id]/unpublish` | `POST /articles/{id}/unpublish` | Staff + `content:publish` | CSRF; no body |
| `POST /api/staff/publishing/articles/[id]/archive` | new `POST /articles/{id}/archive` | Staff + `content:publish` | CSRF; no body |
| `POST /api/staff/publishing/articles/[id]/restore` | new `POST /articles/{id}/restore` | Staff + `content:publish` | CSRF; no body |
| `DELETE /api/staff/publishing/articles/[id]` | `DELETE /admin/articles/{id}` | Staff + `content:delete` | CSRF; never-published only; conflicts passthrough |
| `GET /api/staff/publishing/articles/[id]/images` | `GET /admin/articles/{id}/images` | Staff + `content:write` | Returns image array including pending rows |
| `POST /api/staff/publishing/articles/[id]/images/request-upload` | `POST /admin/articles/{id}/images/request-upload` | Staff + `content:write` | CSRF; `{ fileName <=255, mimeType <=120, byteSize >=1, role?: "cover" \| "inline", altText? <=500, caption? <=500, decorative?, sortOrder? >=0 }`; ticket `{ id, objectKey, uploadUrl, expiresIn }` |
| `POST /api/staff/publishing/articles/[id]/images/[imageId]/confirm` | `POST /admin/articles/{id}/images/{imageId}/confirm` | Staff + `content:write` | CSRF; no body |
| `PATCH /api/staff/publishing/articles/[id]/images/[imageId]` | `PATCH /admin/articles/{id}/images/{imageId}` | Staff + `content:write` | CSRF; `{ altText?: string \| null <=500, caption?: string \| null <=500, decorative?, sortOrder? >=0 }` |
| `DELETE /api/staff/publishing/articles/[id]/images/[imageId]` | `DELETE /admin/articles/{id}/images/{imageId}` | Staff + `content:write` | CSRF |
| `GET /api/staff/publishing/article-redirects` | `GET /articles/redirects` | Staff + `content:write` | Read-only published redirects `{ oldSlug, canonicalSlug }[]`; BFF adds `content:write` gate for staff context and no-store |
| `GET /api/staff/publishing/categories` | `GET /categories` | Staff + `content:write` | Article categories list |
| `POST /api/staff/publishing/categories` | `POST /categories` | Staff + `content:write` | CSRF; `{ name 1-120, slug? kebab-case, description? <=500 }` |
| `PATCH /api/staff/publishing/categories/[id]` | `PATCH /categories/{id}` | Staff + `content:write` | CSRF; optional `name`, `slug`, `description: string \| null`, `sortOrder? >=0` |
| `DELETE /api/staff/publishing/categories/[id]` | `DELETE /admin/categories/{id}` | Staff + `content:delete` | CSRF; usage conflicts passthrough |
| `GET /api/staff/publishing/tags` | `GET /tags` | Staff + `content:write` | Tags list |
| `POST /api/staff/publishing/tags` | `POST /tags` | Staff + `content:write` | CSRF; `{ name 1-80, slug? kebab-case }` |
| `PATCH /api/staff/publishing/tags/[id]` | `PATCH /tags/{id}` | Staff + `content:write` | CSRF; optional `name`, `slug` |
| `DELETE /api/staff/publishing/tags/[id]` | `DELETE /admin/tags/{id}` | Staff + `content:delete` | CSRF |
| `GET /api/staff/publishing/newsletter/subscribers` | `GET /admin/newsletter/subscribers` | Staff + `content:write` | Zod query: `status` (`pending \| confirmed \| unsubscribed`), `q`, `source`, `from`, `to`, `limit`, `cursor`; returns rows plus `meta.counts` and `meta.pagination` |
| `GET /api/staff/publishing/newsletter/subscribers/export` | `GET /admin/newsletter/subscribers/export` | Staff + `content:write` | Same filters minus pagination; BFF verifies upstream CSV content type, returns raw CSV response with attachment header and no-store; upstream errors return JSON envelope |

*Clinic content admin (`features/clinic-content`, extended)*

| BFF route | Upstream endpoint | Auth / permission | Validation and behavior |
|---|---|---|---|
| `GET /api/staff/content/services` | `GET /admin/services` | Staff + `content:write` | Zod query `status`, `q`, `category`, `limit`, `cursor` |
| `GET /api/staff/content/services/[id]` | `GET /admin/services/{id}` | Staff + `content:write` | Validate `svc_` id |
| `POST /api/staff/content/services` | `POST /admin/services` | Staff + `content:write` | CSRF; strict create schema without `published`: required `name <=200`, `summary <=1000`, `category <=40`; optional `slug?` kebab-case, `descriptionMd? <=5000`, `baselinePrice?` decimal `^\d+(\.\d{1,2})?$`, `currency? <=3`, `featured`, `requiresAppointment`, `sortOrder? >=0` |
| `PATCH /api/staff/content/services/[id]` | `PATCH /admin/services/{id}` | Staff + `content:write` | CSRF; optional create fields; nullable `descriptionMd`, `baselinePrice`, `currency`; no `published` |
| `POST /api/staff/content/services/[id]/publish` | `POST /admin/services/{id}/publish` | Staff + `content:publish` | CSRF; no body; image gate errors (`MEDIA_NOT_READY`, `MEDIA_ALT_TEXT_REQUIRED`) passthrough |
| `POST /api/staff/content/services/[id]/unpublish` | `POST /admin/services/{id}/unpublish` | Staff + `content:publish` | CSRF; no body |
| `POST /api/staff/content/services/[id]/archive` | `POST /admin/services/{id}/archive` | Staff + `content:publish` | CSRF; no body; API behaves as unpublish |
| `DELETE /api/staff/content/services/[id]` | `DELETE /admin/services/{id}` | Staff + `content:delete` | CSRF |
| `POST /api/staff/content/services/[id]/image/request-upload` | `POST /admin/services/{id}/image/request-upload` | Staff + `content:write` | CSRF; `{ fileName <=255, mimeType <=120, byteSize >=1, altText? <=500, decorative? }`; returns `{ id, objectKey, uploadUrl, expiresIn }` |
| `POST /api/staff/content/services/[id]/image/confirm` | `POST /admin/services/{id}/image/confirm` | Staff + `content:write` | CSRF; no body |
| `PATCH /api/staff/content/services/[id]/image` | `PATCH /admin/services/{id}/image` | Staff + `content:write` | CSRF; `{ altText?: string \| null <=500, decorative? }` |
| `DELETE /api/staff/content/services/[id]/image` | `DELETE /admin/services/{id}/image` | Staff + `content:write` | CSRF |
| `GET /api/staff/content/staff-profiles` | `GET /admin/staff-profiles` | Staff + `content:write` | Zod query `status`, `q`, `limit`, `cursor` |
| `GET /api/staff/content/staff-profiles/[id]` | `GET /admin/staff-profiles/{id}` | Staff + `content:write` | Validate `stf_` id |
| `POST /api/staff/content/staff-profiles` | `POST /admin/staff-profiles` | Staff + `content:write` | CSRF; strict create schema without `published`: `userId` (`usr_`), `displayName <=200`, `slug? <=120` kebab-case, `title <=200`, optional `credentials[]`, `accreditations[]`, `bioMd? <=5000`, `specialisms[]`, `sortOrder? >=0`; conflicts `STAFF_PROFILE_EXISTS`, `STAFF_SLUG_TAKEN` passthrough |
| `PATCH /api/staff/content/staff-profiles/[id]` | `PATCH /admin/staff-profiles/{id}` | Staff + `content:write` | CSRF; optional fields from create minus `userId`; `bioMd` nullable; no `published`; `STAFF_SLUG_LOCKED` passthrough |
| `POST /api/staff/content/staff-profiles/[id]/publish` | `POST /admin/staff-profiles/{id}/publish` | Staff + `content:publish` | CSRF; no body; photo gate errors passthrough |
| `POST /api/staff/content/staff-profiles/[id]/unpublish` | `POST /admin/staff-profiles/{id}/unpublish` | Staff + `content:publish` | CSRF; no body |
| `POST /api/staff/content/staff-profiles/[id]/archive` | `POST /admin/staff-profiles/{id}/archive` | Staff + `content:publish` | CSRF; no body; API behaves as unpublish |
| `DELETE /api/staff/content/staff-profiles/[id]` | `DELETE /admin/staff-profiles/{id}` | Staff + `content:delete` | CSRF |
| `POST /api/staff/content/staff-profiles/[id]/photo/request-upload` | `POST /admin/staff-profiles/{id}/photo/request-upload` | Staff + `content:write` | CSRF; same image request fields as service image |
| `POST /api/staff/content/staff-profiles/[id]/photo/confirm` | `POST /admin/staff-profiles/{id}/photo/confirm` | Staff + `content:write` | CSRF; no body |
| `PATCH /api/staff/content/staff-profiles/[id]/photo` | `PATCH /admin/staff-profiles/{id}/photo` | Staff + `content:write` | CSRF; `{ altText?: string \| null <=500, decorative? }` |
| `DELETE /api/staff/content/staff-profiles/[id]/photo` | `DELETE /admin/staff-profiles/{id}/photo` | Staff + `content:write` | CSRF |
| `GET /api/staff/content/documents` | `GET /admin/documents` | Staff + `content:write` | Zod query `limit`, `cursor`; admin list has no filter parameters |
| `POST /api/staff/content/documents/presign` | `POST /admin/documents/presign` | Staff + `content:write` | CSRF; `{ fileName <=255, mimeType: "application/pdf", byteSize >=1 }`; returns `{ objectKey, uploadUrl, expiresIn }`; non-PDF/size errors mapped |
| `POST /api/staff/content/documents` | `POST /admin/documents` | Staff + `content:write` | CSRF; strict schema without `published`: `title <=200`, `slug?` kebab-case, `description? <=1000`, `category? <=80`, `objectKey`, `mimeType`, `byteSize >=1`; starts unpublished |
| `PATCH /api/staff/content/documents/[id]` | `PATCH /admin/documents/{id}` | Staff + `content:write` | CSRF; optional `title <=200`, `description: string \| null <=1000`, `category: string \| null <=80`; no `published` |
| `POST /api/staff/content/documents/[id]/replace` | `POST /admin/documents/{id}/replace` | Staff + `content:write` | CSRF; `{ objectKey, mimeType, byteSize >=1 }`; archives previous version, keeps publication state |
| `GET /api/staff/content/documents/[id]/versions` | `GET /admin/documents/{id}/versions` | Staff + `content:write` | Validate `doc_` id; returns `{ data: [{ id, version, mimeType, byteSize, createdAt }] }` |
| `POST /api/staff/content/documents/[id]/publish` | new `POST /admin/documents/{id}/publish` | Staff + `content:publish` | CSRF; no body; idempotent on already-published |
| `POST /api/staff/content/documents/[id]/unpublish` | new `POST /admin/documents/{id}/unpublish` | Staff + `content:publish` | CSRF; no body; idempotent on already-unpublished |
| `DELETE /api/staff/content/documents/[id]` | `DELETE /admin/documents/{id}` | Staff + `content:delete` | CSRF; soft-delete |

*Staff accounts (existing routes, extended validation/UI)*

- `GET /api/staff/accounts` remains `staff:admin` and supplies the manager's
  staff profile-create user picker as well as profile linking context.
- `PATCH /api/staff/accounts/[id]` accepts existing `displayName?`, `phone?`,
  and `staffProfileId?: stf_... | null` (validate prefix; `null` clears the
  link) for profile linking/unlinking; no new BFF route.

Notes:

- All catalog, publishing, newsletter, and clinic content upstream reads
  require staff write permissions (`catalog:write` or `content:write`), so the
  BFF uses those permissions rather than inventing weaker read permissions.
- Upload flows return presigned URLs; the BFF validates returned URLs with the
  existing safe HTTP(S) helper, and client uploads go directly to storage via a
  shared signed-upload helper. API tokens never reach the browser.
- Empty-body POST handlers still require a staff session and CSRF validation.

**Features and files**

New features mirror the established feature shape (`index.ts` client-safe,
`server.ts` server-only, `api/schemas.ts`, `api/types.ts`, `api/client.ts`,
`api/server/upstream.ts`, `api/server/handler.ts`, `components/`):

```text
src/shared/config/permissions.ts        # add rx:review, catalog:*, content:publish
src/shared/lib/signed-upload.ts         # promoted generic safe presigned-PUT helper (if not already shared)
src/app/_components/staff-nav-items.ts  # new nav groups/items

src/features/prescriptions/             # new
  index.ts / server.ts
  api/...                               # queue/detail/decision/audit schemas, client, upstream, handlers
  components/                           # queue, detail, decision form, audit panel, enrichment sections

src/features/catalog-admin/             # new
  index.ts / server.ts
  api/...                               # product/variant/options/stock/media/slot/member/download/facet/category schemas, client, upstream, handlers
  components/                           # product list/sellability/create shell/detail tabs, stock ledger, media manager, category/facet managers

src/features/publishing-admin/          # new
  index.ts / server.ts
  api/...                               # article/image/redirect/taxonomy/newsletter schemas, client, upstream, handlers
  components/                           # article list/editor/SEO/image manager/redirects panel, taxonomy manager, newsletter list/export

src/features/clinic-content/            # extended
  api/admin-*.ts / api/server/admin-*.ts # add services, staff profiles, documents admin modules
  components/                           # service admin, staff-profile admin, document admin, upload/media controls

src/features/staff-accounts/            # extended
  api/schemas.ts / components/          # profile link/unlink control in account edit/detail

src/app/(staff)/staff/(protected)/...   # new pages listed above
src/app/api/staff/...                   # thin re-exports per BFF tables
```

Exports in each `index.ts` remain client-safe; `server.ts` re-exports
server-only loaders/handlers. No deep feature imports; `shared/` never imports
features. The existing `care` upload helper is not imported across feature
boundaries; a generic presigned-PUT helper is promoted to `shared/lib/` (with
`care` updated to consume it and its existing tests kept green).

**Tests**

- Frontend unit/BFF tests with Vitest/RTL/MSW for all new schemas, handlers,
  guards, forms, permission gating, idempotency, conflicts, uploads, CSV
  export, and error mappings.
- Video-free component tests for each new screen/form with accessible roles.
- Playwright `e2e/staff-clinical.spec.ts` covering veterinarian prescription
  approval against the real local API, decision audit assertion, and permission
  smoke across the new workspaces.
- API companion tests (audit endpoint, content permission hardening, article
  archive/restore, document publish/unpublish, product `published` removal) and
  API seed idempotency/reset checks.

**Docs**

- New `ruby-veterinary-docs/implementations/frontend/phase-6-staff-clinical-catalog-content.md`.
- During implementation update `frontend-development-plan.md`,
  `frontend-architecture.md`, API docs (`api-specification.md`, domain YAML
  contracts, generated `openapi/openapi.json`, `product-coverage.md`), and any
  runbook note for the Rx E2E fixture reseed behavior.

### 3.2 Out of scope

- Any API change beyond the approved companion changes in section 4.1 (no new
  endpoints beyond prescription audit, article archive/restore, and document
  publish/unpublish; no migrations).
- Product delete, variant delete, option-value standalone editing beyond whole
  options replacement, stock-movement reversal, or download-file verification
  endpoints.
- Admin slug-history endpoint, article cover-selection endpoint, or article
  preview/rendering feature beyond existing public rendering.
- Newsletter subscriber editing/unsubscribe/resend administration or CSV
  preview.
- Staff profile restore states, service archived state/restore, document
  per-item GET, document non-PDF uploads, or document upload verification
  endpoints.
- Staff directory readable by `content:write` or by non-managers.
- Owner-facing changes to prescriptions, catalog, publishing, newsletter, or
  clinic content.
- Analytics, charts, or metrics not returned by the API.
- Phase 7 chat refactor, full UI-state polish, and broader accessibility audit.

---

## 4. API behavior relied on and documented gaps

### 4.1 Relied-on API behavior and companion changes

**Prescriptions (existing API):**

- `GET /prescriptions/queue` requires `rx:review`; filters `status`
  (`pending|queried`, omitted returns both open states), `limit` (1-100),
  `cursor`. Rows are `PrescriptionRequestDto`
  (`id, orderId, orderItemIds, userId, petId, veterinarianUserId, status,
  ownerNote, requestedAt, decidedAt, decidedBy, createdAt`) plus optional
  `petName`, `clientName`.
- `GET /prescriptions/{id}` requires `rx:review`; returns
  `PrescriptionRequestDetailDto` adding `pet { id, name }`, optional
  `client { id, displayName }`, `decisions[]` (`id, prescriptionRequestId,
  decision approve|reject|query, reasonCode, reasonText, decidedBy, decidedAt`),
  optional `responses[]` (`id, prescriptionRequestId, userId, body, createdAt`),
  and `latestResponseAt`. It appends a `viewed` row to
  `pharmacy.rx_audit_log` (with requestId correlation).
- Decisions: `POST /prescriptions/{id}/approve` body `{ note? <=1000 }`;
  reject/query body `{ reasonCode? <=64, reasonText 1-2000 }`. Responses return
  `PrescriptionRequestDto`. Endpoints are wrapped with
  `IdempotencyInterceptor` (`rx-approve`, `rx-reject`, `rx-query`); optional
  `Idempotency-Key` header replays identical requests and returns
  `IDEMPOTENCY_CONFLICT` on same key/different body (409). State errors return
  `409 STATE_CONFLICT`; non-veterinarian sessions with `rx:review` receive
  `403 PRESCRIBER_REQUIRED`. Terminal states never reopen.
- Audit table `pharmacy.rx_audit_log` already exists with columns `id,
  prescription_request_id, actor_user_id, action, detail_json, request_id,
  created_at`, index on `(prescription_request_id, created_at)`, and an
  append-only trigger refusing UPDATE/DELETE. Existing writes are `viewed`,
  `decision_recorded`, and `client_responded`; repository type also allows
  `queue_claimed`, `exported`.

**Companion API change A - prescription audit read:**

- Add `GET /api/v1/prescriptions/{id}/audit?limit=&cursor=` under
  `rx:review` (controller-level permission already applies). Returns
  `{ data: PrescriptionAuditEntryDto[], meta: { pagination: { limit, cursor,
  hasMore } } }`, newest-first by `createdAt` (with stable tiebreaker).
- Entry shape: `id` (prefixed audit id; add a prefix to the entity catalogue
  if not already present), `prescriptionRequestId` (`rx_`), `actorUserId`
  (`usr_`), `action` (string), `details` (mapped from `detail_json`, JSON
  value or `null`), `requestId` (string or `null`), `createdAt` (ISO string).
- Missing/unknown prescription id returns 404 consistent with detail; audit
  read never appends an audit row and never mutates state. Query defaults and
  cursor semantics reuse the shared pagination helpers (`limit` 1-100, default
  20 or existing list default chosen consistently; document it in OpenAPI).
- Repository/service read method added on `RxAuditRepository`/pharmacy facade
  with keyset pagination; no schema migration.
- Known actions for UI labels: `viewed`, `decision_recorded`, `queue_claimed`,
  `exported`, `client_responded`; unknown actions render raw code.
- Update API tests (permission denied without `rx:review`, unknown id,
  ordering, pagination, empty list, JSON details, no audit append on audit
  read, detail read still appends `viewed`) and docs/OpenAPI.

**Companion API change B - content publish permission hardening:**

- **Articles** (`Publishing`):
  - Remove `status` from `UpdateArticleDto`; `PATCH /articles/{id}`
    (`content:write`) edits content/metadata only and no longer emits
    publish/unpublish events. Strict validation rejects `status` with 400
    `VALIDATION_FAILED`. Slug edits still update slug history via the existing
    repository path.
  - Keep `POST /articles/{id}/publish` and `POST /articles/{id}/unpublish`
    under `content:publish` (existing behavior: publish is idempotent when
    already published and runs image `assertPublishable`; unpublish is
    idempotent no-op when not published, sets `draft`, emits
    `ArticleUnpublished` with reason `draft` only when leaving published).
  - Add `POST /articles/{id}/archive` and `POST /articles/{id}/restore` under
    `content:publish`, returning `ArticleDetailDto`. State machine:
    - publish: `draft -> published` (image gate + `ArticlePublished` event);
      `published -> published` idempotent no-op with no event;
      `archived -> 409 STATE_CONFLICT` (restore first).
    - unpublish: `published -> draft` (`ArticleUnpublished` reason `draft`);
      `draft -> draft` no-op; `archived -> 409 STATE_CONFLICT`.
    - archive: `draft|published -> archived` (`ArticleUnpublished` reason
      `archived` only when leaving published); `archived -> archived` no-op.
    - restore: `archived -> draft`; `draft -> draft` no-op; `published -> 409
      STATE_CONFLICT`. Restore never auto-publishes.
    Slug history rows are preserved across archive/restore; no migration.
- **Services and staff profiles** (`Clinic Content`): remove `published` from
  `AdminCreateServiceDto`, `AdminUpdateServiceDto`,
  `AdminCreateStaffProfileDto`, `AdminUpdateStaffProfileDto`; handlers already
  force drafts on create (`published: false`). Keep existing
  publish/unpublish/archive endpoints under `content:publish`. Archive remains
  an unpublish alias (no archived state or restore endpoint is added).
- **Documents** (`Clinic Content`): add `POST /admin/documents/{id}/publish`
  and `POST /admin/documents/{id}/unpublish` under `content:publish`, returning
  `AdminDocumentDto`; publish sets `published: true` (idempotent when already
  true) and unpublish sets `published: false` (idempotent when already false),
  both audited like other content mutations and 404 for missing/soft-deleted
  documents. Remove `published` from `AdminCreateDocumentDto` and
  `AdminUpdateDocumentDto`; new documents start unpublished (`published:
  false`); metadata update no longer changes publication; file replacement
  keeps the current publication state.
- **Products** (`Commerce`, same hardening): remove `published` from
  `AdminCreateProductDto` and `AdminUpdateProductDto`; create always stores a
  draft (`published: false`, `catalogStatus: "draft"`), update no longer
  interprets a `published` alias (catalog status changes only through existing
  `submit-review`, `publish`, `unpublish`, `archive`, `restore` endpoints with
  `catalog:write` / `catalog:publish` / `catalog:restore` permissions). Strict
  validation rejects `published` with 400. Legacy variant maintenance fields on
  `PATCH /admin/products/{id}` remain for API compatibility but are not exposed
  by the frontend; variant work uses dedicated variant routes.
- Update API docs, hand-authored domain contract docs (`pharmacy.yaml`,
  `publishing.yaml`, `clinic-content.yaml`, `commerce.yaml` as applicable),
  generated `openapi/openapi.json`, service/controller tests, and add
  permission tests proving write-only roles cannot perform status transitions
  and write DTOs reject removed fields.

**Catalog admin (existing API relied on):**

- Product list `GET /admin/products` (`catalog:write`) filters `status`, `type`,
  `category`, `q`, `published`, `hasBlockers`, `limit`, `cursor`; response rows
  are `AdminProductSummaryDto` (`id, name, slug, productType, catalogStatus,
  published, category, fromPrice, currency, variantCount, primaryImage,
  blockerCount, updatedAt`). `GET /admin/products/sellability-report` returns
  `CatalogSellabilityReportItemDto` pages (`productId, name, slug,
  catalogStatus, blockers`).
- `GET /admin/products/{id}` returns `AdminProductDetailDto` extending
  `ProductDetailDto` with `catalogStatus, publishedAt, archivedAt,
  reviewRequestedAt, downloadFiles, blockers` (and inherits `published`,
  `facets`, `variants`, `media`, `options`, `members`, `slots`). Public
  `ProductDetailDto` lacks blockers; the frontend only uses admin detail after
  create/update because `POST /admin/products` and `PATCH /admin/products/{id}`
  return `ProductDetailDto`.
- Product create/update DTO fields (after removing `published`): `name <=200`,
  `slug?`, `summary? <=500`, `categoryId`, `productType` in
  `simple|variable|grouped|external|composite`, `isVirtual?`, `isDownloadable?`,
  `pricingMode? fixed|sum`, `externalUrl?` URL, `buttonText? <=120`,
  `requiresPrescription?`, `requiresPetClaim?`, `featured?`, `descriptionMd? <=2000`.
- Catalog status transitions (server authority):
  - `submit-review` (`catalog:write`): `draft -> in_review`; already
    `in_review` returns the detail idempotently; any other state returns
    `409 INVALID_CATALOG_TRANSITION`.
  - `publish` (`catalog:publish`): already `published` returns
    `{ product, blockers: [] }`; `archived` returns `409
    INVALID_CATALOG_TRANSITION`; `draft` returns `409 INVALID_CATALOG_TRANSITION`
    with review-required message when `config.catalog.reviewRequired`; otherwise
    evaluates sellability and returns `422 PRODUCT_NOT_SELLABLE` with blockers
    when any exist, else publishes and returns `{ product, blockers: [] }`.
  - `unpublish` (`catalog:publish`): only from `published`, else `409
    INVALID_CATALOG_TRANSITION`; moves to `draft` and clears `publishedAt`.
  - `archive` (`catalog:publish`, optional `reason <=500`): any non-archived
    state -> `archived`; already archived returns detail idempotently.
  - `restore` (`catalog:restore`, optional `note <=500`): only `archived` ->
    `draft`; otherwise `409 INVALID_CATALOG_TRANSITION`.
- Variants: create (`name <=200, sku <=120, price` decimal; optional
  `compareAtPrice?`, `currency? <=3`, `stockQuantity? >=0`,
  `lowStockThreshold? >=0`, `weightGrams? >=1`, `isDefault?`, `active?`,
  `optionValueIds?[]`), patch (same fields optional, with `compareAtPrice`,
  `lowStockThreshold`, `weightGrams` nullable), deactivate (optional
  `reason <=500`), stock adjustments (`{ mode: delta | absolute, quantity:
  integer, reasonCode: restock|adjustment|damage|correction|initial|sale|return,
  note? <=500, allowBelowReserved? }`), stock movements (`limit`, `cursor`;
  rows `id, variantId, delta, resultingQuantity, reasonCode, note, actorUserId,
  createdAt`) — all under `catalog:write`; product/variant mutations are audited
  by the API.
- Options: `PUT /admin/products/{id}/options` replaces the whole options array
  (`{options:[{name <=120, position?, values:[{value <=120, position?}]}]}`)
  and fails `VARIANT_OPTIONS_IN_USE` when variants already link option values.
- Composite structures: slots create/update/delete; slot options
  create/update/delete (update supports nullable `variantId` and
  `priceOverride`); grouped members `PUT /admin/products/{id}/members`.
- Download files: create returns a download-file record with presigned
  `uploadUrl`/`uploadExpiresIn`; update supports `fileName`/`sortOrder`;
  delete; list endpoint exists. There is no verify/confirm endpoint.
- Media: `request-upload` creates a pending media row and returns
  `{ id, objectKey, uploadUrl, expiresIn }`; PUT bytes to the URL; `confirm`
  validates and marks ready; PATCH supports `altText`, `decorative`,
  `sortOrder`, `isPrimary`; DELETE removes. A generic register endpoint exists
  but is not needed by the UI flow.
- Categories: `GET/POST/PATCH/DELETE /admin/product-categories` under
  `catalog:write`; admin tree rows include `productCount` and `children`;
  delete accepts optional `{ reassignToCategoryId? }`.
- Facets: `GET/POST/PATCH/DELETE /admin/catalog-facets` under `catalog:write`;
  types `pet_type`, `life_stage`, `health_condition`; product assignment is
  `PUT /admin/products/{id}/facets { facetIds }`.

**Publishing and newsletter admin (existing API relied on):**

- `GET /admin/articles` (`content:write`) filters `status`
  (`draft|published|archived`), `q`, `category`, `tag`, `limit`, `cursor`;
  `GET /admin/articles/{id}` returns `ArticleDetailDto` (`bodyMd`, `seo`,
  `related[]`, `images[]`; no slug history). `DELETE /admin/articles/{id}`
  (`content:delete`) hard-deletes never-published articles only.
- Article create `POST /articles` (`content:write`) has no status field; update
  `PATCH /articles/{id}` has fields listed in the BFF table (status removed by
  companion change). Public `GET /articles/redirects` returns published
  redirects `{ oldSlug, canonicalSlug }[]`; admin reads have no slug-history
  field.
- Article images under `/admin/articles/{id}/images*` (`content:write`):
  list returns `ArticleImageDto[]`; request-upload returns ticket
  `{ id, objectKey, uploadUrl, expiresIn }` (role `cover|inline`; requesting a
  cover upload replaces the active cover server-side); confirm validates and
  marks ready; PATCH updates `altText`, `caption`, `decorative`, `sortOrder`;
  DELETE soft-deletes image and renditions. Publish gate (`assertPublishable`)
  requires all images ready with alt text or decorative flag.
- Categories/tags: public `GET /categories`, `GET /tags`; create/patch live on
  `POST/PATCH /categories` and `/tags` (`content:write`); delete lives on
  `DELETE /admin/categories/{id}` and `/admin/tags/{id}` (`content:delete`).
- Newsletter: `GET /admin/newsletter/subscribers` (`content:write`) filters
  `status`, `q` (email search), `source`, `from`, `to`, `limit`, `cursor`;
  response `{ data: NewsletterAdminSubscriberDto[], meta: { counts: { pending,
  confirmed, unsubscribed, total }, pagination: { limit, cursor, hasMore } } }`.
  Row fields: `id, email, status, source, consentedAt, confirmedAt, createdAt`.
  Export `GET /admin/newsletter/subscribers/export` accepts the same filters
  without pagination, requires `content:write`, is audited
  (`newsletter.subscribers.export`), returns `text/csv; charset=utf-8` with
  `Content-Disposition: attachment; filename="newsletter-subscribers.csv"` and
  `Cache-Control: no-store`; audit filters redact `q`. Both are mounted under
  `/api/v1/admin/newsletter/subscribers`.

**Clinic content (existing API relied on, plus companion changes):**

- Services `/admin/services*` (`content:write` reads/writes, `content:publish`
  transitions, `content:delete` delete): list filters `status`, `q`, `category`,
  `limit`, `cursor`; get/create/patch; publish/unpublish/archive; delete.
  Publish gate requires ready image with alt text or decorative flag and
  returns `MEDIA_NOT_READY` / `MEDIA_ALT_TEXT_REQUIRED`. Image endpoints:
  request-upload (ticket `{ id, objectKey, uploadUrl, expiresIn }`), confirm,
  PATCH `{ altText?: string|null, decorative? }`, DELETE. Create DTO fields:
  `name <=200, slug?, summary <=1000, descriptionMd? <=5000, baselinePrice?
  decimal, currency? <=3, category <=40, featured?, requiresAppointment?,
  sortOrder? >=0`; update mirrors optional/nullable fields; `published`
  removed by companion change. Archive equals unpublish.
- Staff profiles `/admin/staff-profiles*` (`content:write` reads/writes,
  `content:publish` transitions, `content:delete` delete): list filters
  `status`, `q`, `limit`, `cursor`; get/create/patch; publish/unpublish/archive;
  delete. Create requires `userId, displayName <=200, title <=200` plus
  optional slug, arrays (`credentials`, `accreditations`, `specialisms`),
  `bioMd <=5000`, `sortOrder >=0`; update mirrors optional fields; `published`
  removed. Slug is locked while published (`STAFF_SLUG_LOCKED`); duplicate
  profile returns `STAFF_PROFILE_EXISTS`; duplicate slug returns
  `STAFF_SLUG_TAKEN`. Photo endpoints mirror service image endpoints; publish
  gate checks photo readiness/alt text.
- Documents `/admin/documents*` (`content:write` reads/writes,
  `content:publish` new transitions, `content:delete` delete): list has only
  `limit`, `cursor`; presign accepts `fileName, mimeType, byteSize` and allows
  PDF only (`MEDIA_TYPE_NOT_ALLOWED`, `MEDIA_TOO_LARGE`), returning
  `{ objectKey, uploadUrl, expiresIn }`; create registers version 1 with
  `title, slug?, description?, category?, objectKey, mimeType, byteSize` (no
  `published` after companion change); metadata PATCH supports nullable
  `description`/`category` (no `published`); replace archives previous version
  and keeps publication state; versions endpoint returns version rows; delete
  is soft-delete. No per-document GET endpoint; list rows include `versions` and
  full `AdminDocumentDto` shape.
- Staff account linking: `CreateStaffAccountDto` / `UpdateStaffAccountDto`
  expose `staffProfileId` (update accepts `null` to unlink; `staff:admin`).

**Permissions (API ROLE_PERMISSIONS):**

- `practice_manager`: all staff permissions including `rx:review`,
  `catalog:write`, `catalog:publish`, `catalog:restore`, `content:write`,
  `content:publish`, `content:delete`, `staff:admin`, `audit:read`,
  `care:write`, `orders:read`, `orders:write`, `ops:read`, `ops:alerts`,
  `ops:inbox`, `ai:admin`.
- `veterinarian`: `rx:review`, `care:write`, `ai:admin`, `content:write`,
  `orders:read` (can review prescriptions and decide because of the veterinarian
  role; can edit content drafts and use `content:write` pages such as article,
  taxonomy, newsletter list/export, services, staff profiles, and documents,
  but cannot publish/delete content or access catalog admin; the frontend
  mirrors API permissions exactly).
- `vet_technician`: `care:write`, `content:write`, `orders:read`,
  `orders:write` (content drafts and `content:write` pages only; no rx, no
  catalog, no publish/delete).
- `receptionist`: `ops:read`, `ops:alerts`, `care:write`, `orders:read`,
  `orders:write` (no new Phase 6 workspaces).
- Frontend `STAFF_PERMISSIONS` must add:
  `rxReview: "rx:review"`, `catalogWrite: "catalog:write"`,
  `catalogPublish: "catalog:publish"`,
  `catalogRestore: "catalog:restore"`,
  `contentPublish: "content:publish"` (keeping existing entries). Nav and page
  guards use these constants; BFF checks use the same permission strings.

### 4.2 Gaps and how the UI avoids faking them

| Gap | UI handling |
|---|---|
| Prescription detail lacks order lines, prescriber identity/name, contact details, and medical history despite the OpenAPI summary mentioning patient history/prescriber context | Render only returned fields (`pet {id,name}`, optional `client`, IDs such as `veterinarianUserId`, decisions/responses). Optionally enrich order/pet/history via existing staff BFF routes when the session has `orders:read`/`care:write`; if unavailable or failing, omit the section with an honest note and never block primary detail or fabricate names/clinical data |
| Prescription queue has only `pending|queried` filter, no counts, no latest-activity field, and no realtime | Offer only status filter and cursor paging; detail shows `latestResponseAt` only when returned; explicit refresh buttons; no polling or invented timestamps/counts |
| No prescription audit read endpoint before companion change; existing repository writes only `viewed`, `decision_recorded`, `client_responded` while `queue_claimed`/`exported` are allowed in the type | Deliver `GET /prescriptions/{id}/audit` in companion change; label all five known actions with raw fallback; never claim export functionality; explicit Refresh only; audit read does not append (detail read still appends `viewed`, explained in UI copy) |
| Non-veterinarian staff with `rx:review` (practice_manager) can read the queue/detail but cannot decide | Hide decision form for non-veterinarian roles, show plain read-only explanation, map `403 PRESCRIBER_REQUIRED` inline if attempted; no fake disabled form submission |
| Admin article detail has no slug history; public redirects expose only published articles | Show current slug and a redirects panel from `GET /articles/redirects` filtered to `canonicalSlug === current slug`; for non-published articles show an explicit note that admin slug history is not exposed; no fabricated history rows |
| Article cover is stored as `coverObjectKey` separate from image gallery; image DTO has no `objectKey` | Image manager handles gallery uploads via image endpoints; `coverObjectKey` is shown as a validated optional advanced field (string <=500) with helper text explaining it is a storage object key returned by an upload ticket; no fake cover picker or preview beyond returned `coverUrl` |
| No download-file verify/confirm endpoint and create returns a file record plus upload URL before bytes exist | PUT bytes to the returned presigned URL; show an honest "upload bytes, no separate verification status exists" notice; on PUT failure keep the record visible with retry/delete and never claim verified status |
| No product delete, variant delete (deactivate only), stock-movement reversal, or buy-box preview; options replace whole array and fail while variants link values | Offer only supported actions; confirm destructive replacements; map `VARIANT_OPTIONS_IN_USE` and blockers inline; no invented preview or reversal controls |
| Public `ProductDetailDto` lacks blockers; only admin detail/422 carry blockers | Always render blockers from admin detail or `PRODUCT_NOT_SELLABLE` response; never infer blockers from public data |
| Product create/update previously accepted `published` allowing permission bypass | Companion API removes `published`; UI never sends status in create/update; dedicated status endpoints with permission gates and server validation |
| Newsletter API has no subscriber mutations, no CSV preview, and export has no pagination | List/filter/counts/export only; export downloads filtered CSV via blob; no fake edit/unsubscribe buttons; counts shown as returned |
| Clinic services/staff profiles archive is only an unpublish alias with no archived state or restore endpoint; publish gate needs ready image/alt text | Label action "Archive (unpublish)" with explanation; republish via publish when server allows; surface `MEDIA_NOT_READY`/`MEDIA_ALT_TEXT_REQUIRED` from API and link to image section; no restore button or fake archived badge |
| Documents have no per-item GET, no filters on admin list, PDF-only, and no upload verification record | Use paginated list rows plus `/documents/{id}/versions` for version history; no detail route or fake search filters; validate PDF client-side and surface API type/size errors; show upload prerequisites and errors honestly |
| Staff profile create requires `userId`, but `content:write` roles cannot list staff accounts (only `staff:admin`) | Managers use the existing `/api/staff/accounts` picker; non-managers get a validated `usr_` ID input with copy explaining a manager can provide the ID; no invented directory; map `STAFF_PROFILE_EXISTS` |
| Staff profile slug is locked while published | Disable/annotate slug edit when published and map `STAFF_SLUG_LOCKED`; server remains authority |
| Rx seed reset cannot mutate append-only decisions/audit due to DB trigger and FK restrict | Fixture seed reuses an existing pending fixture request or creates a fresh pending request on the fixture order when none is pending; never disables triggers, deletes audit/decisions, or alters unrelated data |
| PDF/upload byte flows and CSV export can leak data if logged or rendered unsafely | Shared safe presigned-PUT helper; validate URLs; blob-based CSV download; never log emails, CSV, or signed URLs; render JSON details as escaped text |

### 4.3 Contract sync

- Companion API changes alter OpenAPI: new prescription audit path/schema,
  article archive/restore paths, `status` removed from `UpdateArticleDto`,
  document publish/unpublish paths and `published` removed from
  service/staff-profile/document/product create/update DTOs, `published`
  removed from product create/update DTOs, and idempotency/audit response
  shapes.
- Order of operations: implement API companion changes and run
  `pnpm openapi:export` in `ruby-veterinary-api` to regenerate
  `ruby-veterinary-docs/openapi/openapi.json`; in the frontend run
  `pnpm contract:sync` to refresh `contracts/openapi.json` and
  `src/types/api/openapi.d.ts`; `pnpm contract:check` must pass with no drift.
- Many request-body DTO schemas in the generated contract remain weak/empty;
  feature Zod schemas remain the runtime validation source and must mirror the
  API class-validator constraints (lengths, regexes, enums, nullability,
  numeric bounds, strict unknown-field rejection).
- No database migration accompanies the companion changes; OpenAPI and docs
  updates are required for the new/changed endpoints and permissions.

---

## 5. Frontend architecture and data flow

### 5.1 Feature ownership and boundaries

- **`prescriptions`** owns the review queue, detail, decisions, optional
  enrichment composition, audit trail, and all prescription BFF handlers and
  schemas.
- **`catalog-admin`** owns products, sellability report, variants/stock,
  options, media, composite slots, grouped members, download files, categories,
  and facets, plus their BFF handlers.
- **`publishing-admin`** owns staff articles, article images, redirects panel,
  article taxonomy, and newsletter subscribers/export, plus their BFF handlers.
  Public `publishing` feature code stays owner-facing and unchanged except
  shared-type reuse within its own boundary; staff code lives in the new
  feature.
- **`clinic-content`** keeps public clinic reads and Phase 5 clinic settings
  intact and adds admin services, staff profiles/photos, and documents/versions
  under separate admin modules and handlers (`server.ts` exports admin loaders;
  `index.ts` exports client-safe admin components/schemas).
- **`staff-accounts`** extends account forms/detail with profile linking using
  the existing account BFF routes; the profile picker calls
  `/api/staff/content/staff-profiles` over HTTP (no cross-feature imports).
- **App-level shell/navigation** (`src/app/_components/staff-nav-items.ts`,
  `staff-shell.tsx`, `staff-nav.tsx`) adds nav groups using permission
  constants; it imports only client-safe shared/auth exports.
- **`shared/`** additions stay generic: permission constants, safe
  presigned-upload helper (`shared/lib/signed-upload.ts`), shared date/byte/
  money formatters already present. `shared/` never imports features.
- Boundary enforcement: `pnpm boundaries` must pass; no deep imports across
  features, no client-to-server imports.

### 5.2 Staff shell, permissions, and navigation

- Extend `STAFF_PERMISSIONS` and `STAFF_NAV_GROUPS` as listed in section 3.1.
  Existing Phase 5 role visibility stays intact; new groups only appear when
  the session has the permission.
- Every new page calls `requireStaffPermissionPage(path, permission)` before
  loading data. Detail/action sub-permissions (`catalog:publish`,
  `catalog:restore`, `content:publish`, `content:delete`, decision role
  `veterinarian`) are resolved server-side with `getPagePermission` and passed
  to client components; BFF handlers re-check independently.
- Non-veterinarian staff with `rx:review` retain access to prescription queue
  and detail but never see decision controls; if a forbidden action returns
  403, the client shows an inline denied/role explanation without pretending
  success.
- `/staff` adaptive home shortcuts automatically include new workspaces through
  `staffWorkspaceLinks` (filtered by permission); no new dashboard metric is
  invented for catalog/content/Rx.
- Client components handle 401 (existing session-expired patterns), 403
  (inline denied/read-only), 404 (neutral not-found), 409/422 (inline errors),
  and 5xx/network retry states consistently with Phase 5.

### 5.3 Prescriptions workspace

**Queue (`/staff/prescriptions`):**

- Server/client loader calls `GET /api/staff/prescriptions` with URL-driven
  `status` (`pending|queried`, optional) and cursor pagination (`Load more` or
  cursor navigation consistent with existing staff lists). Show empty, loading,
  and error states; refresh control; no polling.
- Rows show ID, status badge, `petName`/`petId`, `clientName`/`userId`, owner
  note (truncated), requestedAt, decidedAt/decidedBy when present, and link to
  detail. Missing optional names are omitted, not fabricated.

**Detail (`/staff/prescriptions/[id]`):**

- Load `GET /api/staff/prescriptions/{id}` as the primary source. Show status,
  pet `{id, name}`, optional client `{id, displayName}`, IDs
  (`orderId`, `orderItemIds`, `veterinarianUserId`, `userId`), `ownerNote`,
  timestamps, `latestResponseAt`, decisions timeline, and owner responses.
- Optional enrichment sections run client-side only when the session has the
  permission:
  - `orders:read`: fetch `/api/staff/orders/{orderId}` to show order status,
    totals, and items;
  - `care:write`: fetch `/api/staff/pets/{petId}` and
    `/api/staff/pets/{petId}/medical-history` for pet summary and history
    metadata.
  Each section has an independent loading/error state; on 403/404/5xx omit the
  section with a short explanation (e.g. "Order details are unavailable for
  this account") and keep the primary request usable. Never call a non-existent
  prescription-specific order/history route.
- **Decision form:** shown only when `session.roles` includes `veterinarian`
  and request status is `pending` or `queried`; otherwise show read-only state
  (terminal states explain decisions are final; non-veterinarian reviewers see
  "Only a veterinarian can decide on prescription requests").
  - Decision selector `approve | reject | query`; fields change accordingly:
    approve optional note <=1000; reject/query required reasonText 1-2000 and
    optional reasonCode <=64.
  - Generate an `Idempotency-Key` (UUID) per decision intent (request ID +
    decision + payload). Reuse the same key for retries of identical input
    after network/5xx errors; rotate on any field/decision edit or after a
    completed attempt/new intent. On success or `STATE_CONFLICT`, refresh
    detail and audit; discard the key. On `IDEMPOTENCY_CONFLICT`, show inline
    message and require refresh/review before a new attempt.
  - Submit to the matching `/api/staff/prescriptions/{id}/approve|reject|query`
    BFF route with the header. The BFF requires the header, validates body
    strictly, and forwards key unchanged.
  - Map `PRESCRIBER_REQUIRED`, `STATE_CONFLICT`, `IDEMPOTENCY_CONFLICT`, 404,
    validation, and network failures inline; disable double-submit while in
    flight; keep form input on transient failures.
- **Audit panel:** fetch `GET /api/staff/prescriptions/{id}/audit` (first page
  newest-first) on load and after decision outcomes; explicit **Refresh**
  button only, no polling/focus listeners. Render each row's action label via a
  map (`viewed` -> "Viewed", `decision_recorded` -> "Decision recorded",
  `queue_claimed` -> "Queue claimed", `exported` -> "Exported",
  `client_responded` -> "Client responded") with raw code fallback, timestamp,
  `actorUserId`, `requestId`, and escaped pretty-printed `details` JSON
  (collapsible). Cursor "Load more" for older rows. Explain that viewing detail
  appends a `viewed` entry while refreshing audit does not create one, and that
  `viewed` entries reflect detail reads.

### 5.4 Catalog admin workspace

**Product list (`/staff/catalog`):**

- URL-driven filters `status`, `type`, `category`, `q`, `published`,
  `hasBlockers` plus cursor; serialize only provided values. Rows show name,
  type, catalog status, published flag, category, from price/currency,
  variant count, primary image thumbnail (only if URL returned and safe),
  blocker count, updatedAt. Clear/apply controls; empty/loading/error states.
- Sellability report panel/tab loads
  `/api/staff/catalog/products/sellability-report` with cursor, showing
  product link, status, and blockers list. Read-only; no invented debt counts.
- Create link opens `/staff/catalog/new`.

**Create draft shell (`/staff/catalog/new`):**

- Form picks product type (`simple|variable|grouped|external|composite`) and
  collects shell fields from create schema: name, slug, summary, categoryId
  (from category tree), flags (`isVirtual`, `isDownloadable`), pricingMode
  (`fixed|sum`), externalUrl/buttonText (shown for external context per API),
  requiresPrescription, requiresPetClaim, featured, descriptionMd. No publish
  control and no `published` field; explain creation always starts as draft.
- Submit `POST /api/staff/catalog/products`; on success navigate to
  `/staff/catalog/[id]`; map field validation errors inline.

**Product workspace (`/staff/catalog/[id]`):**

- Load `GET /api/staff/catalog/products/{id}`; refresh after every mutation.
  Header shows name, type, catalog status, published flag, blocker count, and
  status actions. Compose URL/state tabs or sections: Overview, Variants &
  stock, Options, Media, Structures (slots/members), Download files, Facets.
- **Status actions:** render based on API timestamps/status and session
  permissions, showing every button the API might reject with inline API
  errors rather than duplicating state rules:
  - `submit-review` (`catalog:write`) for `draft`;
  - `publish` (`catalog:publish`) with optional note <=500; response
    `{ product, blockers }` refreshes product; 422 `PRODUCT_NOT_SELLABLE`
    renders returned blockers; 409 `INVALID_CATALOG_TRANSITION` renders the
    API message (for example review required, archived, or wrong state) and
    refreshes detail;
  - `unpublish` (`catalog:publish`) when `published`;
  - `archive` (`catalog:publish`) with optional reason <=500 and confirm;
  - `restore` (`catalog:restore`) with optional note <=500 when archived;
  - always render current `blockers` from admin detail (code/message) with no
    local invention; map state conflicts inline and refresh.
- **Overview:** edit product shell fields via PATCH (strict schema without
  `published` or legacy variant fields); after save refetch admin detail
  because PATCH returns `ProductDetailDto`; show returned timestamps
  (`publishedAt`, `archivedAt`, `reviewRequestedAt`, `updatedAt` if present).
- **Variants & stock:** list variant fields returned by detail; create variant
  form; edit variant form; deactivate with confirmation and optional reason
  <=500; stock adjustment form
  with mode (`delta|absolute`), integer quantity, reason code select (7
  values), optional note <=500, `allowBelowReserved` checkbox; stock movements
  panel via `/api/staff/catalog/variants/{id}/stock-movements` with cursor and
  fields (`delta`, `resultingQuantity`, `reasonCode`, `note`, `actorUserId`,
  `createdAt`). Refresh product detail and movements after adjustments; map
  stock conflicts inline.
- **Options:** editor for ordered options and values (name/value <=120,
  positions >=0); save uses whole-array `PUT`; clear warning that replacement
  is rejected with `VARIANT_OPTIONS_IN_USE` once variants link option values;
  refresh detail on success/error.
- **Media:** gallery from `detail.media`/images with ready state, primary flag,
  alt/decorative, sort order. Upload flow: request-upload -> validate URL ->
  PUT file via shared signed-upload helper with progress -> confirm -> refresh.
  On PUT/confirm failure keep the pending row visible via refresh and show
  retry/delete; edit metadata PATCH; set primary; delete with confirm; map
  media type/size errors.
- **Structures:** for composite products, manage slots (create/edit/delete)
  and slot options (product/variant pickers, quantity, priceOverride,
  sortOrder); for grouped products, replace members via `PUT members` with
  product picker (in-feature product search using the catalog list endpoint),
  defaultQuantity, sortOrder. Pickers load variant options from selected
  product admin detail; no fake inline entities.
- **Download files:** list from detail or download-files endpoint; create form
  (`fileName`, `fileSizeBytes`, `mimeType`) -> API returns record + upload URL
  -> validate URL and PUT bytes via signed-upload helper -> refresh list; show
  honest notice that no verify endpoint exists; edit fileName/sortOrder;
  delete with confirm.
- **Facets:** load all facets from `/api/staff/catalog/facets`, group by
  `facetType`; multi-select current facet IDs and save `PUT facets`; refresh
  detail.
- **Categories (`/staff/catalog/categories`):** tree with productCount;
  create/edit form (name, slug, description, parent select, sortOrder); delete
  confirm with optional reassignment target select; map in-use/validation
  errors; refresh tree.
- **Facets (`/staff/catalog/facets`):** filter by type; create/edit form
  (type on create, value, slug, sortOrder, active); delete confirm; refresh.

### 5.5 Publishing and newsletter workspace

**Article list (`/staff/publishing`):**

- URL-driven filters `status`, `q`, `category`, `tag`, cursor; rows show title,
  slug, status, category, tags, author, publishedAt, updatedAt. Links to
  create, taxonomy, newsletter, and editor. No fabricated workflow states.

**Article create/edit (`/staff/publishing/new`, `/staff/publishing/[id]`):**

- Form fields mirror article DTOs: title 1-200, slug (kebab-case), excerpt
  <=500, bodyMd 1-200000, category select (from category list), tags
  multi-select max 20, related articles multi-select max 10 (search/select from
  admin article list), author profile select (from staff profiles list),
  SEO fields (`metaTitle <=200`, `metaDescription <=500`, `canonicalPath
  <=500`, `noIndex`). Optional advanced `coverObjectKey` with helper text per
  gap note. No status field; create posts to `/api/staff/publishing/articles`,
  edit PATCHes metadata/body and never sends `status`.
- Show current slug and save behavior; explain slug change creates a redirect
  for previously published slugs as exposed by the redirects panel.
- **Status panel:** show status, publishedAt, createdAt/updatedAt; actions
  gated by `content:publish`: publish, unpublish, archive, restore with
  confirm where destructive; call dedicated endpoints; show API gate errors
  (`assertPublishable` media errors) inline and refresh detail/images. Delete
  gated by `content:delete` with confirm and note it only works for
  never-published articles; map conflicts inline.
- **Images manager:** load image array from `/api/staff/publishing/articles/{id}/images`;
  show each image's role, URL (safe), status (pending/ready), dimensions,
  alt/caption/decorative/sortOrder. Upload flow: request-upload (role
  cover/inline; warn cover upload replaces active cover server-side) -> PUT
  via signed-upload helper -> confirm -> refresh; on failure refresh pending
  row and allow retry/delete. Edit metadata PATCH; delete confirm. Explain
  publish requires ready images with alt text or decorative flag.
- **Slug redirects panel:** fetch `/api/staff/publishing/article-redirects`,
  filter rows where `canonicalSlug === article.slug`; display `oldSlug ->
  canonicalSlug`. If `status !== "published"`, show the gap note that only
  published redirects are exposed and admin detail has no slug-history field.
  Refresh after slug changes and status transitions.
- **Taxonomy (`/staff/publishing/taxonomy`):** category and tag lists from BFF
  GET routes with create/edit forms (`content:write`); delete confirm only
  with `content:delete`; usage conflicts mapped inline; refresh lists after
  mutations.

**Newsletter (`/staff/publishing/newsletter`):**

- URL-driven filters `status`, `q`, `source`, `from`, `to`; cursor list from
  `GET /api/staff/publishing/newsletter/subscribers`. Count cards show exact
  `meta.counts` (`pending`, `confirmed`, `unsubscribed`, `total`) with no
  invented deltas/trends. Rows show email, status, source, consentedAt,
  confirmedAt, createdAt.
- Export button builds the same query for
  `/api/staff/publishing/newsletter/subscribers/export`, fetches with session
  credentials, verifies `Content-Type` is CSV, reads blob, derives filename
  from `Content-Disposition` when safe or defaults to
  `newsletter-subscribers.csv`, triggers download with temporary anchor and
  revokes object URL; on JSON error envelope show inline error; disable while
  in flight; never log emails/CSV; explain export is audited by the API.

### 5.6 Clinic content workspace

**Services (`/staff/content/services`, `/staff/content/services/[id]`):**

- List with URL-driven `status`, `q`, `category`, cursor; rows show name,
  category, featured/requiresAppointment, published flag, price/currency,
  sortOrder, image state; create form on list page; success navigates/refreshes
  to detail. Fields from service DTOs (no `published`, no status); map
  `SERVICE_SLUG_TAKEN` and validation inline.
- Detail loads admin service; edit metadata via PATCH; image manager flow
  request-upload (altText/decorative) -> PUT via signed-upload -> confirm ->
  PATCH metadata or DELETE; status actions gated by `content:publish`: publish
  (surface `MEDIA_NOT_READY` / `MEDIA_ALT_TEXT_REQUIRED` from API, with link
  to image section), unpublish, archive labelled as unpublish behavior; delete
  `content:delete` confirm; refresh service after every action.

**Staff profiles (`/staff/content/staff-profiles`, `/staff/content/staff-profiles/[id]`):**

- List filters `status`, `q`, cursor; rows show displayName, title, slug,
  published, userId, photo state, sortOrder.
- Create form: fields displayName, title, slug, bioMd, credentials,
  accreditations, specialisms, sortOrder, and `userId`. If session has
  `staff:admin`, populate a picker from `/api/staff/accounts?status=active&limit=100`
  (with search/refresh as needed); otherwise show validated `usr_` ID input
  with helper copy that a practice manager can provide it. No fake directory.
- Detail loads admin profile; edit form disables/annotates slug while
  published (and maps `STAFF_SLUG_LOCKED`); photo manager same flow as service
  image; publish/unpublish/archive (`content:publish`) with photo gate errors
  mapped; delete (`content:delete`); refresh after actions.

**Documents (`/staff/content/documents`):**

- Paginated list from `GET /api/staff/content/documents` (no filters exposed
  beyond cursor; no per-document GET route). Each row shows title, slug,
  category, mimeType/byteSize (formatted), published flag, updatedAt, and
  expands/sections for metadata, file replacement, versions, publish actions,
  delete.
- Create flow: metadata form (title, slug, description, category) plus PDF
  file input (client checks `application/pdf` and size >=1); step 1 presign ->
  validate uploadUrl -> PUT via signed-upload helper -> step 2 create document
  with returned `objectKey/mimeType/byteSize`; no `published` field; explain
  new documents start unpublished; keep metadata/objectKey on failure so retry
  does not re-upload unnecessarily.
- Edit metadata PATCH (`title`, nullable description/category); replace flow
  presign -> PUT -> replace; explain previous version is archived and
  publication state is preserved.
- Versions panel fetches `/documents/{id}/versions` and lists version number,
  mimeType, size, createdAt; refresh after replace.
- Publish/unpublish buttons only with `content:publish`; delete only with
  `content:delete` and confirm; refresh list after mutations; map validation
  and conflict errors inline.

**Staff accounts profile linking (`/staff/staff-accounts`, extended):**

- In account detail/edit (existing `staff:admin` route), show current
  `staffProfileId` with link to `/staff/content/staff-profiles/[id]` when set.
- Add a profile picker loaded from `/api/staff/content/staff-profiles?limit=100`
  (and search/load more as needed), allowing set to `stf_...` or clear to
  `null`; submit via existing `PATCH /api/staff/accounts/[id]`; refresh account
  after save; map validation errors inline. No new account endpoints.

---

## 6. Route and file changes

```text
ruby-veterinary-web-frontend/
  src/shared/config/permissions.ts                  # add new permission constants
  src/shared/lib/signed-upload.ts                   # generic safe presigned-PUT helper (promote if needed)
  src/app/_components/staff-nav-items.ts            # new nav groups/items
  src/app/(staff)/staff/(protected)/
    prescriptions/page.tsx
    prescriptions/[id]/page.tsx
    catalog/page.tsx
    catalog/new/page.tsx
    catalog/[id]/page.tsx
    catalog/categories/page.tsx
    catalog/facets/page.tsx
    publishing/page.tsx
    publishing/new/page.tsx
    publishing/[id]/page.tsx
    publishing/taxonomy/page.tsx
    publishing/newsletter/page.tsx
    content/services/page.tsx
    content/services/[id]/page.tsx
    content/staff-profiles/page.tsx
    content/staff-profiles/[id]/page.tsx
    content/documents/page.tsx
  src/app/api/staff/
    prescriptions/...                               # queue, detail, decisions, audit
    catalog/...                                     # products, variants, stock, options, media, slots, members, downloads, facets, categories
    publishing/...                                  # articles, images, redirects, categories, tags, newsletter
    content/...                                     # services, staff-profiles, documents
  src/features/prescriptions/**                     # new
  src/features/catalog-admin/**                     # new
  src/features/publishing-admin/**                  # new
  src/features/clinic-content/**                    # extended admin modules/components
  src/features/staff-accounts/**                    # profile link extension
  contracts/openapi.json                            # contract:sync
  src/types/api/openapi.d.ts                        # generated
  e2e/staff-clinical.spec.ts                        # new Playwright spec
  tests/unit/*.test.ts, tests/components/*.test.tsx # new/updated suites

ruby-veterinary-api/
  src/modules/pharmacy-authorisation/...            # audit query handler/service/repo/DTO/controller/tests
  src/modules/publishing/...                        # remove status from update DTO/handler; archive/restore endpoints/tests
  src/modules/clinic-content/...                    # remove published fields; document publish/unpublish; tests
  src/modules/commerce/...                          # remove published from product create/update DTO/handlers; tests
  prisma/seed.ts                                    # pending prescription E2E fixture

ruby-veterinary-docs/
  implementations/frontend/phase-6-staff-clinical-catalog-content.md  # this plan + summary
  implementations/frontend/frontend-development-plan.md
  implementations/frontend/frontend-architecture.md
  api-specification.md
  implementations/product-coverage.md
  openapi/openapi.json                              # regenerated via openapi:export
  openapi/{pharmacy,publishing,clinic-content,commerce}.yaml  # if maintained contracts require edits
```

Notes:

- All protected pages stay dynamic through the staff layout/session and require
  their exact permission guard before fetching data.
- Next.js route conflicts/dynamic-render issues are checked with `pnpm build`;
  adjust within existing group conventions if needed and update architecture
  notes.
- API seed changes stay scoped to the prescription fixture; no unrelated seed
  behavior changes.

---

## 7. Testing and CI

### 7.1 API companion changes and seed fixture

- **Prescription audit endpoint tests:** permission matrix (`rx:review`
  required, 403 otherwise), 404 unknown/malformed id, newest-first ordering with
  stable tiebreaker, cursor pagination bounds/hasMore/nextCursor, empty list,
  JSON `details` mapping and nulls, audit read does not append a row, detail
  read still appends `viewed`, and DTO/OpenAPI schema assertions.
- **Content permission hardening tests:** article PATCH with `status` returns
  400; article publish/unpublish/archive/restore require `content:publish` and
  reject `content:write`-only roles; archive/restore state matrix, idempotent
  outcomes, event emission (`ArticlePublished` only on draft->published;
  `ArticleUnpublished` once when leaving published, with `draft` or `archived`
  reason), publish from archived 409, slug history preserved; service/staff
  profile create/update reject `published` and always start unpublished;
  document create/update reject `published`, new documents start unpublished,
  replacement preserves publication state, new publish/unpublish endpoints
  require `content:publish`, are idempotent/audited, and 404 for
  missing/soft-deleted; product create/update reject `published` and create as
  draft, catalog status endpoints enforce `catalog:write` (submit-review) vs
  `catalog:publish` (publish/unpublish/archive) vs `catalog:restore` (restore)
  with negative permission tests.
- Update existing API unit/integration tests and fixtures that relied on
  removed request fields (`published`/`status`); regenerate OpenAPI via
  `pnpm openapi:export` and run `pnpm openapi:check`; lint, test, build gates.
- **Pending prescription seed fixture (`prisma/seed.ts`):**
  - Owns a deterministic fixture identified by a stable order idempotency key
    (`seed:e2e-rx-fixture`) and a stable `ownerNote` marker on its
    `PrescriptionRequest`. Reuses seeded veterinarian Dr Ada
    (`ada@ruby-veterinary.example.com`), the seeded prescription product
    variant, and a dedicated/seeded owner + client + active pet so the queue
    and detail return names.
  - Ensures the fixture order (`hasRxLines` true, status
    `awaiting_prescription` or the API-consistent prescription-hold state) and
    its order item(s) exist idempotently; if the fixture needs its own order
    item row, upsert it via the fixture order rather than touching other seed
    data.
  - Because `pharmacy.prescription_decisions`, `pharmacy.rx_audit_log`, and
    `prescription_responses` are append-only by database trigger and
    `rx_audit_log`/`patient_associations` FKs restrict deletion of a request,
    seed never deletes or updates those rows. On each run: if the fixture order
    already has a `pending` fixture request, leave it as-is (idempotent); if
    none is pending (for example after Playwright approved it), create one new
    `PrescriptionRequest` in `pending` state on the fixture order with the
    stable marker and no decisions/responses/audit. This guarantees a fresh
    pending fixture after a run while preserving append-only history and never
    touching unrelated data. Log the fixture request id/marker summary.
  - Add/extend API seed tests or a verification script proving two consecutive
    seeds do not duplicate a pending fixture and a decided fixture yields
    exactly one new pending request next seed. Run `pnpm db:seed` twice and
    API regression gates (`lint`, `test -- --runInBand`, `build`,
    `openapi:export`, `openapi:check`).

### 7.2 Frontend unit/BFF tests (Vitest + MSW)

Add dedicated unit suites per feature covering:

- **Guards/nav:** permission constants/nav filtering for each role
  (veterinarian, vet_technician, receptionist, practice_manager); new pages
  redirect to `/staff/denied` without permission; adaptive home shortcuts;
  sub-permission props (`catalog:publish`, `catalog:restore`,
  `content:publish`, `content:delete`); veterinarian-only decision display.
- **BFF auth/permissions/CSRF:** every new handler returns 401 without staff
  session, 403 with wrong permission before calling upstream, enforces CSRF on
  mutations, validates IDs/query/body strictly (unknown fields rejected),
  forwards `Idempotency-Key` unchanged, rejects missing/invalid key on Rx
  decisions, preserves `no-store`, and maps upstream error envelopes.
- **Prescriptions:** queue filter/cursor serialization; detail validation;
  approve/reject/query body constraints (note length, required reasonText,
  reasonCode length); idempotency key reuse/rotation helper behavior; audit
  query/pagination; `PRESCRIBER_REQUIRED`, `STATE_CONFLICT`,
  `IDEMPOTENCY_CONFLICT` mapping; `products` etc. no invented fields.
- **Catalog admin:** create/update schemas reject `published` and legacy
  variant fields; status action permission/body schemas; variant create/patch
  schemas; stock adjustment enum/bounds; options replace shape;
  `VARIANT_OPTIONS_IN_USE`; slot/slot-option/member schemas; download file
  create/update/delete; media request/confirm/patch/delete; facets/categories
  schemas including nullable patch fields and delete reassignment body;
  blockers payload mapping from detail and 422 response.
- **Publishing admin:** article create/update schemas reject `status`; nullable
  fields; SEO/tag/related bounds; image request/patch schemas; redirects fetch
  and filter helper; taxonomy CRUD schemas and permission split
  (`content:write` vs `content:delete`); newsletter filter serialization,
  counts mapping, CSV BFF response passthrough/content-type/filename and JSON
  error handling.
- **Clinic content admin:** service create/update schemas reject `published`
  and validate decimal price/kebab slug; staff profile create/update schemas
  (no `published`, userId prefix) and `STAFF_SLUG_LOCKED`/`STAFF_PROFILE_EXISTS`
  mapping; photo/image request/patch schemas; document presign PDF-only,
  create/update reject `published`, replace/versions/publish/unpublish
  handlers and permission split; staff-account `staffProfileId` nullable
  validation.
- **Shared upload helper:** safe URL validation, PUT headers/content type,
  progress callbacks, abort/error behavior; `care` existing upload tests remain
  green after promoting the helper.

### 7.3 Frontend component tests (RTL)

Add component suites for every new screen/form using existing testing patterns
(user-event, accessible roles, escaped content):

- Prescription queue/detail: status renders, owner note/decision/response
  timelines, enrichment sections shown/omitted per session permission and
  failure, veterinarian vs non-veterinarian decision controls, idempotency key
  reuse on retry and rotation on edit/new intent, conflict/error banners,
  audit labels/raw fallback/refresh behavior (no focus/poll refresh), details
  JSON escaped, load-more.
- Catalog: product list filters/sellability report/create shell; detail status
  actions and blockers; variant/stock forms; options replacement warning;
  media upload/confirm/delete and metadata edit; slot/member/download/facet
  editors; category/facet managers; permission-gated buttons; error mapping.
- Publishing: article list/editor validation and no status field; image
  upload/confirm/metadata/delete states; publish gate errors; slug redirects
  panel published vs non-published gap note; taxonomy CRUD permissions; delete
  confirmation; newsletter counts/filters/export blob download and JSON error.
- Clinic content: service list/create/detail/image/status/delete; staff
  profile list/create picker for manager vs ID input otherwise, slug lock,
  photo manager, status/delete; documents presign/PUT/create/edit/replace/
  versions/publish/delete; staff account profile link set/clear and link
  navigation.
- Permission-denied rendering when BFF returns 403 from a stale UI.

### 7.4 Playwright E2E (`e2e/staff-clinical.spec.ts`, CI full stack)

Use seeded staff credentials: `grace@ruby-veterinary.example.com`
(practice manager, password `catalog-manager-dev-2026`) and
`ada@ruby-veterinary.example.com` (veterinarian, password
`veterinarian-dev-2026`). Build around real API/BFF calls and trusted seed
fixtures; no mocked endpoints.

1. **Veterinarian prescription approval + audit (required roadmap flow):**
   - Sign in as the seeded veterinarian (reuse storageState so only one login
     is consumed per role).
   - Open `/staff/prescriptions`, locate the seeded pending fixture by its
     stable marker/name, open detail; verify baseline request fields, pet, and
     empty/known decisions; verify audit panel loads and refresh is explicit.
   - Approve (with an optional note) through the real BFF/API; assert success
     state, refreshed status `approved` (decision form disappears/read-only),
     decisions timeline shows the approval, and audit panel after refetch shows
     `decision_recorded` (plus `viewed` entries with actor/request/timestamp and
     details). Reload detail and confirm persisted state remains consistent.
   - For a stable retry/idempotency check if feasible without relying on
     timing, assert UI key behavior in unit/component tests; in E2E avoid
     deliberately causing duplicate decisions on an already-approved fixture.
2. **Permission smoke (practice manager and veterinarian):**
   - Manager can open `/staff/catalog` (catalog list/sellability) and
     `/staff/publishing`, `/staff/content/services` (content pages); verify
     status actions appear according to permissions; verify prescription detail
     for manager is read-only (no decision form) and that direct decision BFF
     attempts are not exposed in UI (BFF/API test covers 403).
   - Veterinarian/technician lacking `catalog:write` gets `/staff/denied` on
     catalog routes; veterinarian lacking `content:publish` sees no publish
     buttons but can edit content drafts; receptionist excluded from new
     workspaces (optional assertion).
   - Optional lightweight checks: newsletter page loads counts/list from seed or
     empty state; document/service list pages render with empty or seeded data
     without faking actions.
3. **Re-seed behavior:** after a prescription approval run, ensure
   `pnpm db:seed` produces a fresh pending fixture request (new pending request
   with empty decisions/audit) while prior history remains (append-only). CI
   seeds before E2E; local reruns use `pnpm db:seed`.

**Throttling/CI notes:**

- API auth throttle (10 requests/10 minutes per IP/route) still applies; use
  Playwright storage state/global setup to log in once per role, keep the
  suite serial, and do not change API throttles. Run owner and staff specs
  separately or restart the API / wait out the window if needed.
- Local E2E requires Postgres, API (with CI-equivalent env overrides for blank
  `.env` keys), frontend dev server, and the seed. Re-run `pnpm db:seed` after
  E2E to refresh the pending Rx fixture.

---

## 8. Documentation updates

- Complete `ruby-veterinary-docs/implementations/frontend/phase-6-staff-clinical-catalog-content.md`
  with implementation/verification summary when delivered.
- `frontend-development-plan.md`: link this plan under Phase 6; after delivery
  update phase status/checklist, delivered routes/features, companion API
  changes, and remaining documented gaps.
- `frontend-architecture.md`: update feature list and ownership
  (`prescriptions`, `catalog-admin`, `publishing-admin`, extended
  `clinic-content`, `staff-accounts`), staff route/nav groups and permissions
  list, BFF namespace tables, upload helper, CSV export BFF pattern, Rx
  idempotency/audit behavior, contract-sync requirements for companion API
  changes, E2E spec and Rx fixture reseed note, and add a Phase 6 architecture
  section.
- API docs: update `api-specification.md` (new/changed endpoints, permission
  matrix, publish/archive/restore state rules, removed request fields,
  idempotency/audit behavior, error codes), domain YAML contract docs
  (`pharmacy.yaml`, `publishing.yaml`, `clinic-content.yaml`, `commerce.yaml`
  where maintained), `implementations/product-coverage.md` endpoint/status
  tables, and regenerated `openapi/openapi.json`.
- Frontend generated contract files (`contracts/openapi.json`,
  `src/types/api/openapi.d.ts`) updated via `pnpm contract:sync`; README/runbook
  note for Rx fixture reseed behavior if needed (append-only history, fresh
  pending request after approval).

---

## 9. Implementation order

1. **Docs plan and API spec alignment:** finalize this plan, update API
   specification/domain contract docs for the approved companion changes, and
   record the Phase 6 link in the development plan.
2. **API companion changes (unblocked first):**
   - prescription audit read endpoint (repository/service/controller/DTO/tests);
   - article status hardening + archive/restore state machine/tests;
   - service/staff-profile `published` removal and document publish/unpublish
     endpoints + tests;
   - product `published` removal from create/update + permission tests;
   - regenerate OpenAPI via `pnpm openapi:export` and pass API gates.
3. **API seed fixture:** add the idempotent append-only-safe pending
   prescription fixture; run `pnpm db:seed` twice and API regression gates.
4. **Frontend contract sync and shell foundation:** `pnpm contract:sync`,
   permission constants, nav groups/items, shared signed-upload helper (if
   promoted), page guard usage; tests.
5. **Prescriptions workspace:** schemas/BFF handlers/client, queue, detail,
   decisions with idempotency, optional enrichment, audit panel; unit/BFF/
   component tests.
6. **Catalog admin workspace:** product list/sellability/create shell/detail,
   variants/stock, options, media, structures, download files, facets/category
   managers; schemas/BFF/components/tests.
7. **Publishing and newsletter workspace:** article list/editor/images/status
   actions/redirects panel, taxonomy, newsletter list/counts/CSV export;
   schemas/BFF/components/tests.
8. **Clinic content + staff accounts:** services, staff profiles/photos,
   documents/versions, and account profile link/unlink extension;
   schemas/BFF/components/tests.
9. **Playwright E2E:** add `e2e/staff-clinical.spec.ts`, run veterinarian Rx
   approval + audit and permission smoke against the local real API/seed; fix
   timing/selectors without weakening assertions.
10. **Docs and full gates:** complete plan summary/status, update architecture
    and runbook notes, run all frontend/API/docs gates, and commit in sequence:
    docs → API companion/seed → frontend → docs summary (if separate) → root
    submodule pointers.

---

## 10. Verification gates

- Frontend: `pnpm contract:sync` (no drift), `pnpm lint`, `pnpm boundaries`,
  `pnpm contract:check`, `pnpm typecheck`, `pnpm test`,
  `pnpm build`, `pnpm exec playwright test --list`; run
  `e2e/staff-clinical.spec.ts` against the local real API/seed (and existing
  staff/owner specs in throttled groups) when available, otherwise CI
  `frontend-e2e`.
- API: `pnpm db:seed` twice proving Rx fixture idempotency/refresh without
  touching append-only history; `pnpm lint`,
  `pnpm test -- --runInBand`, `pnpm build`, `pnpm openapi:export`,
  `pnpm openapi:check`.
- Docs: links, route/BFF tables, express permission matrix (especially manager
  vs veterinarian vs technician vs receptionist), publish state machines,
  companion API changes, gap documentation, seed/reseed notes, OpenAPI sync.
- Manual smoke: each role sees only permitted nav/actions; direct forbidden
  URLs show `/staff/denied`; vet can approve fixture and see audit refresh;
  manager sees read-only Rx controls; catalog upload/status actions work and
  blocked products show blockers; article publish gate and redirect panel
  honest; newsletter counts/export work and errors don't leak data; service/
  staff-profile publish gates and document replace/versions/publish work;
  staff account profile link set/clear works; no secrets, signed URLs, emails,
  CSV contents, or tokens logged or rendered unsafely.

---

## 11. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Publish/status permission bypass remains if UI is the only guard | Companion API removes `published`/`status` from write DTOs and enforces dedicated endpoints; BFF independently gates `catalog:publish`, `catalog:restore`, `content:publish`, `content:delete`; UI never sends status in PATCH/create; negative permission tests at API and BFF layers |
| Rx decision retries duplicate or conflict | Browser idempotency key per intent, reuse for identical retries, rotate on edit/new intent; BFF requires/forwards header unchanged; map `STATE_CONFLICT`/`IDEMPOTENCY_CONFLICT` and refetch detail/audit; disable double-submit; vet-only UI plus upstream `PRESCRIBER_REQUIRED` |
| Rx detail enrichment leaks or fails for under-permissioned sessions | Call existing staff routes only when session holds `orders:read`/`care:write`; independent section loading with honest omission on 403/404/5xx; never block primary detail; no sensitive data in URLs/logs |
| Rx fixture reseed violates append-only triggers or breaks E2E after first approval | Never delete/update decisions, audit, or responses; reuse pending fixture or create a fresh pending request on the stable fixture order only when none is pending; verify seeds twice and decided-then-seed behavior; do not disable triggers |
| Audit read itself mutates audit history or mislabels actions | Audit endpoint read-only test (no append), detail read still appends `viewed`; labels for known actions with raw fallback; explicit refresh after decisions only; copy explains behavior |
| Large catalog surface drifts from API DTOs/shape rules | Handwritten Zod mirrors class-validator constraints and tests limits/enums/nullability; trust server validation/blockers and render them inline; reference product coverage matrix; map all error codes |
| Destructive catalog/content actions (options replace, delete media/slot/member/taxonomy, archive/unpublish) cause accidental data loss | Confirm dialogs with explicit copy, destructive warnings for replace/deactivate/delete; error mapping (`VARIANT_OPTIONS_IN_USE`, slug locks, conflicts); refresh from server after every mutation; no optimistic fake success |
| Upload flows leave orphaned rows or claim success before confirm/PUT | Each flow tracks request -> PUT (safe URL helper, progress) -> confirm/create; on failure refresh pending rows and allow retry/delete; never mark ready/verified without API response; document download-file no-verify gap |
| Article slug history absent / image publish gate opaque | Honest redirect panel from public redirects filtered to current slug with non-published note; images panel shows API status; publish errors displayed from API; no fabricated history or “ready” state |
| CSV export data leakage or malformed downloads | BFF verifies CSV content type and returns attachment with no-store; client blob download with safe filename; JSON error handling; never log emails/CSV/filters; disable while pending; rely on API-side audit/redaction |
| Staff profile user picker gap for non-managers | Manager account picker via existing `staff:admin` accounts route; non-managers get validated `usr_` ID input with explanation; map duplicate/slug-locked errors; document gap rather than fake directory |
| Contract drift as companion API changes land separately | Sequence API companion + OpenAPI export before frontend contract sync; run `contract:check`; regenerate types and update Zod tests; avoid shipping frontend assumptions ahead of API change |
| Shared upload helper duplication violates feature boundaries | Promote generic safe presigned-PUT helper into `shared/lib/`; update `care` to reuse it while keeping its tests green; verify `pnpm boundaries` |
| E2E auth throttle exhausted by added logins | Use storageState/global setup once per role, serial suite, isolate owner vs staff spec runs/API restarts; do not change API throttles; document local rerun/reseed steps |
| Docs/generated OpenAPI out of sync after API changes | Include `openapi:export`/`openapi:check` in API gate, frontend `contract:sync`/`contract:check`, and docs updates in the implementation order |

---

## 12. Assumptions and implementation checks

1. The approved companion API changes (prescription audit read; content publish
   permission hardening plus article archive/restore and document
   publish/unpublish; product `published` removal from create/update) are
   delivered before or with the frontend phase so the frontend contract contains
   the new paths and DTO constraints. No migrations are required.
2. Prescription audit response shape, ordering, pagination, and action strings
   follow section 4.1; known action labels are UI-only presentation and unknown
   actions render raw codes. Audit reads never append rows.
3. Article publish/unpublish/archive/restore state transitions and events follow
   the state machine in section 4.1; publish from archived requires restore
   first (409 `STATE_CONFLICT`); restore never auto-publishes; slug history rows
   remain intact.
4. Product create/update always start/remain drafts; all status transitions use
   dedicated endpoints with `catalog:write` for submit-review,
   `catalog:publish` for publish/unpublish/archive, and `catalog:restore` for
   restore. Transition failures surface as `409 INVALID_CATALOG_TRANSITION`
   (including publish-from-draft when review is required) or `422
   PRODUCT_NOT_SELLABLE` with blockers. Legacy variant maintenance fields on
   product PATCH remain in API for compatibility but are not used by the
   frontend; product create/update return `ProductDetailDto`, so the UI refetches
   admin detail.
5. Services/staff profiles keep their existing archive-as-unpublish behavior and
   no restore endpoint; documents gain publish/unpublish under `content:publish`
   and replacement preserves publication state; new documents start
   unpublished.
6. Staff profile creation uses the manager's existing staff-accounts list
   picker or a validated `usr_` ID input for other `content:write` roles; no
   staff directory endpoint is added. Staff-account update accepts nullable
   `staffProfileId` for unlink.
7. Prescription optional enrichment uses existing staff order/pet/history BFF
   endpoints and degrades by omission, not error, when unavailable.
8. The slug redirects panel uses public `GET /articles/redirects` filtered to
   the current article slug; no admin slug-history field exists and none is
   faked.
9. The pending prescription seed fixture respects append-only pharmacy triggers
   and FK restrictions: it preserves decided/audit history and creates a fresh
   pending fixture request only when no pending fixture exists. Playwright
   locates the pending fixture by its stable marker and re-seeds for local
   reruns.
10. Frontend permissions mirror API `ROLE_PERMISSIONS` exactly; BFF handlers
    remain the authority even if UI/session state is stale. Existing owner
    flows and Phase 5 staff screens continue to pass regression tests.

---

## 13. Implementation and verification summary

Implemented on 2026-12-30 against the companion API changes and the existing
staff shell.

### Delivered routes and pages

- `/staff/prescriptions` and `/staff/prescriptions/[id]` (`rx:review`).
- `/staff/catalog`, `/staff/catalog/new`, `/staff/catalog/[id]`,
  `/staff/catalog/categories`, and `/staff/catalog/facets` (`catalog:write`;
  `catalog:publish` and `catalog:restore` sub-permissions passed from the
  server session and enforced independently by BFF handlers).
- `/staff/publishing`, `/staff/publishing/new`, `/staff/publishing/[id]`,
  `/staff/publishing/taxonomy`, and `/staff/publishing/newsletter`
  (`content:write`; `content:publish`/`content:delete` sub-permissions).
- `/staff/content/services`, `/staff/content/services/[id]`,
  `/staff/content/staff-profiles`, `/staff/content/staff-profiles/[id]`, and
  `/staff/content/documents` (`content:write`; publish/delete sub-permissions;
  the staff-profile page passes `staff:admin` for the manager account picker).
- `/staff/staff-accounts` extended with the profile picker/set/clear control;
  `/staff/settings/clinic` unchanged.
- Staff navigation adds Clinical, Catalogue, and Content groups filtered by
  session permissions; `/staff` adaptive shortcuts include the new workspaces.

### Delivered feature and BFF surface

- `features/prescriptions`: strict schemas/idempotency helpers, queue/detail/
  audit/decision BFF handlers under `/api/staff/prescriptions*`, veterinarian
  decision form with browser Idempotency-Key reuse/rotation, error mapping for
  `PRESCRIBER_REQUIRED`/`STATE_CONFLICT`/`IDEMPOTENCY_CONFLICT`, explicit audit
  refresh with known-action labels and escaped details, and optional order/pet/
  medical-history enrichment using existing staff BFF routes only when the
  session holds the required permission.
- `features/catalog-admin`: product list/sellability report, draft create shell,
  product workspace with overview edit, status actions/blockers, variants and
  stock ledger, whole-array options editor, media manager, composite slots and
  slot options, grouped members, download files, facets, categories, and all
  `/api/staff/catalog/**` BFF handlers. Create/update schemas reject `published`
  and legacy variant fields; lifecycle routes use `catalog:write`,
  `catalog:publish`, and `catalog:restore` respectively.
- `features/publishing-admin`: staff article list/create/edit without a status
  field, dedicated status/delete actions, image manager, redirects panel from
  public redirects filtered to the current slug, taxonomy manager with query
  reassignment on delete, newsletter list/counts/filter export, and all
  `/api/staff/publishing/**` BFF handlers including raw CSV passthrough.
- `features/clinic-content`: admin services, staff profiles/photos, documents/
  versions (presign -> PUT -> register/replace, publish/unpublish) and all
  `/api/staff/content/**` BFF handlers; shared `AdminImageManager` for service
  images and staff photos.
- `features/staff-accounts`: `staffProfileId` validated as `stf_`/`null` in
  PATCH, and the profile link/unlink editor using the existing account PATCH
  route with the staff-profiles BFF list.
- Shared: `shared/config/permissions.ts` additions and
  `shared/lib/signed-upload.ts` generic XHR presigned-PUT helper (care upload
  now re-exports it; care tests remain green).

### Documented gaps preserved

- Prescription audit/decisions never fabricate clinical history or prescriber
  names; missing enrichment is omitted with copy. Queue has no counts/realtime.
- No product delete, variant delete (deactivate only), stock-movement reversal,
  or download-file verification; options replacement is whole-array and
  `VARIANT_OPTIONS_IN_USE` is surfaced. Articles expose no admin slug-history
  field or cover picker beyond the advanced `coverObjectKey` input. Newsletter
  has no subscriber mutations or CSV preview; service/staff-profile archive is
  an unpublish alias with no restore; documents have no per-item GET or list
  filters; non-managers receive a validated `usr_` input for staff profile
  creation rather than an invented directory.

### Companion API and seed

- `GET /api/v1/prescriptions/{id}/audit` under `rx:review` (newest-first,
  existing append-only `pharmacy.rx_audit_log`, read never appends).
- Article `PATCH` rejects `status`; `POST /articles/{id}/archive|restore`
  added under `content:publish`; service/staff-profile/document create/update
  reject `published`; document `publish|unpublish` added under
  `content:publish`; product create/update reject `published` and create always
  starts as a draft; OpenAPI and docs synced with no database migration.
- `ruby-veterinary-api/prisma/seed.ts` owns the idempotent
  `seed:e2e-rx-fixture` pending request on its stable order; re-seeding reuses
  a pending fixture request or creates a fresh one after approval without
  updating/deleting append-only pharmacy rows.

### Verification

- API: `pnpm lint`, `pnpm test -- --runInBand` (53 suites, 315 tests),
  `pnpm build`, `pnpm openapi:sync`, `pnpm openapi:export`,
  `pnpm openapi:check`, `pnpm openapi:lint`, and full
  `pnpm test:e2e -- --runInBand` (21 suites, 255 tests) passed. Seed run twice
  reused the pending fixture; after approving the fixture, `pnpm db:seed`
  created a fresh pending request on the same order leaving prior decisions and
  audit rows intact.
- Frontend: `pnpm contract:sync` (no drift), `pnpm contract:check`,
  `pnpm lint`, `pnpm boundaries`, `pnpm typecheck`, `pnpm build`, and
  `pnpm test -- --maxWorkers=2` (42 files, 366 tests) passed.
- Playwright: `e2e/staff-clinical.spec.ts` ran locally against the real API
  and seed with storageState per role: 3 passed (veterinarian approval plus
  refreshed audit, manager workspace/read-only Rx smoke, veterinarian catalog
  denial and content draft/no publish controls); `pnpm db:seed` after the run
  produced a fresh pending Rx fixture request.
