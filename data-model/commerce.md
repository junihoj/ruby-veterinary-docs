# Commerce Data Model

> **ruby-veterinary Documentation**
>
> **Document:** Commerce Data Model
>
> **Version:** 1.1.0
>
> **Status:** Living Document
>
> **Owner:** Commerce Bounded Context
>
> **Classification:** Core Domain
>
> **Schema:** `commerce`

---

# Purpose

Defines the tables behind the storefront and everything between browsing and fulfilment: product catalog with seven product types (WooCommerce parity), categories, search facets, carts, order lifecycle, fulfilment choice, payment references, refunds/cancellations, subscriptions/auto-refill, and fulfilment transition history. Money moves through a tokenised gateway; this schema stores references and state, never card data.

## Money & currency (M11)

- New orders and payments are denominated in the clinic currency (default and configured `NGN`) using integer minor units for all arithmetic.
- VAT (default 7.5%) and the flat shipping fee are configuration, not constants; they are applied deterministically at quote and re-snapshotted on the order.
- Historical GBP orders/payments are never rewritten: they keep their stored `currency`, amounts, and references.
- Catalogue re-pricing to the owner-confirmed NGN price list is a separate, owner-approved data step; the code path is currency-agnostic.
- Payment provider: Paystack hosted checkout (NGN) in production; the deterministic mock adapter is dev/test only and refused at production boot.

---

# Responsibilities

The Commerce context owns:

- Product catalog in seven types — `simple`, `variable`, `grouped`, `external`, `composite`, plus `is_virtual` and `is_downloadable` flags — and variants
- Product categories and catalog facets (pet type, life stage, condition)
- Carts and cart items (including composite selections)
- Orders, order items, fulfilment, payment references
- Subscriptions and auto-refill schedules
- Stock counts per variant
- Download files and download grants for downloadable products

It does **not** own prescription decisions (Pharmacy emits events back), pet records, or client profiles. Prescription-only items reference `pet_id` at claim time and flow through Pharmacy's hold.

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| Product | `products` | Variants, grouped members, composite slots, and download files belong to it; stock is per-variant |
| Cart | `carts` | Items move with the cart; cart is user-scoped |
| Order | `orders` | Lines, fulfilment, payment reference; strongly consistent |

---

# Entities

## product_categories

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| name | text | no | e.g. `Prescription Medication`, `Therapeutic Diets`, `General Pet Supplies` |
| slug | text | no | Unique |
| description | text | yes | |
| parent_id | uuid | yes | M12 self-FK → `product_categories.id`; null = root |
| sort_order | integer | no | |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_product_categories_slug` unique on `(slug)`
- `ix_product_categories_parent` on `(parent_id, sort_order)`

**Invariants**

- Parent chain must not contain the category itself or any descendant (cycle guard in the handler)
- A category with products or children can only be deleted with an explicit reassign target (M12)

## products

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `prd_…` |
| category_id | uuid | no | FK → `product_categories.id` |
| name | text | no | |
| slug | text | no | Unique |
| summary | text | no | |
| description_md | text | yes | |
| product_type | text | no | `simple` \| `variable` \| `grouped` \| `external` \| `composite` |
| is_virtual | boolean | no | Default false; excludes the product from shipping weight and physical fulfilment |
| is_downloadable | boolean | no | Default false; grants file access after payment (see `product_download_files`) |
| pricing_mode | text | yes | Composite only: `fixed` (price on parent variant) \| `sum` (sum of selected options); null for other types |
| external_url | text | yes | External only; outbound purchase link |
| button_text | text | yes | External only; CTA label, e.g. `Buy at partner` |
| requires_prescription | boolean | no | True for Rx items; pharmacy hold engages at checkout. Derived for composite (OR of slot options); never true for external |
| requires_pet_claim | boolean | no | Owner must associate a pet (links to clients.pets by id); derived for composite |
| published | boolean | no | Public-read switch; kept in sync with `catalog_status` |
| catalog_status | text | no | M12: `draft` \| `in_review` \| `published` \| `archived` |
| published_at | timestamptz | yes | Set on publish; cleared on unpublish |
| archived_at | timestamptz | yes | Set on archive; cleared on restore |
| review_requested_at | timestamptz | yes | Set on submit-review |
| featured | boolean | no | |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_products_slug` unique on `(slug)`
- `ix_products_catalog` on `(published, category_id, featured)`
- `ix_products_catalog_status` on `(catalog_status, updated_at desc)`

