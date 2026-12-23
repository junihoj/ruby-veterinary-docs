# Phase 3 - Commerce Implementation Plan

> **ruby-veterinary Documentation**
>
> **Document:** Phase 3 - Commerce Implementation Plan
>
> **Version:** 1.0.0
>
> **Status:** Implemented
>
> **Owner:** Frontend / Platform
>
> **Classification:** Implementation Plan
>
> **Last updated:** 2026-12-23

---

## 1. Purpose

This document is the implementation plan for Phase 3 of the frontend
[Frontend Development Plan](./frontend-development-plan.md), built on the
Phase 0 foundation, the [Frontend Architecture](./frontend-architecture.md),
[Phase 1](./phase-1-public-site-and-auth.md) and
[Phase 2](./phase-2-account.md).

Phase 3 delivers the owner commerce journey end to end:

- public store catalog with URL-driven filters and facet definitions;
- product detail for every sellable product shape (simple, variable, grouped,
  external, composite, virtual/downloadable, Rx);
- authenticated cart drawer and cart page with quantities, Rx pet claims and
  stock/eligibility errors;
- checkout with fulfilment method, live quote, checkout blockers, Rx hold
  messaging, email-verification gate, idempotent order placement, hosted
  payment redirect and payment-return polling;
- order history pagination, order detail, prescription/payment/fulfilment
  states, download grants with signed URL issuance, and auto-refill
  subscription setup from a paid order;
- unit/component/BFF tests, Playwright + axe coverage, and documentation.

Card data never touches the frontend. Orders are placed through the BFF, the
browser follows the API-owned hosted checkout URL, and the API remains the
authority for pricing, stock, prescription and payment state.

---

## 2. Locked decisions

| Area | Decision |
|---|---|
| Public facets | Add `GET /api/v1/catalog-facets` returning active `CatalogFacetDto`s (`id`, `facetType`, `value`, `slug`, `sortOrder`, `active`) ordered by `facetType`, `sortOrder`, `value`, with `Cache-Control: public, max-age=60`. API e2e covers active-only filtering, ordering and header. Update OpenAPI, docs and frontend contract/types. |
| Catalog cards vs PDP | Store cards link to `/store/[slug]` only. Add-to-cart lives on the product detail page because `GET /products` does not include variant ids/stock; no fake add-to-cart on cards. |
| Product media | Product media `url` values are `/api/v1/media/{productMedia_id}` references. Resolve them server-side through public `GET /media/{id}` to signed URLs (`{ url, expiresIn }`), deduplicated per render, with a safe placeholder when resolution fails. |
| Filters | URL query params drive filters: `category`, `petType`, `lifeStage`, `condition`, `q`, `cursor`. Facet definitions supply both `slug` (clean URL value) and `value` (API filter value). The frontend maps URL `slug` -> API `value` because the API filters by facet value case-insensitively. |
| Cart access | All cart endpoints require a client session (API cart is per user). Signed-out add-to-cart actions link/redirect to `/login?returnTo=<pdp>`; the BFF returns `UNAUTHENTICATED` (not `SESSION_EXPIRED`) so no misleading "session ended" UX fires. |
| Session-expiry event | `shared/api/client.ts` dispatches the session-expired browser event only for `SESSION_EXPIRED` 401s. `UNAUTHENTICATED` 401s are returned to callers so public/guest actions can redirect to login cleanly. Existing Phase 2 session-expiry behavior and tests are preserved for stale/revoked sessions. |
| Checkout placement | Browser validates and posts to BFF; BFF calls `POST /checkout/quote` and `POST /checkout` with the session bearer token and `Idempotency-Key`. No Server Actions. |
| Hosted payment | Non-Rx checkout returns `OrderDto.paymentUrl` (hosted Paystack/mock URL). The BFF returns it; the browser immediately redirects to it. No card fields, no embedded card capture, no fake payment UI. |
| Rx orders | Rx checkout returns `status: awaiting_prescription`, `paymentUrl: null`. Order detail explains vet review and offers payment only when the API later returns `paymentUrl` (after approval, `awaiting_payment`). |
| Payment return | `/checkout/return` reads `reference` / `trxref`, finds the matching order among recent `GET /orders?limit=100` by `payment.gatewayPaymentRef`, polls through the BFF until paid/failed or timeout, and explains every state in plain language with the clinic phone. Successful payments show confirmation and a link to `/orders/[id]`; the API-owned order/payment emails stay unchanged. |
| Gateway degradation | `DEPENDENCY_UNAVAILABLE` from checkout (gateway down, order compensated away) renders a plain-language error panel with retry and the clinic phone/call bar. No fake success, no silent retry. |
| Email verification gate | `EMAIL_VERIFICATION_REQUIRED` from checkout (Rx) or subscription creation renders an actionable panel with a link to `/verify-email` / resend verification and an explanation. Cart/PDP warn earlier when relevant where session data is available. |
| Order detail | `/orders/[id]` links back to the store and offers auto-refill setup for eligible items. No one-click reorder or fake "buy again" behavior. |
| Subscriptions | Creation is in scope via `POST /api/account/subscriptions` with `{ variantId, frequency: 'monthly' \| 'quarterly', petId?, sourceOrderId, consent: true }` from a paid order detail. API enforces physical simple/variable, non-Rx, verified email, paid source order and stored authorization; UI maps `SUBSCRIPTION_NOT_AVAILABLE`, `SUBSCRIPTION_NOT_ALLOWED_FOR_RX`, `PAYMENT_METHOD_REQUIRED`, `EMAIL_VERIFICATION_REQUIRED`. |
| Subscription E2E gap | Full Playwright happy-path subscription creation is not added because CI runs with `EMAIL_TRANSPORT=json`, `JOBS_ENABLED=false`, `OUTBOX_POLL_MS=0` and the subscription gate requires a verified email while no browser-accessible verification/outbox flow exists. Covered by Vitest/RTL/MSW, BFF handler tests and existing API e2e; the gap is documented in the implementation summary. |
| Download grants | `/orders/[id]` lists grants from `GET /orders/{id}/downloads`; "Download" calls BFF `POST /api/downloads/[grantId]/url`, then navigates the browser to the short-lived signed storage URL (direct-egress exception). `DOWNLOAD_NOT_AVAILABLE` shows a plain-language expired/revoked/exhausted state. |
| Receipts / printing | Deferred. No receipt page or print view is fabricated. Order confirmation and payment emails remain API-owned through existing `OrderPlaced` / `PaymentCaptured` notification handlers. |
| Order pagination | `/orders` keeps the server-rendered first page and adds a client "Load more" using `GET /api/orders?cursor=...&limit=20`; the orders upstream loader is extended with cursor support. |
| Subscription pet ids | API `GET /subscriptions` returns raw UUID `petId`; normalize the `pet_` prefix when matching owners' pets (existing Phase 2 behavior) and reuse the same helper for order pet labels. |
| Docs / env alignment | Fix stale `/checkout/complete` references to `/checkout/return` in `ruby-veterinary-api/.env.example` (`PAYMENT_CALLBACK_URL`) and `ruby-veterinary-docs/runbooks/payments-setup.md`. Runtime default is already `/checkout/return`. |
| Playwright scope | Add an API-backed happy-path commerce flow in CI: store -> PDP -> add to cart -> cart/checkout quote -> place order -> mock hosted checkout intercepted and redirected to `/checkout/return` -> signed mock webhook posted by the test -> polled UI shows paid -> order visible in `/orders` and detail. Extend axe/emergency checks to store/cart/checkout routes. |
| No fake UI | Unsupported states (payment downtime, expired download, ineligible subscription) show plain-language fallback and clinic phone; never fabricate totals, receipt downloads, stock, or payment methods. |

