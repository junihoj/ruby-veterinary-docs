# domain-model.md

> **ruby-veterinary Product Requirements Specification (PRS)**
>
> **Document:** Domain Model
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

This document defines the business domains of the ruby-veterinary platform, the entities each domain owns, and how the domains depend on one another.

It is the bridge between the feature checklists in `functional-requirements.md` and the technical decomposition in `bounded-context.md`. It deliberately stops short of table and column design, which belongs in `data-model/`.

---

# Core Domains

- Clinic Content
- Publishing
- Care Coordination
- Commerce
- Pharmacy Authorisation
- Care Messaging
- Client & Patient Records
- Identity & Access
- Notifications
- Operations

---

# Guiding Principles

- **Modular monolith first** - one NestJS application with hard module boundaries; split only when justified
- **Domain-Driven Design** - each domain owns its entities and business rules
- **Strong consistency for commerce and pharmacy** - orders, payments, and prescription decisions never rely on eventual consistency
- **Event-driven collaboration** - domains notify each other through domain events, not by reaching into each other's tables
- **Safety rails are domain rules** - the prescription guardrail lives in the Pharmacy domain, enforced in code, not in UI logic

---

# Domain Summary

### Clinic Content

The public-facing description of the clinic: what it does, what it costs, who works there, when it is open, and how to reach it. This domain owns the three-second emergency clarity requirement.

**Owns:** Service catalog pages with baseline pricing, staff profiles with credentials and accreditations, clinic hours and holiday hours, physical address and phone numbers, static information pages, downloadable care documents (post-op sheets, travel certificates, liability waivers), privacy policy and cookie consent pages.

**Key Entities:** Service, StaffProfile, ClinicLocation, BusinessHours, InformationPage, DownloadableDocument

### Publishing

The educational content engine: clinician-authored articles designed to build trust and local search authority.

**Owns:** Articles and their rich text bodies, categories (for example Dog Care, Cat Care, Puppy/Kitten Tips), tags (for example Nutrition, Seasonal Safety), article authors as references to staff profiles, owner-local article images, slug history and canonical redirect resolution, newsletter subscriber list and admin export, per-article SEO metadata (meta title, description, clean URL), related-article associations.

**Key Entities:** Article, ArticleSlugHistory, ArticleImage, Category, Tag, NewsletterSubscriber, SeoMetadata

**Explicitly out of scope:** social sharing, commenting, and syndication remain out of scope (recorded in PRD gap notes); the API supplies redirect mappings, not front-end/CDN redirect rendering.

### Care Coordination

The request surface between owners and the clinic: turning a website visit into scheduled care.

**Owns:** Appointment requests (owner details, pet details, reason for visit, preferred time windows), new-client registration submissions, uploaded medical history files, submission routing to clinic email, admin alerts raised when a form arrives.

**Key Entities:** AppointmentRequest, IntakeSubmission, HistoryUpload, FormSubmissionAlert

### Commerce

The storefront and everything between browsing and fulfilment.

**Owns:** Product catalog in seven types (simple, variable, grouped, external/affiliate, virtual, downloadable, and composite with configurable component slots), product categories (Prescription Medication, Therapeutic Diets, General Pet Supplies), search and filters (pet type, life stage, health condition), shopping cart, order lifecycle, tax and shipping calculation, fulfilment choice (home shipping, free in-clinic/curbside pickup, or digital), payment capture through the tokenised gateway, auto-refill and subscription billing.

**Key Entities:** Product, ProductVariant, CompositeSlot, GroupedMember, DownloadFile, DownloadGrant, ProductCategory, Cart, CartItem, Order, OrderItem, Fulfilment, FulfilmentEvent, Payment, PaymentRefund, Subscription, SubscriptionRenewal

**M11 lifecycle:**

```text
pending_payment ──capture──▶ paid ──fulfilment──▶ fulfilling ──all terminal──▶ fulfilled
awaiting_prescription ──all approved──▶ awaiting_payment ──capture──▶ paid
pending_payment | awaiting_prescription | awaiting_payment ──cancel/expiry──▶ cancelled
paid | fulfilling ──refund ledger──▶ refunded
```

- Rx orders are approve-then-pay: no payment attempt exists before clinical
  approval.
