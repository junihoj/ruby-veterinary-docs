# Catalog Onboarding Runbook

**Status:** Living Document
**Last Updated:** 2026-12-15
**Audience:** Practice manager / catalog staff

---

# Purpose

Create a sellable product end to end through the admin API, publish it with the
sellability checklist, and troubleshoot blockers.

---

# Permissions

| Permission | Covers | Default holder |
|---|---|---|
| `catalog:write` | Create/update products, variants, options, stock, media, categories, facets, slots, members, files, submit-review | `practice_manager` |
| `catalog:publish` | Publish, unpublish, archive | `practice_manager` |
| `catalog:restore` | Restore an archived product to draft | `practice_manager` |

All three are permission checks. Grant them per role in the role map if the
clinic needs a wider workflow (e.g. a veterinarian publishing clinical items).

---

# Happy path (simple physical product)

1. **Create a category** (or reuse one):
   `POST /api/v1/admin/product-categories` `{ name, slug? }`.
2. **Create the product shell**:
   `POST /api/v1/admin/products`
   `{ name, categoryId, productType: "simple", slug? }`.
3. **Add a variant**:
   `POST /api/v1/admin/products/{id}/variants`
   `{ name, sku, price, stockQuantity, isDefault: true }`.
4. **Upload an image**:
   - `POST /api/v1/admin/media/presign` `{ fileName, mimeType, byteSize }`.
   - PUT the bytes to the returned `uploadUrl`.
   - `POST /api/v1/admin/products/{id}/media`
     `{ objectKey, mimeType, byteSize, altText, isPrimary: true }`.
5. **Publish**:
   `POST /api/v1/admin/products/{id}/publish` `{}`.
6. **Verify** the public read: `GET /api/v1/products/{slug}`.

---

# Shape-specific setup

- **Variable:** `PUT /admin/products/{id}/options` with option names/values,
  then create variants with `optionValueIds` (one value per option, unique
  combination).
- **Grouped:** create/publish members first, then
  `PUT /admin/products/{id}/members` with `{ productId, defaultQuantity? }`.
- **External:** create with `externalUrl` and `buttonText`; no variants/stock.
- **Virtual / downloadable:** set `isVirtual` or `isDownloadable` on the simple
  or variable product. Downloadables need at least one active
  `download-files` record.
- **Composite:** create the parent with `pricingMode` (`fixed` or `sum`), add
  slots, add options referencing published component products, and (fixed) a
  default variant with the price.

---

# Publishing checklist

Publish returns `422 PRODUCT_NOT_SELLABLE` with `error.details[]`. Each blocker
has a `code`, optional `field`, and `issue` message. Common blockers:

| Code | Fix |
|---|---|
| `MEDIA_REQUIRED` | Add an image |
| `MEDIA_ALT_TEXT_REQUIRED` | Set alt text on every image |
| `VARIANT_REQUIRED` | Add an active variant |
| `DEFAULT_VARIANT_REQUIRED` | Mark one variant default |
| `PRICE_REQUIRED` | Set a price > 0 |
| `OPTION_MAPPING_INCOMPLETE` | Give every active variant one value per option |
| `MEMBER_REQUIRED` / `MEMBER_NOT_PUBLISHED` | Add/publish grouped members |
| `COMPOSITE_SLOT_REQUIRED` / `COMPOSITE_SLOT_EMPTY` | Add slots and options |
| `COMPOSITE_OPTION_UNPUBLISHED` | Publish the component products |
| `DOWNLOAD_FILE_REQUIRED` | Add a download file |
| `EXTERNAL_URL_REQUIRED` / `EXTERNAL_BUTTON_REQUIRED` | Set URL/button text |

Use `GET /api/v1/admin/products/{id}` for live blockers and
`GET /api/v1/admin/products/sellability-report` to see published products that
would fail today's checklist. The report is read-only; it does not hide or
change anything.

Routine edits (price, stock, copy, media) on an already-published product do not
re-run the full checklist. Re-publishing after an unpublish does run it.

---

# Stock adjustments

`POST /api/v1/admin/variants/{id}/stock-adjustments`

```json
{ "mode": "delta", "quantity": 5, "reasonCode": "restock", "note": "Delivery" }
```

or `{ "mode": "absolute", "quantity": 20, "reasonCode": "correction" }`.
Every change writes an append-only `stock_movements` row. Use
`GET /api/v1/admin/variants/{id}/stock-movements` to audit. Absolute values below
reserved stock are refused unless explicitly overridden.

---

# Unpublish, archive, restore

- `POST /admin/products/{id}/unpublish` hides the product publicly. Carts keep
  their lines; checkout returns `409 ITEM_UNAVAILABLE` until the line is removed.
- `POST /admin/products/{id}/archive` is terminal until restored.
- `POST /admin/products/{id}/restore` (`catalog:restore`) moves archived →
  draft. Restore does **not** publish; run publish again.

---

# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `403 STAFF_ONLY` | Missing permission | Grant the permission to the role |
| `409 SKU_ALREADY_EXISTS` | Duplicate SKU | Choose a new SKU |
| `422 VARIANT_COMBINATION_EXISTS` | Same option combination | Change one value |
| `422 VARIANT_OPTIONS_IN_USE` | Replacing options with linked variants | Recreate variants or remove links first |
| `409 LAST_ACTIVE_VARIANT` | Deactivating the last active variant | Add/activate another variant first |
| `422 CATEGORY_CYCLE` | Parent would loop | Choose another parent |
| `409 CATEGORY_NOT_EMPTY` | Deleting with products/children | Reassign first |
| `422 MEDIA_NOT_UPLOADED` | Registration before PUT | Upload the bytes first |
| `409 ITEM_UNAVAILABLE` at checkout | Product unpublished/variant inactive | Republish/reactivate or remove the cart line |

---

# Related Documents

| Document | Relationship |
|---|---|
| `../implementations/m12.md` | Milestone plan |
| `../implementations/product-coverage.md` | Shape/endpoint matrix |
| `../data-model/commerce.md` | Tables and invariants |
| `../api-specification.md` | Endpoint/error contract |
| `../architectural-decision-record.md` | ADR-0020 |