---

## 3. Scope

### 3.1 In scope

**Frontend routes**

| Route | Group | Rendering | Feature |
|---|---|---|---|
| `/store` | `(site)` | ISR (`revalidate = 60`) + client filter controls | `catalog` |
| `/store/category/[slug]` | `(site)` | ISR | `catalog` |
| `/store/[slug]` | `(site)` | ISR + client commerce islands | `catalog` (composes `cart`, `account` types) |
| `/cart` | `(commerce)` (new group) | dynamic, page-guarded client session | `cart` |
| `/checkout` | `(commerce)` | dynamic, page-guarded client session | `checkout` (composes `cart`) |
| `/checkout/return` | `(commerce)` | dynamic, page-guarded client session | `checkout` |
| `/orders` | `(account)` | dynamic, page-guarded client session | `orders` (extended) |
| `/orders/[id]` | `(account)` | dynamic, page-guarded client session | `orders` (composes `account` auto-refill form) |

**BFF routes** (`src/app/api/**/route.ts` thin re-exports of feature handlers)

| BFF route | Upstream Nest API | Auth | Notes |
|---|---|---|---|
| `GET /api/cart` | `GET /cart` | client | envelope unwrap |
| `POST /api/cart/items` | `POST /cart/items` | client + CSRF | Zod body; 201 created item |
| `PATCH /api/cart/items?itemId=` | `PATCH /cart/items?itemId=` | client + CSRF | Zod `{ quantity }` |
| `DELETE /api/cart/items?itemId=` | `DELETE /cart/items?itemId=` | client + CSRF | 204 |
| `DELETE /api/cart` | `DELETE /cart` | client + CSRF | 204 |
| `POST /api/checkout/quote` | `POST /checkout/quote` | client + CSRF | Zod method/address |
| `POST /api/checkout` | `POST /checkout` | client + CSRF | 201; forwards/generates `Idempotency-Key` |
| `GET /api/orders?limit=&cursor=` | `GET /orders` | client | preserve pagination meta |
| `GET /api/orders/[id]` | `GET /orders/{id}` | client | validates `ord_` id |
| `GET /api/orders/[id]/downloads` | `GET /orders/{id}/downloads` | client | grants list |
| `POST /api/downloads/[grantId]/url` | `POST /downloads/{grantId}/url` | client + CSRF | returns signed URL JSON |
| `POST /api/account/subscriptions` | `POST /subscriptions` | client + CSRF | 201; Zod create schema |
| `GET /api/pets` | `GET /pets` | client | owner pets for Rx claim/order labels/auto-refill |

Public catalog pages read the API directly through `publicUpstreamRequest` in
server components; no BFF read route is required for public catalog data.

**Features**

- New `catalog` feature (public catalog reads, store/category/PDP views,
  product-shape pickers, media resolution, filters).
- New `cart` feature (cart BFF handlers, query/mutations, drawer, cart line
  components, cart page).
- New `checkout` feature (quote/checkout handlers, checkout page, return-page
  polling).
- Extend `orders` feature (cursor list, order detail, downloads, statuses,
  auto-refill composition point).
- Extend `account` feature (`GET /api/pets` BFF handler, `POST
  /api/account/subscriptions` handler + `AutoRefillForm` component).
- Shared additions (see section 5.1).

**API / contract / docs**

- `GET /api/v1/catalog-facets` endpoint + API e2e + OpenAPI sync.
- `.env.example` / payments runbook URL alignment.
- Frontend contract sync (`contracts/openapi.json`,
  `src/types/api/openapi.d.ts`).
- Phase 3 docs: this file, `frontend-development-plan.md` status,
  `frontend-architecture.md` status/route/feature notes.

### 3.2 Out of scope

- One-click reorder.
- Receipts, print views, PDF invoices.
- Staff back office (catalog admin, order/refund/fulfilment/prescription
  review) - Phases 5-6.