- Fulfilment is a method-specific state machine
  (`ship: pending → packed → shipped → delivered`,
  `pickup: pending → ready_for_pickup → picked_up`,
  `digital: pending → delivered`) with an append-only event per transition.
- Payments retain only provider references/statuses/authorization codes; refunds
  are an auditable ledger and converge totals transactionally.
- Subscriptions are physical-only, require a stored payment method, and renew on
  the durable pg-boss schedule with dunning. Rx products are never auto-refilled.

**M12 catalog lifecycle:**

```text
draft ──submit-review──▶ in_review ──publish──▶ published ──unpublish──▶ draft
  │                          │                      │
  └────────publish───────────┘                      └──archive──▶ archived
        (review not required)                                     │
                                                                  └──restore──▶ draft
                                                                     (catalog:restore)
```

- Catalog onboarding is API-complete: variants, options, stock ledger, media,
  categories, facets, composite slots/options, grouped members, and download
  files.
- Publishing is a validated transition (`422 PRODUCT_NOT_SELLABLE` with
  machine-readable blockers), not a raw boolean flip. `catalog_status` drives
  the workflow and `published` remains the public-read switch.
- The stock ledger is append-only; manual adjustments, sales, and refund
  restocks all write movements and reconcile to on-hand stock.
- Existing published products are not retroactively hidden. A read-only
  sellability report surfaces current debt; routine edits to live products are
  not blocked by unrelated checklist gaps.
- `catalog:publish` and `catalog:restore` are permission checks; default holder
  is `practice_manager` only.

### Pharmacy Authorisation

The clinical guardrail that sits inside checkout. This domain is small but carries the highest risk: no prescription-only product may leave without a veterinarian's decision.

**Owns:** Prescription authorisation requests raised by checkout, the mandatory patient-and-vet association (pet name and primary veterinarian on file), the review queue, veterinarian decisions (approve, reject, query), decision audit trail.

**Key Entities:** PrescriptionRequest, PrescriptionDecision, PatientAssociation

### Care Messaging

The omnichannel front door: automated triage with a guaranteed path to a human.

**Owns:** Web, mobile, Telegram (and future WhatsApp) conversations, deterministic safety classifiers, AI-assisted triage, provider-neutral handoff state, and the shared inbox used by multiple receptionists. Telegram is a provider transport, not the inbox model.

**Key Entities:** Conversation, BotRule, MenuFlow, HandoffSession, BusinessHoursProfile, InboxMessage

### Client & Patient Records

The relationship data that makes care personal and that pharmacy authorisation depends on.

**Owns:** Client records (linked to identity accounts), pets and their basic profile, medical history references, each pet's primary veterinarian on file.

**Key Entities:** Client, Pet, MedicalHistoryRecord, PrimaryVeterinarianLink

### Identity & Access

Who anyone is, and what they are allowed to do.

**Owns:** Client accounts, staff accounts, roles (receptionist, veterinarian, vet technician, practice manager) treated additively, sessions, authentication, email verification, password reset tokens, account data-export requests, account deletion requests, staff-only access policies. Context data stays with its owning context: deletion and export fan out through integration events and facade reads.

**Key Entities:** User, Role, Session, StaffMembership, PasswordResetToken, EmailVerificationToken, DataExportRequest, DeletionRequest

### Notifications

The delivery layer for everything the system needs to tell someone.

**Owns:** Email routing for form submissions, admin alerts for form submissions and bot escalations, newsletter delivery, out-of-hours auto-responses triggered by messaging.

**Key Entities:** Notification, DeliveryChannel, AlertSubscription

### Operations

The staff-facing control surface.

**Owns:** Operational alert state (dedupe, acknowledgement, resolution), the live operations dashboard, the append-only audit trail, idempotency/outbox support, and operational monitoring scans.

**Key Entities:** Alert, AuditLog, DashboardPreference

---

# Cross-Domain Dependencies

