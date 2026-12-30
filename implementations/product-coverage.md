# Product Creation Coverage

> **ruby-veterinary Documentation**
>
> **Document:** Product Creation Coverage — `ruby-veterinary-api`
>
> **Version:** 2.0.0
>
> **Status:** Living Document
>
> **Owner:** Commerce Bounded Context
>
> **Classification:** Implementation Coverage

---

# Purpose

Records what "product creation" means in `ruby-veterinary-api` after M12:
which routes exist, what they persist, what they validate, and which parts of a
sellable product are covered.

This document describes the code as it exists today. The binding contract
remains `openapi/commerce.yaml` and `data-model/commerce.md`; where this
document disagrees, the contract wins.

---

# Verdict

**Catalog onboarding is complete for all seven sellable shapes.** A staff member
holding `catalog:write` can create a product, add variants/options, upload
media, configure stock, categories, facets, composite slots/options, grouped
members, or download files, then publish through a validated transition. A
`practice_manager` holding `catalog:publish` performs the publish; archived
products can be restored only with `catalog:restore`.

A published product can be added to a cart, quoted, and checked out. Unpublishing
keeps existing cart lines but checkout refuses them with `409 ITEM_UNAVAILABLE`.

---

# Shape matrix

The programme calls this "seven product types"; the schema has five
`product_type` values plus the `is_virtual` and `is_downloadable` flags. The
matrix below is the accurate coverage.

| Shape | Create shell | Variants | Options | Stock | Media | Publish | Purchase path | Notes |
|---|---|---|---|---|---|---|---|---|
| Simple (physical) | ✓ | ✓ | — | ✓ | ✓ | ✓ | Cart → quote → checkout | Default variant required |
| Variable | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | Cart by variant | Option combination unique per product |
| Grouped | ✓ | — | — | — | ✓ | ✓ | Add a member product | Grouped itself is not carted |
| External | ✓ | — | — | — | Optional | ✓ | Outbound link only | Absolute URL + button text required |
| Virtual | ✓ | ✓ | — | ✓ | ✓ | ✓ | Digital checkout | `is_virtual=true` |
| Downloadable | ✓ | ✓ | — | ✓ | ✓ | ✓ | Digital checkout + grant | At least one active file |
| Composite | ✓ | ✓ (fixed) | — | ✓ (components) | ✓ | ✓ | Cart with slot selections | Fixed or sum pricing; slots/options validated |

---

# Endpoints

## Product shell and reads

| Method | Path | Permission | Notes |
|---|---|---|---|
| POST | `/api/v1/admin/products` | `catalog:write` | Draft shell (no variants); always starts `published: false`, `catalogStatus: draft`; `published` input rejected |
| GET | `/api/v1/admin/products` | `catalog:write` | Drafts, filters, blocker counts |
| GET | `/api/v1/admin/products/sellability-report` | `catalog:write` | Read-only published debt report |
| GET | `/api/v1/admin/products/{id}` | `catalog:write` | Full detail + blockers |
| PATCH | `/api/v1/admin/products/{id}` | `catalog:write` | Partial shell update only; no `published` alias/status transition |
| POST | `/api/v1/admin/products/{id}/submit-review` | `catalog:write` | `draft → in_review` (already `in_review` no-op) |
| POST | `/api/v1/admin/products/{id}/publish` | `catalog:publish` | Checklist gate; already published returns `{ product, blockers: [] }` |
| POST | `/api/v1/admin/products/{id}/unpublish` | `catalog:publish` | `published → draft` only |
| POST | `/api/v1/admin/products/{id}/archive` | `catalog:publish` | Any non-archived state `→ archived`; already archived no-op |
| POST | `/api/v1/admin/products/{id}/restore` | `catalog:restore` | `archived → draft` only |

## Variants, options, stock

| Method | Path | Permission | Notes |
|---|---|---|---|
| POST | `/api/v1/admin/products/{id}/variants` | `catalog:write` | SKU unique; price/stock/options |
| PATCH | `/api/v1/admin/variants/{id}` | `catalog:write` | Partial; option values |
| POST | `/api/v1/admin/variants/{id}/deactivate` | `catalog:write` | Last active variant guard |
| POST | `/api/v1/admin/variants/{id}/stock-adjustments` | `catalog:write` | Delta/absolute; ledger row |
| GET | `/api/v1/admin/variants/{id}/stock-movements` | `catalog:write` | Append-only ledger |
| PUT | `/api/v1/admin/products/{id}/options` | `catalog:write` | Atomic option/value replace |

## Media

| Method | Path | Permission | Notes |
|---|---|---|---|
| POST | `/api/v1/admin/media/presign` | `catalog:write` | Presigned PUT |
| POST | `/api/v1/admin/products/{id}/media` | `catalog:write` | Register uploaded object; alt required |
| PATCH | `/api/v1/admin/products/{id}/media/{mediaId}` | `catalog:write` | Alt/order/primary |
| DELETE | `/api/v1/admin/products/{id}/media/{mediaId}` | `catalog:write` | Soft delete |
| GET | `/api/v1/media/{id}` | Public | Short-lived image URL |

## Categories, facets, structures, files