- Care booking/intake/history upload - Phase 4.
- Chat refactor and final polish - Phase 7.
- Changes to API checkout/payment/prescription/subscription business rules or
  email templates (API-owned emails stay unchanged).
- Owner profile editing, payment-method management UI, frequency editing on
  existing subscriptions.

---

## 4. API and contract changes

### 4.1 Public facets endpoint (API)

Add `GET /api/v1/catalog-facets` in `ruby-veterinary-api`:

- New public controller
  `src/modules/commerce/presentation/catalog-facets.controller.ts` at
  `@Controller('catalog-facets')`, `@Public()`, `@ApiTags('Catalog')`,
  `@Get()` with `operationId: 'listCatalogFacets'`,
  `@Header('Cache-Control', 'public, max-age=60')`. A separate controller/route
  is required because `GET /products/:slug` would swallow `/products/facets`.
- Add query/handler in `catalog-facet.handlers.ts`:
  `ListPublicCatalogFacetsQuery` returns active facets ordered by `facetType`,
  `sortOrder`, `value` (extend `CatalogFacetRepository` with
  `listActiveOrdered()` or reuse `listAll()` filtered to active while
  preserving order).
- Map rows to existing `CatalogFacetDto` via the existing `toFacetDto` mapper
  (move to `commerce.mapper.ts` if shared).
- Register handler in the commerce module query-handler list and controller in
  `CommerceModule`; expose query on the commerce facade port/implementation.
- OpenAPI: `@ApiOkResponse` describing the active facet list.
- API e2e (extend `test/catalog.e2e-spec.ts` or add
  `test/catalog-facets.e2e-spec.ts`): public access returns `200`, inactive
  facets excluded, ordering by `facetType`, `sortOrder`, `value`, and
  `Cache-Control: public, max-age=60`.
- Regenerate docs OpenAPI/domain YAML and run the API contract check.

### 4.2 Contract sync (frontend)

- Run `pnpm contract:sync` in `ruby-veterinary-web-frontend` to vendor the
  updated `contracts/openapi.json` and regenerate
  `src/types/api/openapi.d.ts` (new `/catalog-facets` operation, typed fields).
- `pnpm contract:check` must pass.

### 4.3 Env and runbook alignment

- `ruby-veterinary-api/.env.example`: change
  `PAYMENT_CALLBACK_URL=http://localhost:3001/checkout/complete` to
  `http://localhost:3001/checkout/return`.
- `ruby-veterinary-docs/runbooks/payments-setup.md`: change
  `PAYMENT_CALLBACK_URL=https://<frontend>/checkout/complete` to
  `/checkout/return`.
- Frontend `.env.example`: update CSP/media example comments to the local/CI
  storage origin (e.g. `STORAGE_PUBLIC_ORIGIN=http://localhost:8333`,
  `MEDIA_PUBLIC_ORIGINS=http://localhost:8333` for compose) so product images
  and signed downloads load.

### 4.4 API behavior relied on (no API code change beyond 4.1)

- `GET /products` filters: `limit`, `cursor`, `category`, `petType`,
  `lifeStage`, `condition`, `q`; response
  `{ data: ProductSummaryDto[], meta.pagination }`;
  `Cache-Control: public, max-age=60`.
- `GET /products/:slug` -> `ProductDetailDto` including `media`, `variants`,
  `options`, `members`, `slots`, `facets`, `purchasable`, Rx/virtual/downloadable
  flags.
- `GET /product-categories` -> public category tree.
- `GET /media/:id` -> `{ url, expiresIn }` signed media URL.
- Cart endpoints require Bearer client auth; add-to-cart errors:
  `VALIDATION_FAILED`, `STOCK_CHANGED`, `PET_REQUIRED_FOR_PRESCRIPTION`,
  `RESOURCE_NOT_FOUND`, `CURRENCY_MISMATCH`.
- `POST /checkout/quote`: errors `VALIDATION_FAILED` (empty cart, digital with
  non-digital lines), `PRESCRIPTION_PENDING`, `CURRENCY_MISMATCH`,
  `ITEM_UNAVAILABLE`; response includes `checkoutBlockers` codes
  `PET_REQUIRED_FOR_PRESCRIPTION`, `PRIMARY_VET_REQUIRED`,
  `CURRENCY_MISMATCH`, `ITEM_UNAVAILABLE`.
- `POST /checkout` (idempotent): errors `VALIDATION_FAILED`, `STOCK_CHANGED`,
  `IDEMPOTENCY_CONFLICT`, `PRESCRIPTION_PENDING`,
  `EMAIL_VERIFICATION_REQUIRED`, `CURRENCY_MISMATCH`, `DEPENDENCY_UNAVAILABLE`;
  response `OrderDto` with `paymentUrl` (non-Rx) or `awaiting_prescription`
  with `paymentUrl: null` (Rx). Gateway failure compensates the order away and
  returns `DEPENDENCY_UNAVAILABLE`.
- `GET /orders` cursor-paginated (`limit`, `cursor`); `GET /orders/:id` ->
  `OrderDto`; `GET /orders/:id/downloads` -> `DownloadFileGrantDto[]`;
  `POST /downloads/:grantId/url` -> `DownloadUrlDto` or
  `DOWNLOAD_NOT_AVAILABLE` (403).
- `POST /subscriptions`: errors `SUBSCRIPTION_NOT_AVAILABLE`,
  `SUBSCRIPTION_NOT_ALLOWED_FOR_RX`, `EMAIL_VERIFICATION_REQUIRED`,
  `PAYMENT_METHOD_REQUIRED`; default `REQUIRE_VERIFIED_EMAIL_FOR=rx,subscription`;
  mock provider allows deterministic authorization, production requires paid
  source order with captured authorization.