```
                    +------------------+
                    |    Identity &    |
                    |      Access      |
                    +--------+---------+
                             | authorises
        +--------------------+--------------------+
        |                    |                    |
+-------v--------+  +--------v---------+  +-------v--------+
| Clinic Content |  | Care Coordination|  |  Publishing    |
+-------+--------+  +--------+---------+  +-------+--------+
        |                    |                    |
        |             +------v-------+            |
        |             | Client &     |            |
        +------------>| Patient      |<-----------+ (author byline)
                      | Records      |
                      +------+-------+
                             |
              +--------------+--------------+
              |                             |
      +-------v--------+            +-------v--------+
      |   Commerce     +----------->|   Pharmacy     |
      +-------+--------+  requires  | Authorisation  |
              |                     +----------------+
      +-------v--------+
      | Notifications  |<---- (alerts from every domain)
      +----------------+

      Care Messaging  --->  Notifications + Care Coordination (human handoff)
      Operations      --->  reads every domain through facades; owns alert + audit state
```

Dependency rules:

- Commerce may depend on Client & Patient Records and Pharmacy Authorisation, never the reverse
- Pharmacy Authorisation reads patient data but never writes commerce state; the decision flows back as an event
- Publishing references Clinic Content (staff profiles) read-only
- Notifications is a leaf: nothing depends on it, and it may be degraded without blocking a core flow
- Operations reads through each domain's public interface; it owns only alert, audit, and idempotency/outbox state

---

# Key Domain Events

The full catalog with publisher/subscriber assignments lives in `domain-events.md`. The events that matter most to this model:

- `AppointmentRequested`, `IntakeSubmitted` (Care Coordination)
- `OrderPlaced`, `PaymentCaptured`, `OrderFulfilled` (Commerce)
- `PrescriptionRequested`, `PrescriptionApproved`, `PrescriptionRejected` (Pharmacy Authorisation)
- `EmergencyDetected`, `HandoffRequested`, `HandoffAccepted`, `HandoffClosed`, `ChatMessageReceived` (Care Messaging)
- `AlertRaised` (Operations-persisted alerts; Notifications dead letters are mapped in)
- `OutboxEventDead` (shared integration; raises `outbox_dead`)

---

# Aggregate Roots

| Aggregate | Root | Notes |
|-----------|------|-------|
| Order | `Order` | Contains order lines, fulfilment, payment reference; strongly consistent |
| Prescription | `PrescriptionRequest` | Decision history is append-only and audited |
| Appointment | `AppointmentRequest` | Status lifecycle from submitted to triaged |
| Conversation | `Conversation` | Messages, menu state, and handoff state move together |
| Product | `Product` | Variants, grouped members, composite slots, and download files belong to it; stock is per-variant |
| Client | `Client` | Pets and history belong to it |
| Article | `Article` | Body, SEO metadata, and category links publish together |

---

# Acceptance Criteria

The domain model is considered correct when:

- Every checklist item in `functional-requirements.md` maps to exactly one owning domain
- No domain reads another domain's tables directly
- Every cross-domain interaction is either an inbound request through a public interface or a published domain event
- Pharmacy guardrail rules are expressed as domain rules, not UI behaviour

---

# Related Documents

| Document | Relationship |
|----------|-------------|
| `functional-requirements.md` | Feature source of truth this model must cover |
| `domain-events.md` | Event catalog for cross-domain communication |
| `bounded-context.md` | Context map, ownership, and integration patterns |
| `data-model/` | Table-level design derived from these entities |
| `architectural-decision-record.md` | Why a modular monolith with PostgreSQL was chosen |

# Guiding Principle

> **Every domain owns its rules and nothing borrows another domain's tables. A feature that cannot be explained as a domain owning an entity and publishing an event is a feature that will not survive contact with the second release.**

---

## M13 — Staff lifecycle and content administration

Staff lifecycle: `invited → active → suspended → active`, with soft delete
reserved for account removal. Invitations are one-time signed tokens; accepting
sets a password and activates the account. Role changes, deactivation, and
reactivation bump the access-token version so old tokens fail on the next
request.

Content administration keeps the M7/M12 model: services, staff profiles, and
articles are drafts until an explicit publish. `content:write` covers
create/edit and media upload; `content:publish` covers publish/unpublish/archive;
`content:delete` covers deletes. None implies another. Alt text (or an explicit
decorative flag) is required on publish for services, staff profiles, products,
and article images; existing live content is not retroactively hidden.
