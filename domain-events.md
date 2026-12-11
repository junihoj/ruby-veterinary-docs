# domain-events.md

> **ruby-veterinary Product Requirements Specification (PRS)**
>
> **Document:** Domain Events
>
> **Version:** 1.0.0
>
> **Status:** Living Document
>
> **Owner:** ruby-veterinary
>
> **Classification:** Architecture Standard

---

# Purpose

This document is the catalog of domain events published across ruby-veterinary and the matrix of who publishes and consumes each one.

Events are the only sanctioned mechanism for one domain to inform another. A domain that needs data another domain owns subscribes to its events or calls a public interface; it never reads foreign tables. See `domain-model.md` for ownership.

---

# Principles

- Events describe facts that have already happened, never instructions
- Publishing is fire-and-forget within the publishing transaction boundary; consumers must tolerate retries
- Event names are past-tense and domain-scoped
- Ordering is guaranteed only per aggregate (one aggregate's events arrive in order)
- Failed consumers raise an operational alert rather than blocking the publisher

---

# Event Catalog

## Care Coordination

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `AppointmentRequested` | request id, contact name/phone/email, pet name/species, reason, urgency, preferred windows | Appointment form submitted |
| `IntakeSubmitted` | submission id, contact name/phone/email, user id, existing-client flag, upload ids | New-client registration submitted |
| `IntakeComplete` | submission id, client id, pet ids, user id, contact name/email, pet names | Staff accepted and filed an intake |
| `HistoryUploadReceived` | file id, submission id, format | PDF/JPEG stored successfully |

## Commerce

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `CartAbandoned` | cart id, items, owner reference | Cart idle past threshold |
| `OrderPlaced` | order id, items, fulfilment method | Checkout completed |
| `PaymentCaptured` | order id, gateway reference, amount | Gateway confirmed capture |
| `PaymentFailed` | payment id, order id, failure code | Gateway declined or errored |
| `PaymentWebhookRejected` | hour bucket, reason | A payment webhook failed signature verification |
| `SubscriptionRenewalFailed` | subscription id, due period, reason | A due auto-refill could not be served (stock, gateway, or policy) |
| `OrderFulfilled` | order id, method (ship / pickup) | Order handed to customer or carrier |
| `SubscriptionActivated` | subscription id, cadence, next billing date | Auto-refill enrolment confirmed |
| `SubscriptionCancelled` | subscription id, reason | Owner or staff cancelled |

## Pharmacy Authorisation

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `PrescriptionRequested` | request id, order id, pet id, owner user id, veterinarian user id, order item ids | Checkout placed the pharmacy hold (published by Pharmacy after the request rows commit) |
| `PrescriptionApproved` | request id, order id, pet id, owner user id, veterinarian user id, note | Veterinarian authorised |
| `PrescriptionRejected` | request id, order id, pet id, owner user id, veterinarian user id, reason code/text | Veterinarian declined |
| `PrescriptionQueried` | request id, order id, pet id, owner user id, veterinarian user id, reason code, question | Veterinarian requested more information |

All four events are published by Pharmacy Authorisation (post-commit, never inside the decision transaction); `eventName` strings match the table exactly (PascalCase, as with every other integration event). Commerce consumes `PrescriptionApproved` (release to `paid` once payment is captured) and `PrescriptionRejected` (cancel order, release stock, refund if captured). Notifications consumes all four for owner/veterinarian email and resolves pet names through Care Coordination.

## Care Messaging

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `ChatSessionStarted` | session id, conversation id, client type | Anonymous chat session created (web cookie or mobile bearer) |
| `ChatMessageReceived` | message id, conversation id, session id, direction, sender type, frame type, conversation seq | A client-visible message is persisted (inbound or staff). Ids only; bodies never enter the outbox |
| `EmergencyDetected` | conversation id, session id, message id | Panic keyword matched; AI bypassed |
| `PrivateDataDetected` | conversation id, session id, message id | Private-data intent classified; retrieval bypassed |
| `HandoffRequested` | handoff id, conversation id, provider, reason | Bot paused; provider thread created |
| `HandoffAccepted` | handoff id, conversation id, actor user id (null for provider-native) | Exactly one staff caller claimed the handoff |
| `HandoffClosed` | handoff id, conversation id, reason | Staff closed the handoff or the sweeper resolved it |
| `ChatSessionExpired` | session id, conversation id, was-handoff flag | Session TTL elapsed during a sweeper sweep |

## Clinic Content, Publishing, Identity

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `ArticlePublished` | article id, author id, category, slug | Staff published an article |
| `ArticleUnpublished` | article id, reason | Article withdrawn |
| `NewsletterSubscriptionRequested` | subscriber id, email, source, confirmation URL, unsubscribe URL, consent version | Pending subscriber created or refreshed; drives the confirmation email |
| `NewsletterSubscribed` | subscriber id, email, source, unsubscribe URL | Pending subscriber confirmed the double opt-in (only on the real transition) |
| `ClientRegistered` | client id, user id | New client account created |
| `StaffRoleGranted` | user id, role | Practice manager granted a role |

## Notifications (raised, not a consumer of itself)

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `AlertRaised` | alert id, type, severity, source type/id, title, summary; M9 delivery fields retained (`deliveryId`, `templateId`, correlation, message) | Operations persisted a new alert (M10), or a notification delivery reached the terminal `dead` state (M9) |
| `NotificationDelivered` | delivery id, template id, recipient, status (`sent` \| `dead` \| `suppressed`), provider message id, correlation, error | A transport result or terminal delivery state exists; a queued row never emits this |

## Shared Integration

| Event | Payload Essentials | Raised When |
|-------|--------------------|-------------|
| `OutboxEventDead` | original event id, event name, attempts, truncated last error, dead time | The outbox dispatcher moved an event to `dead` |

---

# Publisher / Subscriber Matrix

| Event | Publisher | Subscribers |
|-------|-----------|-------------|
| `AppointmentRequested`, `IntakeSubmitted`, `HistoryUploadReceived` | Care Coordination | Notifications, Operations |
| `OrderPlaced` | Commerce | Pharmacy Authorisation (if Rx items), Notifications |
| `PaymentCaptured` | Commerce | Notifications |
| `PaymentFailed`, `PaymentWebhookRejected`, `SubscriptionRenewalFailed` | Commerce | Operations |
| `SubscriptionActivated` | Commerce | Notifications |
| `PrescriptionRequested` | Pharmacy Authorisation | Notifications (veterinarian alert), Operations |
| `PrescriptionApproved` / `PrescriptionRejected` / `PrescriptionQueried` | Pharmacy Authorisation | Commerce (release or release-hold), Notifications |
| `ChatSessionStarted`, `ChatSessionExpired` | Care Messaging | Operations |
| `ChatMessageReceived` | Care Messaging | Operations (shared inbox) |
| `EmergencyDetected` | Care Messaging | Operations (critical alert) |
| `PrivateDataDetected` | Care Messaging | Operations (warning alert) |
| `HandoffRequested` | Care Messaging | Operations (shared inbox + alert) |
| `HandoffAccepted`, `HandoffClosed` | Care Messaging | Operations (state updates) |
| `ArticlePublished` | Publishing | Clinic Content (render), Notifications (digest) |
| `NewsletterSubscriptionRequested` | Publishing | Notifications (confirmation email) |
| `NewsletterSubscribed` | Publishing | Notifications (welcome email), Operations |
| `ClientRegistered` | Identity & Access | Care Coordination, Notifications |
| `NotificationDelivered` | Notifications | Care Coordination (form-alert truth), Operations |
| `AlertRaised` | Operations (persisted alerts); Notifications (M9 delivery failures) | Operations (maps delivery dead letters; ignores self-origin alerts); Care Coordination (links form ledger rows) |
| `OutboxEventDead` | Shared integration (outbox dispatcher) | Operations (`outbox_dead`) |

Operations owns alert state. Other contexts publish facts only; the
`operations.alerts` table has a single writer (`AlertService.raise`). Event
replays are absorbed by the outbox consumption guard and by dedupe keys, so a
replayed source event does not duplicate or re-open an alert.

---

# Acceptance Criteria

The event catalog is considered complete when:

- Every cross-domain dependency drawn in `domain-model.md` has at least one corresponding event
- Every event has exactly one publisher
- Every subscriber can be built without querying the publisher's tables
- Emergency-path events (`EmergencyDetected`, `HandoverRequested`) have retry and alerting behaviour defined

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `domain-model.md` | Domain ownership that this catalog reflects |
| `bounded-context.md` | Integration patterns applied to these events |
| `api-specification.md` | HTTP endpoints that raise the same facts for external callers (webhooks) |
| `functional-requirements.md` | Feature behaviours these events implement |

# Guiding Principle

> **Domains talk through facts, not through each other's tables. If a behaviour cannot be expressed as something that happened, it is not yet designed.**