- Mock payment gateway: checkout URL
  `https://mock-payments.local/checkout/{reference}`; webhook
  `POST /api/v1/webhooks/payments` payload
  `{ id, type: 'payment_intent.succeeded' | 'payment_intent.payment_failed', data: { payment_ref, amount, currency } }`,
  header `X-Provider-Signature` = hex HMAC-SHA256 of the raw body with
  `PAYMENT_WEBHOOK_SECRET`.

---

## 5. Frontend work

### 5.1 Shared additions

- `src/shared/api/client.ts`: dispatch session-expired event only when
  `error.code === "SESSION_EXPIRED"`; update unit tests for `UNAUTHENTICATED`
  (guest) versus `SESSION_EXPIRED` (stale/revoked session).
- `src/shared/lib/`: add `formatFileSize(bytes)` and `safeHttpUrl(url)` (only
  `http:`/`https:` allowed for payment, external product, tracking and signed
  download links), or extend existing formatting libs.
- `shared/config/security.ts`: confirm `img-src`/`connect-src` include
  storage/media origins; tests cover configured origins; env examples updated.
- `features/auth/api/server/page-guards.ts`: allow protected redirects to
  preserve the current search string for return URLs (needed for
  `/checkout/return?reference=...` after login) without changing existing exact
  path behavior.
- `src/app/_components/owner-shell.tsx`: add a `CartIndicator` client island
  (cart icon + count, opens drawer) and a lazily mounted `CartDrawer` island in
  the owner shell/layouts. Emergency phone, hours and address remain static
  server-rendered markup outside client islands so the 3-second rule holds on
  every owner route including store/cart/checkout.
- Shared UI: reuse `sheet`, `dialog`, `select`, `radio-group`, `checkbox`,
  `badge`, `skeleton`, `StatePanel`, `MarkdownBody`, `ConfirmDialog`; add an
  accessible `QuantityStepper` with 44px targets if not present.
- `src/app/(commerce)/layout.tsx`: new route group layout with `OwnerShell`,
  `dynamic = "force-dynamic"`, no account sidebar; each page calls its own
  `requireClientPage(exactPath)` guard.

### 5.2 `catalog` feature

- **Structure**:
  - `api/types.ts`, `api/schemas.ts` (search-param/filter parsing),
    `api/server/upstream.ts` (`listProducts`, `getProduct`, `listFacets`,
    `listCategories`, `resolveMediaUrl`).
  - `components/`: `ProductCard`, `ProductGrid`, `FilterRail` (desktop rail +
    mobile drawer), `StoreSearch`, `CategoryNav`, `ProductMediaGallery`,
    `ProductPrice`, `RxBadge`, `StockState`, `VariantPicker`,
    `CompositeBuilder`, `GroupedMembers`, `ExternalProductCta`,
    `ProductDetailView`, `StoreEmptyState`.
  - `index.ts` (client-safe) and `server.ts` (server-only loaders).
- **Public reads**: server components call `publicUpstreamRequest` (default
  `revalidate: 60`) for products, product detail, facets, categories and media
  resolution. Media ids are resolved in parallel with per-render deduplication;
  failures yield a placeholder, never a broken page.
- **`/store`**: validates `searchParams` (`category`, `petType`, `lifeStage`,
  `condition`, `q`, `cursor`), maps facet slugs to API values via
  `/catalog-facets`, and renders category nav, filter rail, search, active
  filter chips, product grid, empty state and cursor pagination ("Load more"
  link). Cards link to `/store/[slug]`, show primary image/placeholder, name,
  category, "From <price>", Rx badge, partner/external hint, and no
  add-to-cart. Degraded API renders `StatePanel` with clinic phone. Exports
  `revalidate = 60`.
- **`/store/category/[slug]`**: resolves category through
  `GET /product-categories` and reuses the storefront view with the category
  pre-selected; unknown category shows not-found/empty with store link.
- **`/store/[slug]`**: server loads detail and media; unknown slug ->
  `notFound()`; degraded API -> `StatePanel`. Renders `MarkdownBody`
  description, gallery with alt text, category/facet links, and shape UI:
  - simple: default active variant, price, stock, quantity, add-to-cart;
  - variable: `VariantPicker` from `variants` (disabled inactive/zero stock,
    option values when `options` exist), selected variant detail;
  - composite: `CompositeBuilder` honoring slot `minSelect`/`maxSelect`,
    option quantities and price overrides; submits `components[]` with
    `slotId`/`productId`/`variantId`/`quantity`; includes default `variantId`
    for fixed-pricing composites, omits it for sum-priced composites;
  - grouped: `members` list/cards, no add-to-cart;
  - external: external CTA using `externalUrl`/`buttonText` with safe URL and
    `rel="noopener noreferrer"`, no cart;
  - virtual/downloadable: purchase UI plus digital/download-after-payment note;
  - Rx: pet claim selector (client island loading `/api/pets` when signed in,
    empty state/link to `/account/pets`, sign-in prompt when signed out),
    required `petId` on add-to-cart, `PET_REQUIRED_FOR_PRESCRIPTION` mapped to
    a clear message. Stock 0 disabled and labelled "Out of stock"; no invented
    low-stock threshold.
- **Dependencies**: catalog stays presentational/read-only. The PDP page
  composes `AddToCartPanel` from `cart` (client-safe `@/features/cart`) and
  `OwnerPetSummary`/pets fetch from `account`; `cart` never imports `catalog`.
  No cycles, no deep imports.

### 5.3 `cart` feature

