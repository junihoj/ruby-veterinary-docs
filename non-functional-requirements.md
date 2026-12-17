# Veterinary Website - Non-Functional Requirements (NFRs) Checklist

## 1. Security & Compliance
- [ ] **Data Encryption**: All data transmitted between the user's browser and the website must be secured using SSL/TLS encryption (HTTPS).
- [ ] **Payment Security**: The e-commerce module must comply with PCI-DSS Level 1 standards by utilizing external tokenized payment gateways (e.g., Stripe, PayPal) so card data is never stored on your servers.
- [ ] **Privacy Compliance**: The site must feature a clear Privacy Policy and a Cookie Consent Banner to comply with data privacy laws regarding client and pet information.
- [ ] **WhatsApp Integrity**: Patient conversations containing medical context or prescription requests must pass through officially verified WhatsApp Business APIs to ensure messaging compliance.

---

## 2. Performance & Speed
- [ ] **Page Load Time**: The homepage and critical emergency pages must load in under 3 seconds on standard 4G mobile connections to prevent user drop-off during urgent situations.
- [ ] **Automatic Image Optimization**: The Content Management System (CMS/Blog) and product catalog must compress images (e.g., converting to WebP) to prevent heavy media files from slowing down the site.
- [ ] **Bot Response Latency**: Automated responses from the WhatsApp chatbot must trigger within 2 seconds of a user's prompt to maintain an active conversational flow.

---

## 3. Usability & Accessibility
- [ ] **Mobile-First Responsiveness**: The layout must adjust fluidly to mobile screens, featuring large, thumb-friendly tap targets and sticky contact options, as the majority of local emergency searches occur on smartphones.
- [ ] **Web Accessibility (ADA Compliance)**: The website structure should align with WCAG 2.1 AA guidelines, incorporating high-contrast text, clear keyboard-only navigation options, and descriptive alt-text for images.
- [ ] **3-Second UX Clarity**: A user landing on any page must be able to visually identify the emergency instructions, physical location, and direct phone number within 3 seconds of arrival.

---

## 4. Reliability & Availability
- [ ] **Website Uptime**: The chosen hosting infrastructure or website builder must guarantee a minimum of 99.9% uptime to remain accessible 24/7.
- [ ] **Graceful Degradation**: If an external integration fails (e.g., the booking widget crashes or the WhatsApp API times out), the website must automatically display fallback plain text instructions or direct phone alternatives.

---

## 5. Scalability & Maintainability
- [ ] **No-Code Back Office**: The blogging platform and product manager must be completely manageable via a visual editor, allowing non-technical veterinary staff to add posts or alter item prices easily.
- [ ] **Catalog Scalability**: The store architecture must support scaling from initial inventory sizes up to hundreds of distinct product SKUs without causing page latency or checkout delays.


---

# M15 Evidence Status

Checkboxes above remain unchecked unless the end-to-end requirement is proven.
M15 adds API-side evidence and links it explicitly:

| Requirement | Status | Evidence / remaining owner |
|---|---|---|
| Graceful Degradation | Partial ? API implemented | Public stale-if-error reads, checkout 503/compensation, intake persistence + retryable SMTP, storage/AI/Telegram failure handling and tests (`test/m15.e2e-spec.ts`, unit specs, `runbooks/resilience-and-performance.md`). Front-end fallback text/phone display remains separate. |
| WhatsApp Integrity | Not applicable yet | WhatsApp is a planned later phase; current architecture is web chat + Telegram. Scope the requirement to the phase when WhatsApp ships. |
| Bot Response Latency (2 s) | Not proven end-to-end | API smoke budgets for chat session creation (k6/Node perf tooling); real assistant latency, WhatsApp/Telegram transport, and deployed environment measurement remain unproven. |
| Page Load Time / Automatic Image Optimization | Not proven here | WebP renditions and media validation exist in the API; page timing/CDN/front-end image usage require front-end/deployment evidence. |
| Privacy Compliance | Partial / owner action | API has account export, deletion request workflow, privacy-safe logging/audit, and `runbooks/data-retention-and-deletion.md` open legal questions. Privacy policy, cookie consent banner, and legal review are front-end/owner items. |
| 99.9% Availability / Uptime | Not proven | Requires hosting/SLO measurement; API has health probes and degraded-mode handling. |
| Catalog Scalability | Partial | Product/catalog API coverage complete; perf smoke covers catalog list/detail. Capacity at hundreds of SKUs and deployed load still need staging measurement. |
| No-Code Back Office | Partial | API supports catalog, clinic content, media, and staff admin; visual editor UI is separate front-end work. |
| Mobile-First / Accessibility / 3-Second UX Clarity | Not proven here | Front-end/deployment requirements; API exposes alt text, media renditions, and public content reads. |
| Payment Security | API side implemented | Hosted checkout (Paystack) keeps card data off API; mock refused in production; webhook raw-body signature verification/dedupe/alerting. PCI attestation/owner account remain external. |

M15 tooling: `pnpm perf:smoke` / `pnpm perf:full` (k6), `pnpm ai:eval`, dependency
audit allowlist, secret scanning, and production configuration assertions. See
`implementations/api/api-implementation-summary.md` v2.0.0 for the closure matrix.
