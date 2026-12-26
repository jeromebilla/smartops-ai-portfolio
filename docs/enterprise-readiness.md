# SmartOps AI — Enterprise Readiness Summary

> **Assessment Status:** Proof of Concept (PoC) — **Not Production Ready**  
> **Scope:** Evaluates the current implemented SmartOps AI codebase (including Enhancements 1–3) against practical enterprise requirements. All current-state claims are verified against repository source code and `docs/solution-architecture.md`. No certifications, compliance achievements, performance benchmarks, or live enterprise integrations are claimed.

---

## 1. Executive Summary

SmartOps AI demonstrates a clean, well-structured manufacturing purchase order processing workflow combining **server-side Google Gemini extraction** (`gemini-helium`), **field-level confidence and extraction validation**, **deterministic business validation (Rules 1–6)**, **exception management**, **human-controlled approval**, **append-only audit history**, and **live AI performance telemetry**.

From an **enterprise readiness perspective**, SmartOps AI is a **strong functional Proof of Concept**, not a production system. Its core design principles — strict separation of AI extraction from deterministic rule evaluation, server-side secret handling, privacy-minimized extraction (`store: false`), human-in-the-loop controls, and honest metrics reporting — establish a sound architectural foundation. However, critical enterprise prerequisites remain **not implemented**, including real authentication and RBAC, managed database storage, encryption-at-rest governance, automated backup/recovery, rate limiting, centralized observability, and live ERP/inventory integrations.

**Overall Readiness Verdict:** **Suitable for stakeholder demonstration, technical review, and controlled synthetic-data pilot scoping.** **Not suitable** for real customer purchase orders, PII, or production commercial operations without completing Stages 1 and 2 of the improvement roadmap below.

---

## 2. Current Solution Overview

- **Frontend:** React 19 + Vite 8 + TypeScript + Tailwind CSS v4 (`src/App.tsx`, six navigation sections: Dashboard with `Overview` / `AI Performance` / `Architecture` tabs, Purchase Orders, Document Processing, Exceptions, Approvals, Audit Trail).
- **Backend:** Single Express 4 server (`server.ts`, port `3000`) serving 15 API route handlers across 14 paths.
- **External AI Service:** Google Gemini API via `@google/genai` (`model: 'gemini-helium'`, server-side only using `process.env.GEMINI_API_KEY`, `store: false`, `thinking_level: 'low'`, structured JSON schema).
- **Validation & Oversight:**
  - Client-side extraction assessment (`src/utils/extractionAssessment.ts`) checking confidence, formats, completeness, arithmetic (`±0.01`), and internal consistency.
  - Server-side deterministic business validation engine (`src/server/businessValidationEngine.ts`) executing Rules 1–6 against fictional catalogue data (`src/data/productCatalogue.ts`, 10 SKUs, `AUD`).
  - Human approval gate (`src/server/approvalAndAuditStore.ts`) enforcing server-side eligibility checks under a single simulated actor (`SIMULATED_ACTOR = 'Demo User'`).