- **BFF routes/handlers**:
  - `src/app/api/cart/route.ts` (`GET`, `DELETE`) and
    `src/app/api/cart/items/route.ts` (`POST`, `PATCH`, `DELETE`).
  - All `auth: "client"`, mutations `csrf: true`; Zod schemas for add
    (`variantId?`, `quantity` 1..999, `petId?`, `components[]` with
    `slotId/productId/variantId/quantity`) and update (`quantity` 0..999);
    validated `itemId` query; upstream errors pass through
    (`STOCK_CHANGED`, `VALIDATION_FAILED`, `PET_REQUIRED_FOR_PRESCRIPTION`,
    `CURRENCY_MISMATCH`, `RESOURCE_NOT_FOUND`).
- **Client/hooks**: `useCart` query with TanStack Query key `["cart"]`; 401
  `UNAUTHENTICATED` treated as signed-out (no session-expired event); mutations
  add/update/remove/clear update or invalidate `["cart"]`; add success opens
  the drawer; drawer open state via a small provider/context mounted in the
  owner shell.
- **Components**: `CartIndicator` (header button + count badge; falls back to
  `/cart` link without drawer context), `CartDrawer` (accessible Radix Sheet,
  Escape/overlay close, focus trap, line list, summary, "View cart"/"Checkout"
  links), `CartLine` (variant, 44px qty stepper, line total via `formatMoney`,
  Rx pet chip with normalized `pet_` prefix and "Pet on file" fallback,
  "Custom bundle (N items)" from component quantities without inventing
  names, error-token remove button with aria-label, inline stock/item
  errors), `EmptyCart`, `CartSummary`.
- **`/cart` page**: `requireClientPage("/cart")`; renders `CartPageView` with
  lines, summary, continue-shopping link, checkout CTA, empty state and
  degraded API state with retry + phone.
- **Add-to-cart panel** (`AddToCartPanel`): signed-out state renders a
  "Sign in to add to cart" link to `/login?returnTo=<pdp>` (no
  session-expired notice); signed-in posts to `/api/cart/items`, shows success
  feedback, invalidates `["cart"]` and opens the drawer; handles
  `UNAUTHENTICATED` with the same redirect and other errors with plain copy +
  clinic phone.
- **Guest flow**: guest add-to-cart never calls a protected endpoint that
  triggers session-expired UX; the login returnTo brings the owner back to the
  PDP.

### 5.4 `checkout` feature

- **BFF routes/handlers**:
  - `POST /api/checkout/quote` (`auth: "client"`, `csrf: true`, Zod
    `{ fulfilmentMethod?, shippingAddress? }`);
  - `POST /api/checkout` (`auth: "client"`, `csrf: true`, success 201, Zod
    `{ fulfilmentMethod, shippingAddress? }`, validate incoming
    `Idempotency-Key` (8-128 chars) or generate UUID, forward to upstream).
- **`/checkout` page** (`requireClientPage("/checkout")`):
  - client `CheckoutPageView` loads `["cart"]`; empty cart -> empty state with
    store link; degraded cart -> retry + phone;
  - fulfilment method selector (`ship`, `pickup`, `digital`). Ship collects
    address (`line1`, `line2`, `city`, `postalCode`, `country`) with client
    Zod validation (delivery requires line1/city/postalCode/country; API stays
    authority). Pickup shows clinic address/phone. Digital explains download
    fulfilment; if API quote rejects digital for non-digital lines, the API
    message is shown plainly (cart lines lack virtual/downloadable flags, so
    no client-side guess);
  - quote: `POST /api/checkout/quote` when cart/method/valid address changes
    (debounced); renders subtotal, tax, shipping, grand total via
    `formatMoney`; `checkoutBlockers` list with actions
    (`PET_REQUIRED_FOR_PRESCRIPTION` -> pet/cart, `PRIMARY_VET_REQUIRED` ->
    clinic phone/contact, `CURRENCY_MISMATCH`/`ITEM_UNAVAILABLE` -> cart);
    quote error states with retry;
  - Rx notice: any cart item `requiresPrescription` shows a warning-token
    panel explaining vet review before payment and that a payment link becomes
    available/emailed after approval; submit label "Place order for vet
    review";
  - place order: stable idempotency key per cart/method/address intent
    (`useRef`/state, kept for retryable network errors, rotated when intent
    changes), disabled while pending. Outcomes:
    - non-Rx success with `paymentUrl`: invalidate `["cart"]`/`["orders"]`,
      validate URL scheme, redirect browser via `window.location.assign`
      (hosted gateway). If `paymentUrl` missing unexpectedly, go to
      `/orders/[id]` with explanation/phone;
    - Rx success (`awaiting_prescription`, `paymentUrl: null`): invalidate
      queries and `router.push('/orders/[id]')`;
    - `EMAIL_VERIFICATION_REQUIRED`: verification notice linking
      `/verify-email` (with resend flow explanation);
    - `STOCK_CHANGED`: alert + refresh cart/quote, preserve form values;
    - `PRESCRIPTION_PENDING`: prompt to set/verify the cart line pet;
    - `CURRENCY_MISMATCH`: message + link to cart;
    - `DEPENDENCY_UNAVAILABLE`: degraded payment panel - plain language "We
      couldn't start secure payment just now. You have not been charged.",
      retry and clinic phone; never claims success;
    - `IDEMPOTENCY_CONFLICT`: explain checkout changed, refresh quote/cart,
      allow fresh key;
    - generic/network: alert with request-id support text + phone.
  - No card fields; payment references are not stored beyond URL/state.