**Invariants**

- `variable` products have ≥ 2 variants; `simple` products have exactly 1 implied/default variant row for stock/SKU uniformity
- `grouped` products have no variants and no price of their own; members are purchased as their own cart lines
- `external` products are never purchasable on-site: no cart, no checkout, no stock tracking, no Rx, no subscriptions
- `composite` products have ≥ 1 slot; `fixed` pricing carries one default variant with the price; `sum` pricing has no purchasable variant
- `is_virtual` / `is_downloadable` are set on `simple` and `variable` products (e.g. variable + downloadable); for `composite` and `grouped`, virtual/downloadable behaviour is derived from the selected or child items at quote time; never combined with `external`
- Downloadable products reference ≥ 1 row in `product_download_files`
- **M12 publishing:** `catalog_status` drives the workflow; `published` is the public-read switch and is always synchronised. The sellability checklist gates `draft|in_review → published`; routine edits to a published product do not re-run the full checklist. Existing published products are not retroactively hidden; the read-only sellability report lists current gaps.

## product_variants

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `var_…` |
| product_id | uuid | no | FK → `products.id` |
| name | text | no | e.g. `0–5 kg`, `12 pack` |
| sku | text | no | Unique |
| price | numeric(10,2) | no | |
| compare_at_price | numeric(10,2) | yes | Strikethrough display |
| currency | char(3) | no | ISO 4217 |
| stock_quantity | integer | no | Default 0 |
| stock_reserved | integer | no | Default 0; held during checkout |
| low_stock_threshold | integer | yes | Per-variant low-stock override; null uses `LOW_STOCK_DEFAULT_THRESHOLD` (default 5) |
| weight_grams | integer | yes | Shipping calc; null for virtual/downloadable items |
| is_default | boolean | no | Default selection on PDP |
| active | boolean | no | |
| option_signature | text | yes | M12 sorted option-value ids; unique per product via partial index |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_product_variants_sku` unique on `(sku)`
- `uq_product_variants_option_signature` unique on `(product_id, option_signature)` where not null
- `ix_product_variants_product` on `(product_id, active)`
- `ix_product_variants_low_stock` on `(active, stock_quantity)`

**Invariants**

- Available stock = `stock_quantity - stock_reserved`; clamped at zero for low-stock evaluation
- Low stock when available ≤ `coalesce(low_stock_threshold, LOW_STOCK_DEFAULT_THRESHOLD)` on an active variant; a per-variant override wins
- `STOCK_CHANGED` at checkout when available stock dropped since quote
- Virtual and downloadable variants carry no weight

## product_options

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| product_id | uuid | no | FK → `products.id` (variable) |
| name | text | no | e.g. `Size`, `Flavour` |
| position | integer | no | |
| created_at / updated_at | timestamptz | no | |

Unique `(product_id, name)`.

## product_option_values

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| option_id | uuid | no | FK → `product_options.id` |
| value | text | no | e.g. `Small`, `Chicken` |
| position | integer | no | |
| created_at | timestamptz | no | |

Unique `(option_id, value)`.

## product_variant_option_values

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| variant_id | uuid | no | FK → `product_variants.id` |
| option_value_id | uuid | no | FK → `product_option_values.id` |

PK `(variant_id, option_value_id)`; index on `option_value_id`.

**Invariants**

- If a product defines options, every active variant carries exactly one value per option
- `(product_id, option_signature)` is unique, so two variants cannot represent the same combination
- Replacing options is refused while variant links exist (`VARIANT_OPTIONS_IN_USE`)

## stock_movements

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `stm_…` |
| variant_id | uuid | no | FK → `product_variants.id` |
| delta | integer | no | Positive or negative |
| resulting_quantity | integer | no | On-hand after the movement |
| reason_code | text | no | `initial` \| `restock` \| `sale` \| `return` \| `adjustment` \| `damage` \| `correction` |
| note | text | yes | Staff note |
| actor_user_id | uuid | yes | Null for system/capture/refund |
| created_at | timestamptz | no | |

**Indexes**

- `ix_stock_movements_variant_created` on `(variant_id, created_at desc)`
- Append-only trigger blocks UPDATE/DELETE

**Invariants**

- `stock_quantity` equals the sum of movements from the `initial` baseline
- Reservations are not movements; capture writes `sale`, refund restock writes `return`
- Manual adjustments lock the variant row and append the movement in one transaction

## product_media

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `mda_…` |
| product_id | uuid | no | FK → `products.id` |
| object_key | text | no | Storage key |
| mime_type | text | no | `image/jpeg` \| `image/png` \| `image/webp` |
| byte_size | integer | no | |
| width_px / height_px | integer | yes | |
| alt_text | text | no | Required; publish blocks without it |
| sort_order | integer | no | |
| is_primary | boolean | no | One per product via partial unique index |
| uploaded_by | uuid | yes | Staff user |
| created_at | timestamptz | no | |
| deleted_at | timestamptz | yes | Soft delete |

**Indexes**

- `ix_product_media_product_sort` on `(product_id, sort_order)`
- `uq_product_media_primary` unique on `(product_id)` where primary and not deleted
- `uq_product_media_object_key` unique on `(product_id, object_key)` where not deleted

## composite_slots

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| composite_product_id | uuid | no | FK → `products.id` (composite) |
| name | text | no | e.g. `Food bag`, `Supplement` |
| description | text | yes | |
| position | integer | no | Display order |
| min_select | integer | no | ≥ 0; 0 = optional slot |
| max_select | integer | no | ≥ `min_select` |
| created_at | timestamptz | no | |

**Indexes**

- `ix_composite_slots_product` on `(composite_product_id, position)`

**Invariants**

- A composite product has ≥ 1 slot
- `max_select` ≥ `min_select` ≥ 0

## composite_slot_options

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| slot_id | uuid | no | FK → `composite_slots.id` |
| product_id | uuid | no | FK → `products.id` (simple/variable candidate) |
| component_variant_id | uuid | yes | FK → `product_variants.id` when the option pins a specific variant |
| quantity | integer | no | ≥ 1; units per selection |
| price_override | numeric(10,2) | yes | Overrides the candidate's price within this composite |
| sort_order | integer | no | |
| created_at | timestamptz | no | |

**Indexes**

- `uq_composite_slot_options` on `(slot_id, product_id, component_variant_id)`
- `ix_composite_slot_options_product` on `(product_id)`

**Invariants**

- A slot has ≥ 1 option
- Options must be `simple` or `variable` products (no nested composites, no grouped, no external)
- `price_override` never negative

## grouped_members

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| grouped_product_id | uuid | no | FK → `products.id` (grouped) |
| member_product_id | uuid | no | FK → `products.id` (simple/variable member) |
| default_quantity | integer | no | M12; default 1 |
| sort_order | integer | no | |
| created_at | timestamptz | no | |

**Indexes**

- `uq_grouped_members` on `(grouped_product_id, member_product_id)`

**Invariants**

- A grouped product has ≥ 1 member
- Members must be `simple` or `variable` products
- A grouped product must not appear as its own member

## product_download_files

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| product_id | uuid | no | FK → `products.id` (downloadable) |
| file_name | text | no | Display name |
| object_key | text | no | SeaweedFS object key (ADR-0016); never a public URL |
| file_size_bytes | integer | no | |
| mime_type | text | no | |
| sort_order | integer | no | |
| created_at | timestamptz | no | |
| deleted_at | timestamptz | yes | M12 soft delete; existing grants remain |

**Indexes**

- `ix_product_download_files_product` on `(product_id, sort_order)`

**Invariants**

- A downloadable product references ≥ 1 non-deleted file
- Files are served only through short-lived signed URLs issued by the API; bytes never pass through the API process (ADR-0009)
- Deleting a file is soft; capture only issues grants for products with a non-deleted file

## product_download_grants

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `dgr_…` |
| order_item_id | uuid | no | FK → `order_items.id` |
| product_id | uuid | no | FK → `products.id` (denormalised for lookup) |
| downloads_used | integer | no | Default 0 |
| max_downloads | integer | yes | Null = unlimited |
| expires_at | timestamptz | yes | Null = never expires |
| last_download_at | timestamptz | yes | |
| revoked_at | timestamptz | yes | Staff revocation |
| created_at | timestamptz | no | |

**Indexes**

- `uq_product_download_grants` on `(order_item_id, product_id)`
- `ix_product_download_grants_expiry` on `(expires_at)` where not null

**Invariants**

- A grant exists only for a paid order line containing a downloadable product
- Grants are issued on payment capture, one per paid line (unique `(order_item_id, product_id)` makes re-issued captures no-ops)
- `downloads_used` never exceeds `max_downloads` when set
- Revoked grants stop serving immediately

## catalog_facets

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| facet_type | text | no | `pet_type`, `life_stage`, `health_condition` |
| value | text | no | e.g. `dog`, `puppy`, `joint_support` |
| slug | text | no | Unique per type |
| sort_order | integer | no | |
| active | boolean | no | M12; inactive definitions are ignored by public filters |

## product_facets

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| product_id | uuid | no | FK → `products.id` |
| facet_id | uuid | no | FK → `catalog_facets.id` |

**Indexes**

- PK `(product_id, facet_id)`

## carts

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `crt_…` |
| user_id | uuid | no | Cross-schema ref by id → `identity.users.id` |
| status | text | no | `open` \| `converted` \| `abandoned` |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_carts_open_user` unique on `(user_id)` where `status = 'open'`

