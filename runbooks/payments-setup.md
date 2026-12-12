# Payments Setup — Paystack / NGN

**Status:** Living Document
**Last Updated:** 2026-12-12
**Audience:** Operators, backend engineers, finance

---

# Purpose

Configure and operate hosted payments for the Ruby Veterinary service on
Paystack in NGN, including webhooks, refunds, cancellation, reconciliation, and
the release gate for go-live.

---

# Preconditions (release gate)

M11 is code-complete but **must not be released** until the owner confirms:

- [ ] The NGN catalogue price list (products/variants re-priced by an approved
      data migration; amounts are not changed by deployment).
- [ ] The VAT rate (`VAT_RATE_PERCENT`; default 7.5%).
- [ ] The flat shipping fee in minor units (`SHIPPING_FLAT_AMOUNT`; default 0).
- [ ] The Paystack merchant account is approved for **NGN** settlement and the
      business KYC is complete.

Until then, development and e2e use `PAYMENT_PROVIDER=mock` with NGN amounts and
the deterministic mock gateway.

---

# Environment

```dotenv
CLINIC_CURRENCY=NGN
VAT_RATE_PERCENT=7.5
SHIPPING_FLAT_AMOUNT=0
PAYMENT_PROVIDER=paystack
PAYSTACK_SECRET_KEY=sk_live_...
PAYSTACK_PUBLIC_KEY=pk_live_...
PAYSTACK_API_BASE_URL=https://api.paystack.co
PAYSTACK_TIMEOUT_MS=10000
PAYMENT_CALLBACK_URL=https://<frontend>/checkout/complete
PAYMENT_WINDOW_HOURS=24
RX_PAYMENT_WINDOW_HOURS=72
RX_DECISION_WINDOW_DAYS=14
SUBSCRIPTIONS_RENEWAL_CRON=*/5 * * * *
SUBSCRIPTIONS_MAX_ATTEMPTS=3
SUBSCRIPTIONS_RETRY_DAYS=1,3,5
```

Production boot fails if `PAYMENT_PROVIDER=mock`, if the secret key is missing,
or if the currency is unsupported by Paystack. Test and live keys are separate;
never commit either.

---

# Paystack dashboard

1. **API keys** — copy the secret/public key into the API environment (secret
   only on the server).
2. **Webhook URL** — set `https://<api-host>/api/v1/webhooks/payments`.
   Paystack signs every delivery with `x-paystack-signature`
   (HMAC-SHA512 of the raw body using the secret key). Do not enable a second
   shared-secret scheme for Paystack.
3. **Callback URL** — must match `PAYMENT_CALLBACK_URL`; it only returns the
   browser to the front end, never marks an order paid. Payment truth is the
   webhook or reconciliation.
4. **Refunds** — enable refunds; partial refunds are supported by the adapter.
5. **Stored methods** — renewals charge the authorization code returned on the
   first successful payment. Ensure the account permits recurring charges.

---

# Flow

1. Non-Rx checkout reserves stock, creates a pending payment, and returns
   `paymentUrl` (hosted checkout).
2. Rx checkout creates `awaiting_prescription` with **no payment**. On approval
   the order becomes `awaiting_payment` and the payment link is emailed and
   returned on the order.
3. Paystack calls the webhook. The API verifies the signature, dedupes by event
   id, compares amount/currency to the stored payment, then captures: settle
   stock, issue download grants, complete digital fulfilment, emit
   `PaymentCaptured`.
4. Failures cancel the order and release stock; expiry jobs enforce the
   reservation window.
5. The hourly reconciliation job settles a missed success only when amount and
   currency match; otherwise it raises a critical mismatch alert.

---

# Refunds and cancellations

- Admin refund: `POST /api/v1/admin/orders/{id}/refunds` with an
  `Idempotency-Key`. Amount omitted = full remaining captured balance.
- The ledger row is created before the provider call. A provider failure leaves
  it `failed` and returns `503`; retry with the same key.
- Full refund sets payment `refunded` and order `refunded`; partial leaves the
  fulfilment state.
- Cancelling an unpaid order releases the hold. Cancelling a paid/fulfilling
  order refunds it. Fulfilled orders must use a refund.
- Restock is explicit and only for physically returned goods.

---

# Monitoring

- Alert on `payment_failed`, `PaymentWebhookRejected` (`invalid_signature`,
  `unknown_reference`, `amount_mismatch`, `reconciliation_mismatch`), and
  `SubscriptionRenewalFailed`.
- `amount_mismatch` and `reconciliation_mismatch` are critical: investigate the
  provider dashboard before touching any order.
- Watch stale `pending_payment`/`awaiting_payment` orders; the expiry job should
  clear them within 15 minutes of the window elapsing.
- Watch `subscription_renewals` rows stuck `pending` and subscriptions with
  rising `renewal_attempts`.

---

# Troubleshooting

| Symptom | Likely cause | Action |
|---|---|---|
| `401 INVALID_SIGNATURE` | Wrong secret or body re-serialised by a proxy | Verify secret; ensure the raw body reaches the API unchanged |
| Webhook 200 but order unpaid | Unknown reference or amount mismatch | Check provider reference and amount; review Operations alert |
| `503 DEPENDENCY_UNAVAILABLE` at checkout | Paystack timeout/outage | Order is compensated away; retry later; check provider status |
| Refund `503` | Provider declined/timeout | Retry with the same `Idempotency-Key` |
| Order stuck `awaiting_payment` | Session issuance failed | Reconciliation retries sessions hourly; check owner email and Paystack config |
| Subscription paused | Stock/Rx/dunning exhausted | Fix stock/payment method; resume requires a stored authorization |

---

# Verification checklist

- [ ] Boot with `PAYMENT_PROVIDER=paystack` and live/test keys succeeds.
- [ ] A test payment returns `paymentUrl` and captures via webhook.
- [ ] Bad signature answers `401`; duplicate event is a no-op.
- [ ] Amount mismatch is acknowledged, never applied, and alerted.
- [ ] Refund succeeds and converges payment/order totals.
- [ ] Rx order shows no payment before approval; approval issues a link.
- [ ] Expiry and reconciliation jobs are scheduled and visible in pg-boss.

---

# Related Documents

| Document | Relationship |
|---|---|
| `../implementations/m11.md` | Milestone plan and acceptance criteria |
| `../architectural-decision-record.md` | ADR-0019 |
| `../data-model/commerce.md` | Orders, payments, refunds, fulfilments, subscriptions |
| `../api-specification.md` | Endpoint and error contracts |
| `email-notifications.md` | Order/payment email delivery |