- **`/checkout/return` page**:
  - `requireClientPage("/checkout/return")` preserving `reference`/`trxref`
    in `returnTo` when login is needed;
  - `ReturnStatusView` reads `reference ?? trxref`; missing -> neutral state
    "We couldn't match this return link to an order" with `/orders`, `/store`
    links and phone;
  - matching: query recent orders (`GET /api/orders?limit=100`) and find the
    order whose `payment.gatewayPaymentRef === reference`; poll every 2-3s
    for DB/webhook lag up to ~60-90s, then timeout state with explanation,
    "Check again", `/orders` link and phone;
  - once matched, poll `GET /api/orders/{id}` until terminal:
    - paid/fulfilling/fulfilled (payment captured) -> success "Payment
      received" with total and link to `/orders/[id]`; invalidate cart/orders;
    - payment failed / order cancelled -> failure "Payment was not completed.
      You have not been charged." with order/store links and phone;
    - still pending -> pending explanation + order link;
    - matched Rx order -> link to order detail with vet-review note;
  - emergency call bar visible in all states (OwnerShell).

### 5.5 `orders` feature (extend)

- **Upstream/BFF**:
  - extend list loader to return `{ orders, pagination }` from `GET /orders`
    (cursor + limit), add `fetchOrderDetail`, `fetchOrderDownloads`,
    `issueDownloadUrl`;
  - BFF routes `GET /api/orders`, `GET /api/orders/[id]`,
    `GET /api/orders/[id]/downloads`, `POST /api/downloads/[grantId]/url`
    (`auth: "client"`, CSRF on POST; validate prefixed ids; pass through
    404/403).
- **`/orders`**: keep server guard + first-page server load; pass to client
  `OrderHistoryList` with "Load more" calling `GET /api/orders?cursor=...`
  and appending (pending/error/retry states); each order links to
  `/orders/[id]`; existing empty/degraded states retained.
- **`/orders/[id]`** (under `(account)`, page guard with exact dynamic path):
  - server loader returns detail; unknown/foreign -> `notFound()`; upstream
    401 -> `expireSessionAndRedirect`; failure -> `StatePanel` with phone;
  - `OrderDetailView` sections:
    - header: short order id, placed date, `OrderStatusBadge`;
    - Rx/payment: `awaiting_prescription` warning panel ("Awaiting vet
      approval", no pay button, vet review + payment link after approval,
      `prescriptionStatus` surfaced when present, phone fallback);
      `awaiting_payment`/`pending_payment` with `paymentUrl` -> "Pay now"
      redirect to hosted gateway; awaiting payment with null `paymentUrl` ->
      explanation + refresh/phone (no fake payment form); paid/fulfilled ->
      payment status/amount/captured time; failed/cancelled/refunded -> plain
      state/reason and refunded total when present;
    - items: name, variant/quantity, unit/line totals, pet chip resolved via
      `/api/pets` (normalized prefix, "Pet on file" fallback), composite
      bundle note;
    - fulfilment: method, status, shipping address, tracking number + safe
      tracking link, pickup code/collected state, timestamps;
    - downloads: grants from `GET /orders/[id]/downloads` (file name, size via
      `formatFileSize`, remaining/max, expiry, revoked); Download issues signed
      URL via BFF then navigates browser to storage URL; handles pending,
      `DOWNLOAD_NOT_AVAILABLE` (plain expired/revoked/exhausted message +
      phone), 404, and refreshes grants after issuance; no fake download when
      unavailable;
    - auto-refill: for paid/fulfilled orders with items carrying `variantId`,
      render `AutoRefillForm` from `account`: item selection, frequency
      `monthly`/`quarterly`, optional pet from `/api/pets`, required explicit
      consent checkbox, submit
      `POST /api/account/subscriptions` with
      `{ variantId, frequency, sourceOrderId, petId?, consent: true }`.
      Success shows confirmation + link to `/account/subscriptions`. Errors:
      `SUBSCRIPTION_NOT_AVAILABLE` / `SUBSCRIPTION_NOT_ALLOWED_FOR_RX` ->
      plain ineligible copy (physical, non-prescription only);
      `PAYMENT_METHOD_REQUIRED` -> pay by card first; `EMAIL_VERIFICATION_REQUIRED`
      -> verify-email link; generic -> alert + phone;
    - links: "Continue shopping" -> `/store`, back to `/orders`. No receipt or
      print buttons.

### 5.6 `account` feature additions

- `GET /api/pets` BFF handler using existing `fetchMyPets` upstream; export
  in `account/server.ts`; re-export from `src/app/api/pets/route.ts`.
- `POST /api/account/subscriptions`:
  - Zod create schema `{ variantId, frequency: 'monthly' | 'quarterly',
    petId?, sourceOrderId, consent: true }`;
  - client caller, server upstream (`POST /subscriptions`), BFF handler
    (`auth: "client"`, CSRF, 201);
  - `src/app/api/account/subscriptions/route.ts` re-export;
  - `AutoRefillForm` component exported from `account/index.ts`.
- Keep Phase 2 pause/resume/cancel unchanged; share the pet-id prefix
  normalization helper.

### 5.7 Route and layout files

```text
src/app/(commerce)/layout.tsx                  # OwnerShell + force-dynamic
src/app/(commerce)/cart/page.tsx              # requireClientPage('/cart')
src/app/(commerce)/checkout/page.tsx          # requireClientPage('/checkout')
src/app/(commerce)/checkout/return/page.tsx   # preserve reference/trxref
src/app/(site)/store/page.tsx                 # ISR storefront
src/app/(site)/store/category/[slug]/page.tsx # ISR category storefront
src/app/(site)/store/[slug]/page.tsx          # ISR PDP + commerce islands
src/app/(account)/orders/page.tsx             # extend with load-more
src/app/(account)/orders/[id]/page.tsx        # new order detail
src/app/api/cart/route.ts
src/app/api/cart/items/route.ts
src/app/api/checkout/route.ts
src/app/api/checkout/quote/route.ts
src/app/api/orders/route.ts
src/app/api/orders/[id]/route.ts
src/app/api/orders/[id]/downloads/route.ts
src/app/api/downloads/[grantId]/url/route.ts
src/app/api/account/subscriptions/route.ts
src/app/api/pets/route.ts
```