- **Persistence:** Six local versioned JSON files under `data/` (`saved-purchase-orders.json`, `ai-extraction-events.json`, `validation-runs.json`, `managed-exceptions.json`, `approval-decisions.json`, `audit-events.json`) written atomically via temp file + `fs.renameSync`.
- **Sample / Demo Data:** Fictional POs, previews, and static dashboard chart series (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`) in `src/data/mockData.ts`.

---

## 3. Enterprise Readiness Assessment Table

Status legend:
- **Implemented:** Verified as present and operating as described in this PoC.
- **Partially implemented:** Basic PoC mechanism exists, but enterprise-grade depth/hardening is missing.
- **Not implemented:** Absent from the current codebase.
- **Requires further assessment:** Depends on organisational policy, vendor agreements, hosting environment, or legal/regulatory review outside this codebase.

| Area | Sub-Domain | Status | Primary Evidence |
| --- | --- | --- | --- |
| **A. Security & Privacy** | Server-side Gemini API key management | **Implemented** | `server.ts` (`getGeminiClient`), `.env.example`, no keys in `src/` |
| **A. Security & Privacy** | Document upload validation & handling | **Partially implemented** | `ALLOWED_MIME_TYPES`, `hasValidMagicBytes`, `MAX_UPLOAD_BYTES` (10 MB) |
| **A. Security & Privacy** | Data storage access controls | **Not implemented** | Unauthenticated `/api/*` routes; local `data/*.json` files |
| **A. Security & Privacy** | Encryption in transit & at rest | **Requires further assessment** | Transit TLS depends on hosting proxy; no app/DB encryption at rest |
| **A. Security & Privacy** | Authentication & RBAC | **Not implemented** | Hardcoded `SIMULATED_ACTOR = 'Demo User'` |
| **A. Security & Privacy** | Sensitive info & document retention | **Partially implemented** | `store: false` on Gemini calls; metadata-only logs; no formal retention/erasure policy |
| **B. AI Governance & Oversight** | Structured Gemini extraction & anti-fabrication | **Implemented** | `PURCHASE_ORDER_EXTRACTION_JSON_SCHEMA`, `validateAndNormalizeExtraction` |
| **B. AI Governance & Oversight** | Qualitative confidence indicators | **Partially implemented** | `high`/`medium`/`low`/`null` badges & explainer; not statistically calibrated |
| **B. AI Governance & Oversight** | Extraction validation & error detection | **Implemented** | `src/utils/extractionAssessment.ts` (format, math, completeness, consistency) |
| **B. AI Governance & Oversight** | Human review & manual correction | **Implemented** | `ExtractionReviewPanel.tsx`, `originalExtraction` vs `savedExtraction` snapshots |
| **B. AI Governance & Oversight** | Deterministic business validation | **Implemented** | `src/server/businessValidationEngine.ts` (Rules 1–6, zero AI calls) |
| **B. AI Governance & Oversight** | Approval controls & audit events | **Partially implemented** | Server-side eligibility & append-only APIs; no user identity or SoD |
| **B. AI Governance & Oversight** | AI limitations & hallucination controls | **Partially implemented** | Prompt rules + validation + human gate; no benchmarked eval suite |
| **C. Data Management & Auditability** | JSON-based persistence | **Partially implemented** | Atomic temp-file + rename writes in `data/*.json` (single-node PoC only) |
| **C. Data Management & Auditability** | Data integrity & backups | **Not implemented** | No ACID DB, optimistic concurrency, automated backups, or checksums |
| **C. Data Management & Auditability** | Audit event recording | **Partially implemented** | Append-only `data/audit-events.json` via API; local file remains OS-mutable |
| **C. Data Management & Auditability** | Exception & approval history | **Implemented** | `managed-exceptions.json` (historical superseding) & `approval-decisions.json` |
| **C. Data Management & Auditability** | Data retention & disaster recovery | **Not implemented** | No automated archival, purge jobs, or tested RTO/RPO recovery |
| **D. Operational Readiness** | Application monitoring & logging | **Partially implemented** | Structured `console` logger (`src/utils/logger.ts`), `/api/health`, `/api/ai-performance`; no centralized sink/alerting |
| **D. Operational Readiness** | Error handling & failure recovery | **Partially implemented** | Transient Gemini retry (2 attempts), sanitized error messages; no DLQ/circuit breaker |
| **D. Operational Readiness** | Performance & scalability | **Not implemented** | Single-process Node + synchronous `fs` I/O; no load testing or benchmarks |
| **D. Operational Readiness** | Deployment & environment config | **Partially implemented** | `vite build` + `esbuild server.ts`, `.env.example`; no CI/CD, IaC, or multi-env promotion |
| **D. Operational Readiness** | Testing & quality assurance | **Partially implemented** | `tsc --noEmit`, build checks, ad-hoc API/unit checks; no automated test suite |
| **D. Operational Readiness** | Dependency & vulnerability management | **Not implemented** | No lockfile scanning, Dependabot, SAST/DAST, or SBOM workflow in repo |
| **E. Enterprise Integration** | ERP & procurement platforms | **Not implemented** | No SAP, NetSuite, Dynamics 365, or outbound webhook/API connector |
| **E. Enterprise Integration** | Supplier & product catalogues | **Not implemented** | Static fictional array in `src/data/productCatalogue.ts` (10 SKUs) |
| **E. Enterprise Integration** | Inventory management systems | **Not implemented** | Read-only check against synthetic stock counts; no reservation/allocation |
| **E. Enterprise Integration** | Identity providers (IdP / SSO) | **Not implemented** | No OIDC/SAML/OAuth login or directory sync |
| **E. Enterprise Integration** | Enterprise databases & DMS | **Not implemented** | No SQL/NoSQL DB; uploads stay ephemeral in browser memory (`ObjectURL`) |

---

## 4. Security and Privacy Assessment

### Gemini API key management and server-side integration — **Implemented**
- **Current capability:** All Gemini calls execute exclusively in `server.ts` using `process.env.GEMINI_API_KEY`. Client bundles never import `@google/genai` or read secret keys.
- **Evidence:** `server.ts` (`getGeminiClient`, returning `503 MISSING_API_KEY` if unset), `.env.example`, and secret scan across client code.
- **Gap / risk:** Relies on environment variable injection without automated secret rotation, key-usage alerting, or per-tenant quotas.
- **Recommended improvement:** Manage keys via a cloud secret manager (e.g., Secret Manager / Key Vault) with rotation policies and budget/quota alerts.

### Document upload validation and file handling — **Partially implemented**
- **Current capability:** Enforces PDF/PNG/JPEG allowlist, 10 MB binary limit, filename length cap (260 chars), and binary magic-byte header checks (`%PDF-`, PNG signature, JPEG SOI).
- **Evidence:** `DocumentProcessingView.tsx`, `server.ts` (`ALLOWED_MIME_TYPES`, `hasValidMagicBytes`, `MAX_UPLOAD_BYTES`, `express.json({ limit: '16mb' })`).
- **Gap / risk:** No malware/AV scanning, deep PDF sanitization (e.g., embedded scripts/zip bombs), page-count limits, or API rate limiting.
- **Recommended improvement:** Add streaming upload handling to object storage, asynchronous AV/CDR scanning, page limits, and per-client rate limiting.

### Data storage and access controls — **Not implemented**
- **Current capability:** No authentication middleware wraps `/api/*`; any caller reaching the server can read, edit, validate, or approve orders.
- **Evidence:** `server.ts` route handlers and `data/*.json` stored directly on container disk.
- **Gap / risk:** Unacceptable exposure for multi-user or sensitive procurement environments; OS filesystem access allows direct file tampering.
- **Recommended improvement:** Enforce authentication and fine-grained authorization on every endpoint and move data to a network-isolated managed database with least-privilege IAM roles.

### Encryption at rest and in transit — **Requires further assessment**
- **Current capability:** Hosting environment may terminate HTTPS in front of port `3000`, while the Express app itself listens on HTTP (`0.0.0.0:3000`). JSON files on disk are plaintext.
- **Evidence:** `server.ts` (`app.listen(PORT, '0.0.0.0')`) and local `fs.writeFileSync` in `src/server/*`.
- **Gap / risk:** TLS enforcement, HSTS headers, database/volume KMS encryption, and customer-managed key requirements are not implemented or verified in application code.
- **Recommended improvement:** Enforce end-to-end TLS with strict security headers (CSP, HSTS, CORS policy) and encrypt managed databases, object storage, and backups at rest.

### Authentication and role-based access control — **Not implemented**
- **Current capability:** Single hardcoded actor (`SIMULATED_ACTOR = 'Demo User'`).
- **Evidence:** `src/server/approvalAndAuditStore.ts`, `server.ts`.
- **Gap / risk:** Cannot prove who edited or approved a purchase order, and cannot enforce segregation of duties (SoD) between order intake and financial approval.
- **Recommended improvement:** Integrate enterprise SSO (OIDC/SAML) and define explicit roles (e.g., Intake Clerk, Exception Analyst, Approver, Auditor, Admin) with server-side SoD checks.

### Sensitive information and document retention — **Partially implemented**
- **Current capability:** Gemini calls set `store: false`. Server logs and `data/ai-extraction-events.json` record metadata only (no base64 bytes, extracted text, or API keys). Uploaded binaries stay only in browser memory (`ObjectURL`).
- **Evidence:** `server.ts` (`runGeminiExtractionWithRetry`), `src/server/aiPerformanceMetrics.ts`, `DocumentProcessingView.tsx`.
- **Gap / risk:** No formal data-processing agreement review for external AI processing, no regional data residency guarantee, no configurable retention/purge workflow for saved PO JSON snapshots, and client CSV export is unrestricted.
- **Recommended improvement:** Conduct a Privacy Impact Assessment (PIA), verify vendor AI terms/residency, implement archival/erasure workflows, and gate bulk exports by role.

---

## 5. AI Governance and Human Oversight Assessment

### Gemini extraction and structured output — **Implemented**
- **Current capability:** Uses strict JSON schema enforcement (`PURCHASE_ORDER_EXTRACTION_JSON_SCHEMA`), anti-fabrication instructions returning `null` for absent values, and deterministic post-response normalization.
- **Evidence:** `server.ts`, `src/services/extractionContract.ts`, `src/utils/extractionValidator.ts`.
- **Gap / risk:** Model version changes (`gemini-helium` alias) could shift extraction behavior without pinned snapshots or regression tests.
- **Recommended improvement:** Pin tested model versions where available and run automated golden-dataset regression tests before upgrades.

### Qualitative confidence indicators — **Partially implemented**
- **Current capability:** Displays `High`, `Medium`, `Low`, and `Missing` indicators per field and explains that scores reflect qualitative visual clarity rather than guaranteed accuracy.
- **Evidence:** `src/utils/extractionAssessment.ts`, `src/components/documentProcessing/ExtractionReviewPanel.tsx`.
- **Gap / risk:** Confidence labels are LLM self-assessments — not empirically calibrated against measured field-level error rates.
- **Recommended improvement:** Track field-level correction rates by confidence bucket over labeled real-world samples to calibrate review thresholds statistically.

### Extraction validation and error detection — **Implemented**
- **Current capability:** Pure deterministic client-side checks detect missing mandatory fields, incomplete line items, invalid/impossible dates, invalid currency codes, negative/zero values, arithmetic mismatches (`±0.01`), suspicious header values, and duplicate SKUs.
- **Evidence:** `src/utils/extractionAssessment.ts` (including verified fix for V8 `Date.parse` rollover on dates like `2026-02-30`).
- **Gap / risk:** Currency format check allows `USD` while downstream catalogue validation evaluates `AUD`; no multi-currency FX rules exist.
- **Recommended improvement:** Unify currency enforcement across extraction and business rules, and share validation logic between client and server save endpoints.

### Human review and manual correction — **Implemented**
- **Current capability:** Reviewers can inspect flagged fields via jump-to-field guidance, edit header/line-item values and currency, and add/remove rows while preserving `originalExtraction` alongside `savedExtraction`.
- **Evidence:** `ExtractionReviewPanel.tsx`, `src/server/purchaseOrderStore.ts`.
- **Gap / risk:** No side-by-side bounding-box highlighting linking extracted fields back to exact coordinates inside the PDF/image.
- **Recommended improvement:** Add visual source-region citations (if required for high-volume review speed) and track field-level edit diffs automatically.

### Deterministic business validation — **Implemented**
- **Current capability:** Rules 1–6 evaluate SKU validity, stock availability, MOQ/max limits, `±1%` unit price tolerance, financial reconciliation (`±AUD 0.01`), and mandatory fields with zero LLM calls and SHA-256 exception deduplication.
- **Evidence:** `src/server/businessValidationEngine.ts`, `src/server/validationStore.ts`.
- **Gap / risk:** Rules run against hardcoded fictional data (`productCatalogue.ts`) and do not cover tax code logic, freight, discounts, contract effective dates, or credit holds.
- **Recommended improvement:** Externalize rule configuration/thresholds and integrate real master data, tax engines, and customer contract terms.

### Approval controls and audit events — **Partially implemented**
- **Current capability:** Server authoritatively blocks approving unsaved, unvalidated, edited-pending-revalidation, or Critical/High-exception orders. Rejections and exception overrides require explanations. Material edits reset approvals.
- **Evidence:** `src/server/approvalAndAuditStore.ts`, `server.ts`.
- **Gap / risk:** Single simulated actor prevents independent approval verification, multi-tier value thresholds (e.g., dual sign-off above `$X`), or separation of duties.
- **Recommended improvement:** Add configurable approval matrices, verified identities, and cryptographic audit chaining or immutable WORM storage.

### AI limitations and hallucination risks — **Partially implemented**
- **Current capability:** Strict prompt constraints (`null` on missing values), deterministic validation, manual review banners, and explicit non-guarantee disclaimers mitigate silent fabrication.
- **Evidence:** `server.ts` (`SYSTEM_INSTRUCTION`), `ExtractionReviewPanel.tsx`, `docs/solution-architecture.md`.
- **Gap / risk:** LLMs can still misread visually similar digits (`8` vs `3`, swapped columns) with high self-reported confidence. No golden evaluation dataset measures actual precision/recall/CER.
- **Recommended improvement:** Establish an annotated evaluation corpus of representative PO layouts (clean PDFs, scans, multi-page tables, handwritten annotations) and measure field-level F1 accuracy continuously.

---

## 6. Data Management and Operational Assessment

### Current JSON-based persistence — **Partially implemented**
- **Current capability:** Six versioned JSON files (`data/*.json`) use temp-file + `fs.renameSync` atomic writes.
- **Evidence:** `src/server/purchaseOrderStore.ts`, `validationStore.ts`, `approvalAndAuditStore.ts`, `aiPerformanceMetrics.ts`.
- **Gap / risk:** Synchronous read/modify/write of whole files risks lost updates under concurrent writes, degrades as record counts grow, and prevents horizontal scaling across multiple containers.
- **Recommended improvement:** Migrate to a managed relational database (e.g., PostgreSQL) with parameterized queries, transactions, indexes, and optimistic locking.

### Data integrity and backup considerations — **Not implemented**
- **Current capability:** Atomic rename prevents torn writes on a single process only; `orderDataHash` tracks changes to PO content.
- **Evidence:** `src/server/businessValidationEngine.ts`, `data/*.json`.
- **Gap / risk:** No foreign-key constraints across JSON files, no scheduled automated backups, no off-site replication, and no tested restore drill.
- **Recommended improvement:** Use managed database point-in-time recovery (PITR), referential integrity constraints, automated backup verification, and documented RPO/RTO targets.

### Audit event recording — **Partially implemented**
- **Current capability:** Append-only API surface (no update/delete routes) for `data/audit-events.json`; client route allowlists only `PO_UPLOADED` and `EXTRACTION_EDITED`.
- **Evidence:** `server.ts`, `src/server/approvalAndAuditStore.ts`.
- **Gap / risk:** Local disk JSON is mutable by anyone with host/container access; audit entries are not cryptographically signed or shipped to an immutable SIEM/WORM store.
- **Recommended improvement:** Forward structured audit events to tamper-evident cloud logging (WORM retention) and include verified user identity, correlation IDs, and IP/session context.

### Exception and approval history — **Implemented**
- **Current capability:** Superseded exceptions are preserved with `isHistorical: true`, and prior approval decisions remain in `data/approval-decisions.json` when edits reset current order approval.
- **Evidence:** `src/server/validationStore.ts`, `src/server/approvalAndAuditStore.ts`.
- **Gap / risk:** Bound to local JSON lifecycle; no enterprise legal-hold or archival tiering.
- **Recommended improvement:** Retain full history in relational tables with archival policies aligned to financial record-keeping requirements.

### Operational monitoring, logging & alerting — **Partially implemented**
- **Current capability:** Structured client logger (`src/utils/logger.ts`), server `console` logs, `GET /api/health`, and live metadata-only telemetry powering **Dashboard → AI Performance**.
- **Evidence:** `src/utils/logger.ts`, `server.ts`, `src/server/aiPerformanceMetrics.ts`, `AiPerformanceSection.tsx`.
- **Gap / risk:** No centralized log aggregator, OpenTelemetry tracing, Prometheus/Cloud Monitoring metrics, SLO dashboards, or automated on-call alerting (e.g., spike in Gemini 429/5xx errors).
- **Recommended improvement:** Export structured JSON logs, latency histograms, extraction failure rates, and queue/exception metrics to a centralized observability platform with alert rules.

### Error handling and failure recovery — **Partially implemented**
- **Current capability:** `runGeminiExtractionWithRetry` retries transient HTTP `500/502/503/504` responses up to 2 attempts; `extractSafeErrorMessage` sanitizes upstream failures.
- **Evidence:** `server.ts`.
- **Gap / risk:** Synchronous HTTP extraction blocks during retries; no request timeout/abort signal, circuit breaker, background job queue, or dead-letter queue for large multi-page POs.
- **Recommended improvement:** Introduce bounded timeouts, circuit breakers, and asynchronous job processing with retry/dead-letter queues for resilient high-volume intake.

### Performance and scalability — **Not implemented**
- **Current capability:** Handles single-user PoC traffic synchronously in one Node.js process.
- **Evidence:** `server.ts`, `data/*.json`.
- **Gap / risk:** No load tests, concurrency benchmarks, pagination on list endpoints (`GET /api/purchase-orders`, `GET /api/audit-events`), or horizontal scaling architecture.
- **Recommended improvement:** Add server-side pagination/filtering, move to stateless app instances backed by a database and object store, and run load/soak tests prior to launch.

### Deployment, QA & vulnerability management — **Partially implemented / Not implemented**
- **Current capability:** Clean `npm run build` (`vite build` + `esbuild server.ts`), `npm run lint` (`tsc --noEmit`), and `.env.example` template.
- **Evidence:** `package.json`, `.env.example`.
- **Gap / risk:** No automated unit/integration/E2E test suite (e.g., Vitest/Playwright) committed in `src/`, no CI/CD pipeline, no IaC, and no automated dependency vulnerability scanning (SBOM/SCA/SAST/DAST) or security headers (`helmet`).
- **Recommended improvement:** Add automated Vitest + Playwright test suites, CI/CD gates, pinned container builds, security headers, and automated SCA/SAST scanning.

---

## 7. Enterprise Integration Gaps

None of the integrations below currently exist. Each entry outlines what would be required to connect SmartOps AI into an enterprise manufacturing landscape:

| Integration Target | Current State | Required Enterprise Capability |
| --- | --- | --- |
| **ERP & procurement platforms** (e.g., SAP, NetSuite, Dynamics 365) | **Not implemented** — approved POs stay in `data/saved-purchase-orders.json` | Authenticated API/middleware adapters, schema mapping, idempotent sales-order creation, retry/reconciliation handling, and error-queue monitoring. |
| **Supplier & product catalogues** | **Not implemented** — 10 hardcoded fictional SKUs in `src/data/productCatalogue.ts` | Scheduled sync or live API lookup against master data management (MDM) for active SKUs, customer-specific contract pricing, effective dates, currencies, and UOM conversions. |
| **Inventory management systems** | **Not implemented** — read-only synthetic stock check | Real-time stock API/event feeds distinguishing on-hand, allocated, reserved, and in-transit quantities, plus ATP (Available-to-Promise) and allocation write-backs upon approval. |
| **Identity providers & enterprise access controls** | **Not implemented** — simulated actor `Demo User` | OIDC/SAML SSO, MFA, SCIM group-to-role provisioning, short-lived tokens, API service accounts, and segregation-of-duties policy enforcement. |
| **Enterprise databases & document management (DMS)** | **Not implemented** — local JSON files + ephemeral browser `ObjectURL` | Managed relational DB (PostgreSQL/Cloud SQL) for structured records, encrypted object storage/DMS (e.g., GCS/S3/SharePoint) for archived original PDFs linked by immutable hash and retention tags. |
| **Notifications & workflow automation** | **Not implemented** — manual dashboard checking | Event-driven alerts (email/Teams/Slack/Power Automate) for new Critical/High exceptions, aging approvals, SLA breaches, and extraction failures. |

---

## 8. Prioritised Improvement Roadmap

Priorities are ordered by **business/security risk** and **implementation dependencies**.

### Stage 1 — Security and Foundational Controls *(Prerequisite for any real data)*
1. **Authentication & RBAC (Highest Risk):** Integrate OIDC/SAML SSO, replace `SIMULATED_ACTOR = 'Demo User'` with verified user identity, enforce role permissions on every `/api/*` endpoint, and implement segregation of duties (preparer ≠ approver).
2. **Secure Persistent Storage & Document Archiving:** Migrate `data/*.json` to a managed relational database (PostgreSQL) with ACID transactions and optimistic concurrency; store original PO binaries securely in encrypted object storage/DMS with hash verification.
3. **Encryption, API Hardening & Secrets Management:** Enforce TLS/HSTS, strict CORS/CSRF, security headers, API rate limiting, AV/PDF sanitization on uploads, and managed secret rotation for `GEMINI_API_KEY`.
4. **Backup, Recovery & Audit Protection:** Enable automated database PITR backups with tested restore drills, plus immutable/WORM external audit log shipping with correlation IDs.
5. **Currency & Master-Data Hygiene:** Resolve the `USD`/`AUD` currency mismatch before enabling live commercial validation.

### Stage 2 — Enterprise Integration and Operations *(Prerequisite for production rollout)*
1. **Production Database & Query Scaling:** Add schema migrations, indexes, server-side pagination on POs/exceptions/audit endpoints, and retention/archival jobs.
2. **ERP, Catalogue & Inventory Integrations:** Connect real MDM/catalogue pricing, live ATP inventory checks, and idempotent outbound ERP sales-order creation (plus notification hooks for exceptions/approvals).
3. **Monitoring, Logging & Alerting:** Ship structured logs, traces, latency/error metrics, and Gemini quota/failure telemetry to centralized observability with on-call alerts.
4. **CI/CD Pipeline & Automated Testing:** Build automated unit, integration, contract, and Playwright E2E suites plus SCA/SAST/container scanning and multi-environment promotion (dev → staging → prod).
5. **Operational Resilience & Performance Testing:** Introduce asynchronous extraction job queues, request timeouts/circuit breakers, dead-letter handling, and load/soak testing against agreed SLAs.

### Stage 3 — Advanced AI Governance and Optimisation *(Continuous maturity)*
1. **AI Evaluation Datasets & Accuracy Measurement:** Assemble an annotated, de-identified golden dataset covering diverse supplier layouts, scans, and edge cases; measure field-level precision, recall, and exact-match accuracy across model versions.
2. **Confidence Calibration Using Real Outcomes:** Correlate Gemini `high`/`medium`/`low` labels against actual human corrections recorded in `originalExtraction` vs `savedExtraction` to calibrate risk-based review thresholds statistically.
3. **Ongoing Model Performance Monitoring:** Expand the **AI Performance Dashboard** with drift detection, per-supplier error trends, straight-through processing rates, and cycle-time tracking.
4. **Formal Governance & Compliance Review:** Complete vendor AI terms/data-residency review, Privacy Impact Assessment (PIA), external penetration testing, and regulatory controls relevant to the operating industry.
5. **Continuous Improvement & Human Feedback Loop:** Feed categorized extraction errors into prompt/schema refinements, supplier-specific hints, and automated regression checks.

---

## 9. Current Proof-of-Concept Limitations

- Single-node local JSON storage (`data/*.json`) — not concurrent, horizontally scalable, or backed up.
- Unauthenticated APIs and hardcoded `Demo User` actor — no real identity or segregation of duties.
- Fictional catalogue (`src/data/productCatalogue.ts`, 10 SKUs), synthetic stock, and static dashboard volume charts (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`).
- Unresolved `USD` vs `AUD` currency inconsistency between default saved POs and catalogue validation rules.
- Ephemeral browser-only uploaded document previews (`ObjectURL`) — original files are not archived for post-reload review.
- Qualitative, uncalibrated Gemini confidence labels (`high`/`medium`/`low`) and no automated golden evaluation suite.
- Legacy saved POs created before Enhancement 1 lack request-level latency/outcome rows in `data/ai-extraction-events.json`.
- Existing `reviewStatus` field remains `Awaiting human review` on some saved POs even after `approvalStatus` becomes `Approved` or `Rejected`.
- No automated CI/CD, committed test suite, rate limiting, AV scanning, centralized logging, or live ERP/DMS/notification integrations.

---

## 10. Final Readiness Conclusion

SmartOps AI successfully validates the **functional feasibility and core architecture** of AI-assisted manufacturing purchase order processing: Gemini handles unstructured extraction with privacy-aware configuration (`store: false`), deterministic code owns every validation rule and approval gate, human reviewers retain control over corrections and exceptions, and live metrics reflect actual persisted records transparently.

However, because authentication, RBAC, managed database storage, encryption/backup controls, security hardening, observability, automated testing, and enterprise integrations are not yet implemented, **SmartOps AI must remain classified as a Proof of Concept and must not process production commercial purchase orders or sensitive personal data.** Completing **Stage 1** and **Stage 2** of the roadmap is required before moving to a production pilot; **Stage 3** then matures AI reliability and governance for sustained enterprise operations.
