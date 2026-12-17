# domain-events.md

> **ruby-veterinary Product Requirements Specification (PRS)**
>
> **Document:** Domain Events
>
> **Version:** 2.0.0
>
> **Status:** Living Document
>
> **Owner:** ruby-veterinary
>
> **Classification:** Architecture Standard

---

# Purpose

This document is the catalog of domain events published across ruby-veterinary and the matrix of who publishes and consumes each one. It was rebuilt in M15 from `src/shared/integration/event-registry.ts` and the registered `@EventsHandler` declarations.

Events are the only sanctioned mechanism for one domain to inform another. A domain that needs data another domain owns subscribes to its events or calls a public interface; it never reads foreign tables. See `domain-model.md` for ownership.

---

# Delivery Semantics (truthful runtime behaviour)

- Events are integration facts persisted to `operations.outbox_events` in the publisher's transaction (transactional outbox) and delivered by the outbox dispatcher with retries/backoff and a terminal `dead` state after configured attempts.
- Delivery is **at-least-once**; consumers are idempotent through the event-consumption guard and/or dedupe keys. An event emitted once can be delivered more than once after retry/restart.
- Some events are registered/published for audit or future consumers but have **no registered integration-event handler** in the current code; this is called out in the matrix rather than promising non-existent subscribers.
- Events carry ids, amounts, statuses, and safe URLs only; never card data, provider payloads, message bodies, tokens, or PHI.
- An outbox event that exhausts retries moves to `dead` and raises an Operations alert (`OutboxEventDead`).

---

# Event Catalog

| Event | Publisher | Raised When |
|---|---|---|
| `AppointmentRequested` | Care Coordination | appointment form submitted |
| `IntakeSubmitted` | Care Coordination | new-client intake submitted |
| `IntakeComplete` | Care Coordination | intake accepted and filed |
| `HistoryUploadReceived` | Care Coordination | history upload stored and finalised |
| `CartAbandoned` | Commerce | cart idle past configured threshold |
| `OrderPlaced` | Commerce | order commits |
| `OrderPaymentLinkIssued` | Commerce | Rx approval issues a hosted payment link |
| `PaymentCaptured` | Commerce | payment captured |
| `PaymentFailed` | Commerce | payment failed |
| `PaymentWebhookRejected` | Commerce | webhook signature/amount/reference rejected |
| `OrderCancelled` | Commerce | order cancelled/expired |
| `OrderRefunded` | Commerce | refund succeeds |
| `OrderFulfilmentAdvanced` | Commerce | legal fulfilment transition |
| `OrderFulfilled` | Commerce | all fulfilments terminal-success |
| `DownloadGrantIssued` | Commerce | download grants created |
| `SubscriptionActivated` | Commerce | subscription created |
| `SubscriptionRenewed` | Commerce | renewal succeeds |
| `SubscriptionRenewalFailed` | Commerce | renewal attempt fails |
| `SubscriptionPaused` | Commerce | dunning/stock/Rx/policy pause |
| `SubscriptionCancelled` | Commerce | subscription cancelled |
| `PaymentReconciliationMismatch` | Commerce | reconciliation cannot settle provider success |
| `PrescriptionRequested` | Pharmacy Authorisation | checkout creates pharmacy hold |
| `PrescriptionApproved` | Pharmacy Authorisation | veterinarian approves |
| `PrescriptionRejected` | Pharmacy Authorisation | veterinarian rejects |
| `PrescriptionQueried` | Pharmacy Authorisation | veterinarian queries owner |
| `PrescriptionOwnerResponded` | Pharmacy Authorisation | owner answers query |
| `ChatSessionStarted` | Care Messaging | chat session created |
| `ChatMessageReceived` | Care Messaging | client-visible message persisted (ids only) |
| `EmergencyDetected` | Care Messaging | panic keyword matched; AI bypassed |
| `PrivateDataDetected` | Care Messaging | private-data intent classified; retrieval bypassed |
| `HandoffRequested` | Care Messaging | visitor asks for staff or bot escalates |
| `HandoffAccepted` | Care Messaging | staff claims handoff |
| `HandoffClosed` | Care Messaging | handoff closed or expired |
| `ChatSessionExpired` | Care Messaging | session TTL elapsed |
| `ArticlePublished` | Publishing | article published |
| `ArticleUnpublished` | Publishing | article unpublished/archived |
| `NewsletterSubscriptionRequested` | Publishing | pending subscriber created/refreshed |
| `NewsletterSubscribed` | Publishing | double opt-in confirmed |
| `StaffInvited` | Identity & Access | staff account invited |
| `StaffInvitationAccepted` | Identity & Access | invitation accepted |
| `StaffRoleGranted` | Identity & Access | role granted |
| `StaffRoleRevoked` | Identity & Access | role revoked |
| `StaffDeactivated` | Identity & Access | staff deactivated |
| `StaffReactivated` | Identity & Access | staff reactivated |
| `ClientRegistered` | Identity & Access | client account created |
| `ClientEmailVerified` | Identity & Access | email verification consumed |
| `EmailVerificationRequested` | Identity & Access | verification token issued/reserved |
| `PasswordResetRequested` | Identity & Access | reset token issued |
| `PasswordChanged` | Identity & Access | password reset completed |
| `DataExportReady` | Identity & Access | archive stored and signed URL generated |
| `AccountDeletionRequested` | Identity & Access | deletion request accepted; account disabled |
| `AlertRaised` | Notifications | operations alert persisted or notification dead-letter mapped |
| `NotificationDelivered` | Notifications | delivery sent/dead/suppressed truth recorded |
| `AiProviderUnavailable` | AI Assistant | AI provider failed and fixed fallback returned |
| `OutboxEventDead` | Shared Integration | outbox dispatcher exhausted attempts |