`src/proxy.ts` `isDynamicAuthenticatedPath` already covers `/cart`,
`/checkout` and `/orders`; verify `/checkout/return` nonce CSP behavior via
existing path prefix rules and tests.

---

## 6. Testing

### 6.1 API (`ruby-veterinary-api`)

- Add/extend e2e for `GET /api/v1/catalog-facets`: active-only, ordering by
  facet type/sort order/value, `Cache-Control: public, max-age=60`, no auth
  required.
- Existing commerce e2e (catalog, checkout, orders, subscriptions) stays
  green.

### 6.2 Frontend unit/component (Vitest/RTL/MSW)

Extend `tests/msw/server.ts` with new BFF handlers. Add:

- `catalog`: filter parse/slug->value mapping, media resolution
  success/failure, shape fixtures, loaders degraded mapping; component tests
  for card links/no add-to-cart, filter URL params, empty/degraded states,
  all PDP shape branches, Rx pet claim/sign-in, out-of-stock disabled.
- `cart`: BFF handler auth/CSRF/Zod/query/error passthrough; cart
  query/mutations cache updates; drawer/page lines, qty stepper, Rx chip,
  bundle label, STOCK_CHANGED, empty state, remove/clear, sign-in handling.
- `checkout`: quote/checkout validation, CSRF, idempotency key
  forward/generate, `paymentUrl`/Rx passthrough; page quote totals/blockers,
  fulfilment/address validation, Rx notice, verification panel, degraded
  panel + phone, STOCK_CHANGED/CURRENCY_MISMATCH/IDEMPOTENCY_CONFLICT,
  non-Rx redirect to `paymentUrl`, Rx navigation to order detail; return page
  matching, polling pending->paid/failed, timeout, missing reference.
- `orders`: cursor pagination envelope, id validation, downloads list/issue
  URL, 404/403 passthrough; list load-more append/retry; detail Rx/payment/
  fulfilment states; download flow navigates then refreshes grants,
  DOWNLOAD_NOT_AVAILABLE; auto-refill consent gating, payload with
  `sourceOrderId` + `consent: true`, frequency options, error mapping; no
  receipt/print/reorder UI.
- `account` (extend): `POST /api/account/subscriptions` schema/handler;
  `GET /api/pets`.
- `shared`: `apiFetch` 401 event only for `SESSION_EXPIRED`; safe URL and
  `formatFileSize`; CSP includes configured storage/media origins.
- `page-guards`: return URL preserves query string.

### 6.3 Playwright E2E (CI full stack)

Add `e2e/commerce.spec.ts` (serial) and extend route/axe coverage:

1. **Catalog smoke + axe**: `/store` and a seeded PDP show emergency call bar
   and pass axe serious/critical; cards link to `/store/<slug>` and have no
   add-to-cart; PDP renders its product shape (via API-discovered seeded
   product).
2. **Guest cart action**: signed-out PDP add-to-cart shows sign-in CTA and
   redirects to login with `returnTo`, no session-expired notice.
3. **Purchase happy path**:
   - register/sign in a fresh client using existing BFF helpers;
   - PDP add to cart -> drawer/count updates -> `/cart` line + totals ->
     `/checkout` fulfilment + quote + no blockers -> place order;
   - intercept `https://mock-payments.local/checkout/*`: extract `reference`
     and fulfill with 302 redirect to
     `/checkout/return?reference=<reference>`;
   - return page shows confirming/pending state; test posts signed mock
     webhook (`payment_intent.succeeded`, matching amount/currency from
     order/quote, HMAC-SHA256 hex with `PAYMENT_WEBHOOK_SECRET` from env) to
     `${API_URL}/webhooks/payments` with `X-Provider-Signature`;
   - return page polls to "Payment received"; follow link to `/orders/[id]`
     and verify paid state/items + axe; `/orders` lists the order; emergency
     bar visible on `/cart`, `/checkout`, `/checkout/return`, `/orders`.
4. **Edge spot checks**: unknown order id not-found, empty `/cart` state with
   phone fallback.

CI env (`.github/workflows/ci.yml`):

- API start env: add
  `PAYMENT_WEBHOOK_SECRET=ci-payment-webhook-secret-not-for-production`,
  `PAYMENT_PROVIDER=mock` (explicit), keep callback URL `/checkout/return`.
- Frontend Playwright env: add the same `PAYMENT_WEBHOOK_SECRET` (test-only
  signing secret, never browser-exposed), `STORAGE_PUBLIC_ORIGIN=http://localhost:8333`,
  `MEDIA_PUBLIC_ORIGINS=http://localhost:8333`.

### 6.4 Subscription E2E gap

Full Playwright happy-path subscription creation is not covered: CI runs with
`EMAIL_TRANSPORT=json`, `JOBS_ENABLED=false` and `OUTBOX_POLL_MS=0`, while
subscription creation requires a verified email
(`REQUIRE_VERIFIED_EMAIL_FOR=rx,subscription` default) and production requires
a paid source order with captured authorization. Coverage is provided by API
e2e, frontend BFF handler tests, and AutoRefillForm/component + order detail
tests; the gap will be recorded in the implementation summary.

---

## 7. Exit criteria

- `/store`, category, PDP, cart drawer/page, `/checkout`, `/checkout/return`,
  `/orders` pagination and `/orders/[id]` work against the real API with no
  fake UI for unsupported features.
- Public `GET /api/v1/catalog-facets` is documented, contract-synced and
  e2e-covered; filters map URL facet slugs to API facet values.
- Hosted payment flow: BFF places orders, browser redirects to
  `paymentUrl`/`checkoutUrl`, card data never touches the frontend; Rx orders
  show `awaiting_prescription` with no payment URL until approval; return page
  polls and explains pending/paid/failed/timeout states with clinic phone.