| Method | Path | Permission | Notes |
|---|---|---|---|
| GET | `/api/v1/product-categories` | Public | Tree with published counts |
| GET/POST | `/api/v1/admin/product-categories` | `catalog:write` | Tree / create |
| PATCH/DELETE | `/api/v1/admin/product-categories/{id}` | `catalog:write` | Cycle/delete/reassign guards |
| GET/POST | `/api/v1/admin/catalog-facets` | `catalog:write` | Facet definitions |
| PATCH/DELETE | `/api/v1/admin/catalog-facets/{id}` | `catalog:write` | Refused while linked |
| PUT | `/api/v1/admin/products/{id}/facets` | `catalog:write` | Replace product facets |
| POST | `/api/v1/admin/products/{id}/slots` | `catalog:write` | Composite slot |
| PATCH/DELETE | `/api/v1/admin/slots/{id}` | `catalog:write` | Slot maintenance |
| POST | `/api/v1/admin/slots/{id}/options` | `catalog:write` | Slot option |
| PATCH/DELETE | `/api/v1/admin/slot-options/{id}` | `catalog:write` | Option maintenance |
| PUT | `/api/v1/admin/products/{id}/members` | `catalog:write` | Grouped members + quantities |
| GET | `/api/v1/admin/products/{id}/download-files` | `catalog:write` | Active files |
| POST | `/api/v1/admin/products/{id}/download-files` | `catalog:write` | Create + presigned PUT |
| PATCH/DELETE | `/api/v1/admin/download-files/{id}` | `catalog:write` | Rename/reorder/soft delete |

---

# Publish workflow

```text
draft ──submit-review──▶ in_review ──publish──▶ published ──unpublish──▶ draft
  │                          │                      │
  └────────publish───────────┘                      └──archive──▶ archived
        (review not required)                                     │
                                                                  └──restore──▶ draft
                                                                     (admin only)
```

- `CATALOG_REVIEW_REQUIRED=false` by default: `draft → published` is allowed.
- `CATALOG_REVIEW_REQUIRED=true`: `submit-review` first; publishing from
  `draft` returns `409 INVALID_CATALOG_TRANSITION` (no separate
  `CATALOG_REVIEW_REQUIRED` error code).
- Publishing an archived product returns `409 INVALID_CATALOG_TRANSITION`;
  restore first. Unpublishing a non-published product returns `409`;
  publishing an already published product is an idempotent no-op.
- Publish runs the sellability checklist and returns
  `422 PRODUCT_NOT_SELLABLE` with `details[]` blocker codes.
- `POST /admin/products` and `PATCH /admin/products/{id}` reject `published`
  (`400 VALIDATION_FAILED`); all status changes go through the dedicated
  workflow endpoints and their permissions.
- The checklist runs only on publish/re-publish transitions. Routine edits to
  a published product (price, stock, copy, media) are not blocked by unrelated
  checklist gaps; the read-only `sellability-report` shows the debt.
- `catalog:publish` and `catalog:restore` are permission checks, not hardcoded
  roles. Default holder: `practice_manager` only.

---

# Sellability checklist

Common: category, at least one image with alt text (external products are
outbound-only and do not require media).

| Shape | Requirements |
|---|---|
| Simple | ≥1 active variant, default variant, price > 0, stock ≥ 0 |
| Variable | As simple + every active variant maps one value per option and a unique combination |
| Grouped | ≥1 published member, default quantity ≥ 1 |
| External | Absolute http(s) URL + button text |
| Virtual | As simple |
| Downloadable | As simple + ≥1 active download file |
| Composite (fixed) | Default variant + price > 0, ≥1 slot, `0 ≤ min ≤ max`, each slot has options, options reference published products |
| Composite (sum) | `min ≥ 1`, each slot has priced options, computed minimum > 0 |

---

# Test coverage

`test/catalog-onboarding.e2e-spec.ts` covers:

- creation-to-purchase for all seven shapes through admin APIs only;
- media presign/upload/register and public media URL;
- publish checklist blockers (`PRODUCT_NOT_SELLABLE`);
- SKU uniqueness and duplicate option combinations;
- stock ledger deltas, absolute values, concurrent adjustments, and the
  append-only trigger;
- category hierarchy/cycle rejection;
- unpublish → `409 ITEM_UNAVAILABLE` with the cart line preserved;
- archive + admin-only restore;
- `catalog:write` vs `catalog:publish`/`catalog:restore` permission split.

Unit tests cover the checklist matrix and cart availability.

---

# Not covered in M12

- Storefront/admin UI.
- Bulk CSV/ERP import.
- Product reviews/ratings.
- Shared media library search, renditions, and captions (M13).
- Category translations/SEO metadata.
- Search ranking/analytics.
- Archived-product bulk restore (single restore is supported).

---

# Related Documents

| Document | Relationship |
|---|---|
| `openapi/commerce.yaml` | Binding create/update/publish contract |
| `data-model/commerce.md` | `products`, variants, options, stock movements, media |
| `../api-specification.md` | Error envelope, permissions, endpoint table |
| `../architectural-decision-record.md` | ADR-0020 catalog onboarding |
| `m12.md` | Implementation plan and decisions |

---

## M13 — Owner-local media note

M13 does not introduce a shared media library. Product images remain in
`commerce.product_media`; staff photos and service images are columns on their
own rows; CMS images live in `publishing.article_images`. Upload/confirm/cleanup
are per owner, using shared storage primitives and `StoredMedia`.