## cart_items

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| cart_id | uuid | no | FK → `carts.id` |
| product_id | uuid | no | FK → `products.id` |
| variant_id | uuid | yes | FK → `product_variants.id`; null for sum-priced composite lines |
| quantity | integer | no | ≥ 1 |
| pet_id | uuid | yes | Cross-schema ref by id → `clients.pets.id` for Rx items |
| added_at | timestamptz | no | |

**Indexes**

- `uq_cart_items_line` unique on `(cart_id, variant_id, pet_id)`
- `ix_cart_items_cart` on `(cart_id)`

**Invariants**

- Rx items (`requires_prescription`) must carry `pet_id` — enforced at add-to-cart (the pet must belong to the caller: `400 VALIDATION_FAILED` missing, `404` foreign); quote/checkout re-check as defence (`422 PRESCRIPTION_PENDING`)
- Prices are re-read from `product_variants` at quote/checkout; cart stores no price snapshot
- Composite lines carry their selection in `cart_item_components`; `variant_id` is the parent's default variant for `fixed` pricing and null for `sum` pricing
- `external` products never enter a cart

## cart_item_components

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| cart_item_id | uuid | no | FK → `cart_items.id` |
| slot_id | uuid | no | FK → `composite_slots.id` |
| product_id | uuid | no | FK → `products.id` |
| variant_id | uuid | no | FK → `product_variants.id` |
| quantity | integer | no | ≥ 1 |
| added_at | timestamptz | no | |