- Cart requires auth with clean guest redirect; `UNAUTHENTICATED` 401s do not
  trigger session-expired UX while `SESSION_EXPIRED` does.
- Order detail covers Rx/payment/fulfilment/download grants/signed URL flow
  and auto-refill subscription creation from a paid order; receipts/printing
  remain deferred.
- Emergency phone, hours and location remain visible within budget on every
  owner-facing route including store/cart/checkout.
- Subscription creation is covered by non-E2E tests with the Playwright gap
  documented; `.env.example`/runbook callback URLs aligned.
- `pnpm lint`, `pnpm boundaries`, `pnpm contract:check`, `pnpm typecheck`,
  `pnpm test`, `pnpm build` pass in the frontend; API checks/e2e pass; no deep
  imports, cycles, shared->feature or client->server imports.
- Playwright commerce happy path passes in CI; docs updated and committed.

---

## 8. Implementation summary (2026-12-23)

### Delivered

- **API / contract:** public `GET /api/v1/catalog-facets` controller, query
  handler/facade/repository support, active/ordered response with
  `Cache-Control: public, max-age=60`, operation contract and API e2e coverage;
  regenerated docs OpenAPI and synced the frontend vendored contract/types.
  `.env.example` and the payments runbook callback URLs now point to
  `/checkout/return`.
- **Shared foundations:** `formatFileSize`, `safeHttpUrl`, a single browser
  navigation helper (`shared/lib/navigation.ts`), pet-id normalization
  (`shared/lib/ids.ts`), `QuantityStepper`, `apiFetchEnvelope` and
  `upstreamRequestWithMeta`, meta-preserving responses, and session-expired
  event dispatch restricted to `SESSION_EXPIRED` (not guest `UNAUTHENTICATED`).
- **Catalog:** public storefront loaders with 60s public data caching, media
  resolution through `GET /media/{id}` with placeholders, URL filter/facet slug
  mapping, category/store/PDP routes, and all product shapes (simple, variable,
  grouped, external, composite with slot min/max and derived Rx option state,
  virtual/downloadable, Rx). Cards link to the PDP only; add-to-cart lives on
  the PDP.
- **Cart:** client-session BFF routes (`/api/cart`, `/api/cart/items`) with
  CSRF/Zod/query validation, TanStack Query mutations, lazy drawer island in
  the owner shell, cart page, quantity stepper, Rx pet chips, bundle labels and
  inline stock/error handling.
- **Checkout:** quote/place-order BFF routes with address cleanup, strict
  rejection of card/payment-token fields and forwarded/generated
  `Idempotency-Key`; checkout page with fulfilment picker, delivery address
  validation, quote totals/blockers, Rx hold and email-verification notices,
  degraded gateway panel, idempotency-key rotation on conflict/stock changes,
  hosted-payment redirect and Rx navigation to order detail; `/checkout/return`
  preserving `reference`/`trxref` in login `returnTo`, polling list/detail until
  terminal state and handling missing reference, failure, Rx fallback and
  timeout.
- **Orders / downloads / auto-refill:** cursor-paginated order list with
  preserved pagination meta, `/orders` load-more and order links,
  `/orders/[id]` detail with payment/Rx panel, safe Pay now link, items/pet
  chips, fulfilment/tracking/pickup details, download grant list and signed URL
  issuance with plain unavailable state, and `AutoRefillForm` composition from
  paid orders with consent gating and API error mapping. Receipts/printing and
  one-click reorder remain deferred.
- **Account additions:** `GET /api/pets`, `POST /api/account/subscriptions`,
  `AutoRefillForm` export and explicit `consent: true` schema.
- **Tests / CI:** Vitest/RTL/MSW coverage for catalog, cart, checkout, orders,
  account additions, API client meta/session-expiry nuance, formatting/safe URLs,
  CSP storage/media origins and MSW commerce defaults; `e2e/commerce.spec.ts`
  (catalog/axe, signed-out returnTo, purchase happy path with intercepted mock
  hosted gateway + signed webhook, order detail/list, empty cart, unknown
  order) and extended public routes; root CI E2E env adds mock payment provider,
  webhook secret/callback URL and storage/media CSP origins.

### Verification

| Check | Result |
|---|---|
| `pnpm lint` (frontend) | Pass |
| `pnpm boundaries` (frontend) | Pass - 295 modules, 855 dependencies, no violations |
| `pnpm contract:check` (frontend) | Pass |
| `pnpm typecheck` (frontend) | Pass |
| `pnpm test` (frontend) | Pass - 32 files, 221 tests |
| `pnpm build` (frontend) | Pass - 42 routes; `/cart`, `/checkout`, `/checkout/return`, `/orders`, `/orders/[id]` and commerce BFF routes built |
| `pnpm exec playwright test --list` | Pass - 17 tests in 3 files |
| `pnpm lint` (API) | Pass |
| `pnpm test` (API) | Pass - 53 suites, 315 tests |
| `pnpm openapi:check` (API) | Pass |

### Subscription E2E gap and local E2E scope

Full Playwright happy-path subscription creation is not covered: CI runs with
`EMAIL_TRANSPORT=json`, `JOBS_ENABLED=false` and `OUTBOX_POLL_MS=0`, while
subscription creation requires a verified email
(`REQUIRE_VERIFIED_EMAIL_FOR=rx,subscription` default) and production requires
a paid source order with captured authorization. Coverage is provided by API
e2e, frontend BFF handler tests, `AutoRefillForm`/order-detail component tests
(consent, payload with `sourceOrderId` + `consent: true`, error mapping) and the
documented gap in this summary.

The API-backed Playwright suites and API e2e tests need the Docker/PostgreSQL
compose stack and were not executed locally in this environment; the root
`frontend-e2e` CI job runs them against the full stack. Frontend unit,
component, build and contract checks were run locally.