---

# Publisher / Subscriber Matrix

| Event | Publisher | Registered integration-event consumers |
|---|---|---|
| `AppointmentRequested` | Care Coordination | Notifications, Operations |
| `IntakeSubmitted` | Care Coordination | Notifications, Operations |
| `IntakeComplete` | Care Coordination | Notifications |
| `HistoryUploadReceived` | Care Coordination | Operations |
| `CartAbandoned` | Commerce | None registered (event published for outbox/future consumers) |
| `OrderPlaced` | Commerce | Notifications |
| `OrderPaymentLinkIssued` | Commerce | Notifications |
| `PaymentCaptured` | Commerce | Notifications |
| `PaymentFailed` | Commerce | Notifications, Operations |
| `PaymentWebhookRejected` | Commerce | Operations |
| `OrderCancelled` | Commerce | Notifications |
| `OrderRefunded` | Commerce | Notifications |
| `OrderFulfilmentAdvanced` | Commerce | Notifications |
| `OrderFulfilled` | Commerce | None registered (event published for outbox/future consumers) |
| `DownloadGrantIssued` | Commerce | Notifications |
| `SubscriptionActivated` | Commerce | Notifications |
| `SubscriptionRenewed` | Commerce | None registered (event published for outbox/future consumers) |
| `SubscriptionRenewalFailed` | Commerce | Notifications, Operations |
| `SubscriptionPaused` | Commerce | Notifications |
| `SubscriptionCancelled` | Commerce | Notifications |
| `PaymentReconciliationMismatch` | Commerce | None registered (event published for outbox/future consumers) |
| `PrescriptionRequested` | Pharmacy Authorisation | Notifications |
| `PrescriptionApproved` | Pharmacy Authorisation | Commerce, Notifications |
| `PrescriptionRejected` | Pharmacy Authorisation | Commerce, Notifications |
| `PrescriptionQueried` | Pharmacy Authorisation | Notifications |
| `PrescriptionOwnerResponded` | Pharmacy Authorisation | None registered (event published for outbox/future consumers) |
| `ChatSessionStarted` | Care Messaging | None registered (event published for outbox/future consumers) |
| `ChatMessageReceived` | Care Messaging | None registered (event published for outbox/future consumers) |
| `EmergencyDetected` | Care Messaging | Operations |
| `PrivateDataDetected` | Care Messaging | Operations |
| `HandoffRequested` | Care Messaging | Operations |
| `HandoffAccepted` | Care Messaging | None registered (event published for outbox/future consumers) |
| `HandoffClosed` | Care Messaging | None registered (event published for outbox/future consumers) |
| `ChatSessionExpired` | Care Messaging | None registered (event published for outbox/future consumers) |
| `ArticlePublished` | Publishing | None registered (event published for outbox/future consumers) |
| `ArticleUnpublished` | Publishing | None registered (event published for outbox/future consumers) |
| `NewsletterSubscriptionRequested` | Publishing | Notifications |
| `NewsletterSubscribed` | Publishing | Notifications |
| `StaffInvited` | Identity & Access | Notifications |
| `StaffInvitationAccepted` | Identity & Access | None registered (event published for outbox/future consumers) |
| `StaffRoleGranted` | Identity & Access | Notifications |
| `StaffRoleRevoked` | Identity & Access | Notifications |
| `StaffDeactivated` | Identity & Access | None registered (event published for outbox/future consumers) |
| `StaffReactivated` | Identity & Access | None registered (event published for outbox/future consumers) |
| `ClientRegistered` | Identity & Access | Notifications |
| `ClientEmailVerified` | Identity & Access | Notifications |
| `EmailVerificationRequested` | Identity & Access | Notifications |
| `PasswordResetRequested` | Identity & Access | Notifications |
| `PasswordChanged` | Identity & Access | Notifications |
| `DataExportReady` | Identity & Access | Notifications |
| `AccountDeletionRequested` | Identity & Access | Publishing, Commerce, Pharmacy Authorisation, Care Coordination, Client & Patient Records, Care Messaging |
| `AlertRaised` | Notifications | Operations (self-origin mapping), Care Coordination |
| `NotificationDelivered` | Notifications | Care Coordination |
| `AiProviderUnavailable` | AI Assistant | Operations |
| `OutboxEventDead` | Shared Integration | Operations |

---

# Notes

- `AiProviderUnavailable` is raised by the AI Assistant context on provider failure; Operations raises a deduped hourly `ai_provider_unavailable` alert. The chat path returns the fixed safe fallback with `offerHandoff: true` and never charges tokens for that reply.
- `AccountDeletionRequested` fans out to owner-local handlers in Publishing, Commerce, Pharmacy Authorisation, Care Coordination, Client & Patient Records, and Care Messaging; retention rules are documented in `runbooks/data-retention-and-deletion.md`.
- `AlertRaised` is intentionally mapped through Operations' self-origin handler and Care Coordination's form-alert ledger link; it does not loop.
- Handoff naming is canonical (`Handoff*`); no `Handover*` event names exist in code or contract.

---

# Related Documents

| Document | Relationship |
|---|---|
| `domain-model.md` | Domain ownership that this catalog reflects |
| `bounded-context.md` | Integration patterns applied to these events |
| `api-specification.md` | HTTP endpoints that raise the same facts for external callers (webhooks) |
| `functional-requirements.md` | Feature behaviours these events implement |
| `runbooks/resilience-and-performance.md` | Degradation, alerting, and verification procedures |

# Guiding Principle

> **Domains talk through facts, not through each other's tables. If a behaviour cannot be expressed as something that happened, it is not yet designed.**