**Indexes**

- `uq_cart_item_components` on `(cart_item_id, slot_id, product_id, variant_id)`

**Invariants**

- Exists only for composite cart lines
- Selections satisfy the slot's `min_select` / `max_select`
- Prices are re-read from `product_variants` (or `price_override`) at quote; the cart stores no price snapshot

## orders

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `ord_…` |
| user_id | uuid | no | Cross-schema ref by id |
| client_id | uuid | yes | Cross-schema ref by id → `clients.id` when linked |
| status | text | no | `pending_payment` \| `awaiting_prescription` \| `awaiting_payment` \| `paid` \| `fulfilling` \| `fulfilled` \| `cancelled` \| `refunded` |
| subtotal | numeric(10,2) | no | |
| tax_total | numeric(10,2) | no | |
| shipping_total | numeric(10,2) | no | 0 for pickup and digital |
| grand_total | numeric(10,2) | no | |
| currency | char(3) | no | `NGN` for new orders (M11); historical rows keep their stored currency |
| fulfilment_method | text | no | `ship` \| `pickup` \| `digital` |
| shipping_address_json | jsonb | yes | Snapshot at order time |
| idempotency_key | text | yes | |
| has_rx_lines | boolean | no | Default false; set when any line requires a prescription |
| reservation_expires_at | timestamptz | yes | Non-Rx payment window, or Rx payment window after approval |
| paid_at | timestamptz | yes | Set on capture |
| cancelled_at | timestamptz | yes | |
| cancel_reason | text | yes | Stable machine code (`prescription_rejected`, `payment_window_expired`, …) |
| refunded_total | numeric(10,2) | no | Default 0; converged with the refund ledger |
| placed_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_orders_idempotency` on `(idempotency_key)` where not null
- `ix_orders_user_placed` on `(user_id, placed_at desc)`
- `ix_orders_status` on `(status, placed_at desc)`
- `ix_orders_status_reservation` on `(status, reservation_expires_at)` for expiry scans

**Invariants**

- **Approve then pay (M11):** an Rx order is created `awaiting_prescription` with **no payment row and no checkout session**. When every pharmacy request is approved it moves to `awaiting_payment`, a pending payment session is created, and the reservation window is extended from approval. Rejection cancels the order and releases stock; a legacy pre-approval capture is refunded through the ledger
- Capture while `awaiting_payment` moves the order to `paid`; a digital-only order completes to `fulfilled`
- Totals are recomputed server-side; client totals are advisory
- An order whose lines are all virtual/downloadable uses `digital` fulfilment and skips physical fulfilment; download grants issue on payment capture

## order_items

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| order_id | uuid | no | FK → `orders.id` |
| product_id | uuid | no | FK → `products.id` |
| variant_id | uuid | yes | FK → `product_variants.id`; null for sum-priced composite lines |
| quantity | integer | no | |
| unit_price | numeric(10,2) | no | Snapshot at placement |
| line_total | numeric(10,2) | no | |
| pet_id | uuid | yes | Cross-schema ref by id for Rx lines |
| prescription_request_id | uuid | yes | Cross-schema ref by id → `pharmacy.prescription_requests.id` |

**Indexes**

- `ix_order_items_order` on `(order_id)`

**Invariants**

- Composite lines snapshot their selection in `order_item_components`; one `prescription_request_id` per line covers all Rx components in it

## order_item_components

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| order_item_id | uuid | no | FK → `order_items.id` |
| slot_id | uuid | no | FK → `composite_slots.id` |
| product_id | uuid | no | FK → `products.id` |
| variant_id | uuid | no | FK → `product_variants.id` |
| quantity | integer | no | ≥ 1 |
| unit_price | numeric(10,2) | no | Snapshot at placement |
| created_at | timestamptz | no | |

**Indexes**

- `ix_order_item_components_item` on `(order_item_id)`

**Invariants**

- Snapshot of the composite selection at placement; the staff pick/pack list
- Rx components are listed here; the line's single `prescription_request_id` covers them

## fulfilments

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `ful_…` |
| order_id | uuid | no | FK → `orders.id` |
| method | text | no | `ship` \| `pickup` \| `digital` |
| status | text | no | `pending` \| `packed` \| `shipped` \| `delivered` \| `ready_for_pickup` \| `picked_up` \| `cancelled` |
| carrier | text | yes | |
| tracking_number | text | yes | |
| tracking_url | text | yes | |
| pickup_code | text | yes | For curbside |
| collected_by | text | yes | Who collected a pickup |
| pickup_verified | boolean | no | Staff verification at handover |
| estimated_ready_at | timestamptz | yes | |
| packed_at | timestamptz | yes | |
| shipped_at | timestamptz | yes | |
| ready_at | timestamptz | yes | |
| picked_up_at | timestamptz | yes | |
| completed_at | timestamptz | yes | |
| cancelled_at | timestamptz | yes | |
| cancel_reason | text | yes | |
| created_at | timestamptz | no | |

**State machine (M11)**

```text
ship:    pending -> packed -> shipped -> delivered
pickup:  pending -> ready_for_pickup -> picked_up
digital: pending -> delivered            (automatic on capture)
any non-terminal -> cancelled
```

**Invariants**

- One fulfilment row per order for the v1 single-choice model; split shipment requires a new ADR
- Pickup never ships; ship never hands over in person
- Digital fulfilments complete automatically when payment captures; ship/pickup follow the manual flow
- Every staff transition writes one append-only `fulfilment_events` row in the same transaction; the order moves to `fulfilling` on the first action and `fulfilled` when every fulfilment is terminal-success

## fulfilment_events

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `fev_…` |
| fulfilment_id | uuid | no | FK → `fulfilments.id` |
| order_id | uuid | no | Denormalised for order-history reads |
| from_status | text | no | |
| to_status | text | no | |
| actor_user_id | uuid | yes | Null for system/digital transitions |
| metadata | jsonb | yes | Carrier/tracking/pickup note; never PII beyond the order |
| created_at | timestamptz | no | |

**Invariants**

- Insert-only (database trigger blocks UPDATE/DELETE), matching the clinical audit pattern

## payments

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `pay_…` |
| order_id | uuid | no | FK → `orders.id` |
| gateway | text | no | `paystack` \| `mock`; legacy rows readable |
| gateway_payment_ref | text | no | Tokenised reference; **never PAN data** |
| status | text | no | `pending` \| `captured` \| `failed` \| `refunded` \| `partially_refunded` |
| amount | numeric(10,2) | no | |
| currency | char(3) | no | |
| checkout_url | text | yes | Hosted-checkout URL (server-issued) |
| authorization_code | text | yes | Provider authorization for stored-method renewals |
| refunded_amount | numeric(10,2) | no | Default 0; converged with the ledger |
| provider_event_id | text | yes | Dedupe/correlation with the provider event |
| failure_code | text | yes | Stable machine code |
| failure_reason | text | yes | Provider detail (safe, never card data) |
| idempotency_key | text | yes | |
| captured_at | timestamptz | yes | |
| created_at | timestamptz | no | |

**Indexes**

- `uq_payments_gateway_ref` on `(gateway, gateway_payment_ref)`
- `ix_payments_order` on `(order_id)`

**Invariants**

- Card numbers, CVVs, and expiry never touch this schema or the API process (ADR-0007/ADR-0019)
- Webhook id (`payments` webhook) is idempotent; duplicate capture events update status, never double-fulfil
- Provider amount/currency is never trusted: it is compared against the stored payment before any transition
- Authorization codes are stored only to charge renewals off-session; they are not card data

## payment_refunds

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `rfd_…` |
| payment_id | uuid | no | FK → `payments.id` |
| order_id | uuid | no | FK → `orders.id` |
| amount | numeric(10,2) | no | |
| reason | text | no | |
| status | text | no | `pending` \| `succeeded` \| `failed` |
| provider_ref | text | yes | Provider refund reference |
| requested_by | uuid | no | Staff user |
| idempotency_key | text | yes | Unique per request |
| failure_reason | text | yes | |
| created_at | timestamptz | no | |
| processed_at | timestamptz | yes | |

**Indexes**

- `uq_payment_refunds_idempotency` on `(idempotency_key)` where not null
- partial unique on `(provider_ref)` where not null
- `ix_payment_refunds_order` on `(order_id, created_at desc)`
- `ix_payment_refunds_payment` on `(payment_id)`

**Invariants**

- A refund is created `pending` before the provider call; totals converge only on a confirmed success
- Amount cannot exceed `captured - refunded - pending`
- Full refund sets payment `refunded` and order `refunded`; partial sets payment `partially_refunded` and leaves the fulfilment state
- Restock is explicit and applies only to returned physical goods

## subscriptions

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK; serialised `sub_…` |
| user_id | uuid | no | Cross-schema ref by id |
| product_id | uuid | no | FK → `products.id` |
| variant_id | uuid | no | FK → `product_variants.id` |
| pet_id | uuid | yes | Cross-schema ref by id for Rx auto-refill |
| frequency | text | no | `monthly`, `quarterly`, etc. |
| status | text | no | `active` \| `paused` \| `cancelled` |
| authorization_ref | text | yes | Provider stored-method reference |
| authorization_provider | text | yes | `paystack` \| `mock` |
| consent_at | timestamptz | yes | Explicit stored-method consent |
| renewal_attempts | integer | no | Default 0 |
| next_retry_at | timestamptz | yes | Dunning gate |
| last_failure_reason | text | yes | |
| activated_at | timestamptz | yes | |
| paused_at | timestamptz | yes | |
| cancelled_at | timestamptz | yes | |
| next_order_at | timestamptz | no | |
| cancel_reason | text | yes | |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `ix_subscriptions_due` on `(status, next_order_at)`
- `ix_subscriptions_retry` on `(status, next_retry_at)`
- `ix_subscriptions_user` on `(user_id)`

**Invariants**

- Only physical `simple` / `variable` products may be subscribed (never virtual, downloadable, external, grouped, composite, or prescription products — `422 SUBSCRIPTION_NOT_ALLOWED_FOR_RX`)
- Creating/resuming an active subscription requires a stored authorization; production rejects without one
- The durable renewal job (`operations.commerce.subscriptions.renew`, pg-boss cron) claims due rows, charges the stored method, captures via the shared path, and advances `next_order_at`
- A unique `(subscription_id, period)` renewal row plus the deterministic order idempotency key make duplicate ticks safe
- Failures enter `SUBSCRIPTIONS_RETRY_DAYS` dunning and pause after `SUBSCRIPTIONS_MAX_ATTEMPTS`; a stock conflict pauses immediately
- Cancellation stops future orders; existing orders are unaffected

## subscription_renewals

| Attribute | Type | Null | Notes |
|-----------|------|------|-------|
| id | uuid | no | PK |
| subscription_id | uuid | no | FK → `subscriptions.id` |
| period | timestamptz | no | Claimed `next_order_at` |
| order_id | uuid | yes | System order placed for this period |
| status | text | no | `pending` \| `succeeded` \| `failed` \| `skipped` |
| attempts | integer | no | |
| failure_reason | text | yes | |
| created_at | timestamptz | no | |
| updated_at | timestamptz | no | |

**Indexes**

- `uq_subscription_renewals_period` on `(subscription_id, period)`

---

# Cross-Context References

| Direction | Reference |
|-----------|-----------|
| → Pharmacy | Rx lines raise `PrescriptionRequested`; decisions arrive as events |
| → Client & Patient | `pet_id` claims for Rx items |
| → Notifications | order/Rx events drive owner emails |
| → Operations | catalog maintenance writes through this context |

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `../domain-model.md` | Commerce domain |
| `../domain-events.md` | `OrderPlaced`, `PaymentCaptured`, `OrderFulfilled` |
| `../api-specification.md` | Catalog, cart, checkout, orders APIs |
| `pharmacy-authorisation.md` | Rx hold coupling |
| `../architectural-decision-record.md` | ADR-0007 tokenised payments |

---

# Acceptance Criteria

- Checkout is idempotent; retries never double-charge or double-order
- No schema column stores card data
- Rx orders cannot reach `paid` without Pharmacy approval events
- Stock reserved at quote is visible in `product_variants.stock_reserved`
- Every one of the seven product types is representable and purchasable (or deliberately not purchasable, for `external`) per its invariants
- Composite selections satisfy slot `min_select` / `max_select` at quote and checkout
- Download grants issue only after payment and stop serving on revocation

---

# Guiding Principle

> **Commerce is a promise about money and stock. Snapshot prices at placement, reserve honestly, and let the pharmacy guardrail decide what may actually ship.**

---

## M13 — Product media standardisation

`commerce.product_media` gains:
- `status` (`pending | ready | rejected`, default `ready`)
- `checksum text`
- `decorative boolean` (default false)
- `renditions jsonb`
- `updated_at timestamptz`
- nullable `alt_text`

The confirm flow validates the real image (magic bytes, dimensions, byte/pixel
limits) and stores SHA-256. Existing M12 rows keep their ids and become
`status='ready'`. There is no `media_asset_id` and no cross-schema FK.
