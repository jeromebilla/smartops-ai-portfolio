# SmartOps AI — Technical Architecture

> **Document scope:** Describes the implemented **SmartOps AI – Manufacturing Document Intelligence Proof of Concept** (Phases 1–4) as verified directly from the repository source code. It does not describe a production ERP deployment or unbuilt roadmap capabilities.

## 1. Executive Summary (For Business Stakeholders)

SmartOps AI demonstrates how generative AI can reduce manual data entry for incoming customer purchase orders (POs) in a manufacturing environment **without removing human control or deterministic business governance**.

The proof of concept separates three distinct responsibilities:

1. **AI-assisted extraction (Gemini API)** — reads uploaded PDF/PNG/JPEG purchase order documents and proposes structured fields, explicitly flagging missing or uncertain values. Gemini **never** validates stock, overrides pricing, or approves an order.
2. **Deterministic business validation (Rule Engine)** — compares saved order data against a simulated 10-SKU manufacturing product catalogue using repeatable, auditable rules (SKU status, stock availability, MOQ/max limits, unit price tolerance, financial reconciliation, mandatory fields).
3. **Human review, approval, and audit trail** — requires a human reviewer (simulated actor `Demo User`) to investigate exceptions, justify any approved Medium/Low exceptions, record a reason for rejections, and leave an append-only history of events.

---

## 2. High-Level System Overview

SmartOps AI runs as a single full-stack Node.js process serving both a React single-page application (SPA) and an Express JSON REST API.

| Layer | Technology (from `package.json`) | Primary Entry Points |
|---|---|---|
| Frontend UI | React `^19.0.1`, Vite `^8.3.0`, TypeScript `^7.0.2`, Tailwind CSS `^4.3.3`, `lucide-react` | `index.html`, `src/main.tsx`, `src/App.tsx` |
| Backend API | Express `^4.21.2` on Node.js (`tsx server.ts` in dev; bundled `server.js` via `esbuild` in start) | `server.ts` |
| AI Extraction | `@google/genai` `^2.4.0` (server-side only, `ai.interactions.create`) | `server.ts`, `src/services/extractionContract.ts` |
| Business Rules | Pure TypeScript deterministic functions (zero AI calls) | `src/server/businessValidationEngine.ts`, `src/data/productCatalogue.ts` |
| Persistence | Local atomic JSON files in `data/` | `src/server/purchaseOrderStore.ts`, `src/server/validationStore.ts`, `src/server/approvalAndAuditStore.ts` |

In development (`NODE_ENV !== 'production'`), `server.ts` mounts Vite in middleware mode on port `3000`. In production mode, `server.ts` serves static assets compiled into `dist/` and falls back to `dist/index.html` for SPA routing.

---

## 3. Frontend Architecture

### Application Shell and Navigation
- **`src/App.tsx`** is the root state container. On mount it loads persisted records in parallel via `fetchSavedPurchaseOrders()`, `fetchValidationRuns()`, `fetchExceptions()`, `fetchApprovals()`, `fetchAuditEvents()`, and `fetchSimulatedCatalogue()`.
- Navigation is controlled in client state (`activeSection: NavigationSectionId`) via **`src/components/layout/TopNav.tsx`**. All six primary modules are active in the navigation rail:
  1. `dashboard` — Dashboard
  2. `purchase-orders` — Purchase Orders
  3. `document-processing` — Document Processing
  4. `exceptions` — Exceptions
  5. `approvals` — Approvals
  6. `audit-trail` — Audit Trail
- Note: `src/components/placeholders/FutureModuleView.tsx` remains in the repository from earlier phases but is no longer imported or rendered by `src/App.tsx`.
- Uploaded local documents retain their live `File` object and managed blob preview URL inside `App.tsx`, revoking prior object URLs on replacement or unmount to prevent memory leaks.

### Implemented Screens & Key Components

| View / Component | Source File | Responsibility |
|---|---|---|
| **Dashboard** | `src/components/dashboard/DashboardView.tsx` | Combines **live persisted** approval metrics (`Pending Approval`, `Approved Orders`, `Rejected Orders`, `Awaiting Attention`), exception metrics, and recent PO rows with **static simulated** chart arrays (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`) and CSV export. |
| **Purchase Orders** | `src/components/purchaseOrders/PurchaseOrdersView.tsx` | Unified directory merging saved POs (`data/saved-purchase-orders.json`) and fictional demo POs (`SIMULATED_PURCHASE_ORDERS`). Supports search, review-status filter, sorting, inline editing of saved orders, audit diff snapshot comparison, and a slide-over detail drawer. |
| **Business Validation panel** | `src/components/purchaseOrders/BusinessValidationSection.tsx` | Embedded inside the PO detail drawer. Triggers `POST /api/purchase-orders/:id/validate`, renders rule-by-rule results, links to active exceptions, and displays historical validation runs. |
| **Approval Workflow panel** | `src/components/purchaseOrders/ApprovalWorkflowSection.tsx` | Embedded below Business Validation inside the PO detail drawer. Shows eligibility/blocking reasons, justification/explanation input, inline Approve confirmation step, Reject button, latest decision card, and collapsible decision history. |
| **Document Processing** | `src/components/documentProcessing/DocumentProcessingView.tsx` | Handles PDF/PNG/JPG drag-and-drop and file selection, verifies readable binary content via `File.arrayBuffer()`, previews images/PDFs, loads fictional sample scans, submits extraction to `/api/documents/extract`, and emits `PO_UPLOADED` and `EXTRACTION_EDITED` client audit events. |
| **Extraction Review panel** | `src/components/documentProcessing/ExtractionReviewPanel.tsx` | Editable form for every extracted header and line-item field. Highlights `missing`, `uncertain`/`low`, and `edited` states, lets users add/remove line items, validates required fields, and triggers `Save Purchase Order`. |
| **Exceptions** | `src/components/exceptions/ExceptionsView.tsx` | Lists active and historical (superseded) exceptions with severity and status filters, investigation notes, mandatory resolution explanations, status history timeline, and read-only view of the simulated product catalogue. |
| **Approvals** | `src/components/approvals/ApprovalsView.tsx` | Dedicated approval queue showing live metrics across saved POs, search, status filter tabs (`ALL`, `Pending Approval`, `Approved`, `Rejected`), and recorded human decision history. |
| **Audit Trail** | `src/components/auditTrail/AuditTrailView.tsx` | Chronological (newest-first) viewer of append-only events from `data/audit-events.json` with search, Event Type filter (16 event types), Actor filter, detail slide-over drawer, and `Open Purchase Order` shortcut. |
| **Status indicators** | `src/components/common/StatusIndicator.tsx` | Reusable visual labels for `ProcessingStatus`, `ReviewStatus`, `ValidationStatus`, `ExceptionSeverity`, `ExceptionStatus`, and `ApprovalStatus`. |

### Frontend Service Layer
All backend communication goes through typed modules in `src/services/` using relative `/api/*` requests:
- `documentExtractionService.ts` — reads retained `File` bytes (or fetches built-in sample asset bytes), encodes to base64, calls `POST /api/documents/extract`, and validates the returned shape client-side.
- `purchaseOrderService.ts` — `fetchSavedPurchaseOrders()`, `savePurchaseOrder()`.
- `validationService.ts` — `fetchSimulatedCatalogue()`, `fetchValidationRuns()`, `runOrderBusinessValidation()`, `fetchExceptions()`, `updateException()`, `updateSavedOrder()`.
- `approvalAuditService.ts` — `fetchApprovals()`, `submitApprovalDecision()`, `fetchAuditEvents()`, `logClientAuditEvent()`.
- `extractionContract.ts` — shared TypeScript contract and JSON schema for Gemini structured output (contains no SDK imports or API keys).

### State Management & Refresh Behaviour
- React hooks (`useState`, `useMemo`, `useCallback`, `useEffect`) in `src/App.tsx` hold all fetched datasets. No external state library (e.g., Redux, Zustand) is used.
- After mutations (save order, edit order, validate order, update exception, record approval decision), `App.tsx` merges the server-returned record immediately and refreshes `/api/approvals`, `/api/audit-events`, and (for validation/exception changes) `/api/exceptions` or `/api/purchase-orders` so server-derived eligibility and metrics remain authoritative.

---

## 4. Backend Architecture

`server.ts` configures an Express server with:
- `app.disable('x-powered-by')`
- `express.json({ limit: '16mb' })` (headroom for base64-encoded 10 MB uploads)
- Listening on `0.0.0.0:${PORT}` (default `3000`)

### Endpoint Groups
| Group | Routes | Purpose |
|---|---|---|
| Operational / Reference | `GET /api/health`, `GET /api/catalogue` | Health check (boolean `geminiConfigured`, no key exposed) and simulated product catalogue + tolerance config |
| Document Extraction | `POST /api/documents/extract` | File/MIME/signature/size checks, server-side Gemini extraction, schema validation, audit logging |
| Purchase Orders | `GET /api/purchase-orders`, `POST /api/purchase-orders`, `PUT /api/purchase-orders/:id` | List enriched saved POs, create saved PO (duplicate-checked), edit saved PO (hash-checked for reset/re-validation) |
| Validation & Exceptions | `POST /api/purchase-orders/:id/validate`, `GET /api/validation/runs`, `GET /api/exceptions`, `PATCH /api/exceptions/:id` | Run deterministic rules, view run history, list/filter exceptions, update status/notes/resolution |
| Approvals | `GET /api/approvals`, `POST /api/purchase-orders/:id/approval` | Read decision history + live metrics; record human Approved/Rejected decision with server-side eligibility checks |
| Audit Trail | `GET /api/audit-events`, `POST /api/audit-events/client` | Query append-only events; record allowlisted client lifecycle events (`PO_UPLOADED`, `EXTRACTION_EDITED`) |

A helper function `buildEnrichedSavedOrders()` inside `server.ts` combines persisted orders (`saved-purchase-orders.json`), latest validation runs (`validation-runs.json`), exceptions (`managed-exceptions.json`), and decisions (`approval-decisions.json`) to attach live `validationStatus`, `approvalEligibility`, and `latestApprovalDecision` on API responses.

---

## 5. Gemini AI Integration

- **SDK & Model:** Uses `@google/genai` (`GoogleGenAI`) exclusively inside `server.ts` via `ai.interactions.create()` targeting model ID `gemini-helium`, with `generation_config: { thinking_level: 'low' }` and `store: false`.
- **Credential Handling:** Reads `process.env.GEMINI_API_KEY` server-side via `getGeminiClient()`. Missing or placeholder (`MY_GEMINI_API_KEY`) keys return HTTP `503 MISSING_API_KEY`. No API keys or `@google/genai` imports exist in frontend source code or `dist/`.
- **Input Restrictions:**
  - Allowed MIME types: `application/pdf`, `image/png`, `image/jpeg`.
  - Maximum binary size: **10 MB** (`MAX_UPLOAD_BYTES = 10 * 1024 * 1024`).
  - Filename length cap: 260 characters.
  - Magic-byte signature check (`hasValidMagicBytes`): verifies `%PDF-` (PDF), `89 50 4E 47 0D 0A 1A 0A` (PNG), and `FF D8 FF` (JPEG).
- **Document Payload Submission:** PDFs are passed as `{ type: 'document', mime_type: 'application/pdf', data: cleanBase64 }`; PNG/JPEG images are passed as `{ type: 'image', mime_type, data: cleanBase64 }`.
- **Retry Policy:** Retries once (after 650 ms backoff) only on transient HTTP `500`, `502`, `503`, or `504` errors.
- **Structured Output & Anti-Hallucination Controls:**
  - Enforces `PURCHASE_ORDER_EXTRACTION_JSON_SCHEMA` (`response_format: { type: 'text', mime_type: 'application/json', schema }`).
  - System instruction explicitly forbids inventing missing values and requires `value: null`, `status: 'missing'`, `confidence: null` for absent or illegible fields, and `status: 'uncertain'` for ambiguous values.
  - Server and client both pass returned JSON through `validateAndNormalizeExtraction()` (`src/utils/extractionValidator.ts`), which strips currency/comma formatting from numeric strings, ensures missing values always normalize to `status: 'missing'`, and rejects malformed objects.
- **Human Review Guarantee:** Extracted fields appear in `ExtractionReviewPanel.tsx` as editable inputs with visual highlighting for `Missing`, `Uncertain`, and `Edited` fields. Nothing is saved or approved until a user explicitly clicks **Save Purchase Order** and later completes validation and approval.

---

## 6. Deterministic Business Validation Engine

Implemented in `src/server/businessValidationEngine.ts` with zero AI involvement. Reference data lives in `src/data/productCatalogue.ts` (**10 fictional SKUs**, including 1 out-of-stock active item `OR-SET-B100` and 1 inactive/discontinued item `OBS-BRK-09`). Default tolerances (`DEFAULT_VALIDATION_CONFIG`):
- Unit price tolerance: **±1%**
- Financial rounding tolerance: **±AUD 0.01**

| Rule Code | Rule Name | Checks Performed | Typical Severity |
|---|---|---|---|
| `RULE_SKU` | Rule 1 – Product SKU Validation | Missing SKU, unknown SKU (not in catalogue), inactive/discontinued SKU | High (missing/inactive), Critical (unknown) |
| `RULE_INVENTORY` | Rule 2 – Inventory Availability Validation | Compares requested quantity against static simulated `availableInventory` (read-only — never reserves or deducts stock) | Critical (zero stock), High (shortage) |
| `RULE_QUANTITY` | Rule 3 – Quantity Validation | Quantity ≤ 0 / invalid, below `minimumOrderQuantity` (MOQ), above `maximumOrderQuantity` | Critical (≤ 0), Medium (MOQ/max) |
| `RULE_UNIT_PRICE` | Rule 4 – Unit Price Validation | Missing/invalid price; variance outside ±1% of catalogue `agreedUnitPrice` | High (missing or ≥ 5% variance), Medium (1%–<5% variance) |
| `RULE_FINANCIAL` | Rule 5 – Financial Reconciliation | `quantity × unitPrice` vs `lineTotal`, sum of lines vs `subtotal`, negative `taxAmount`, calculated `subtotal + tax` vs `totalValue` (tolerance ±AUD 0.01) | High (line/subtotal/negative tax/minor grand total), Critical (grand total variance ≥ 5%) |
| `RULE_MANDATORY` | Rule 6 – Mandatory Information | Header: PO number, customer name, PO date, requested delivery date, delivery address; Line items: SKU, quantity, unit price | Critical (PO #, customer), High (PO date, line fields), Medium (delivery date/address) |

**Currency Note (Verified Code Discrepancy):** `src/server/purchaseOrderStore.ts` stores `currency: 'USD'` on newly saved purchase orders, whereas `src/data/productCatalogue.ts` and `src/server/businessValidationEngine.ts` evaluate pricing and rounding tolerances in `AUD` without currency conversion.

**Deduplication & History:** Every exception receives a deterministic SHA-256 `fingerprint` built from order ID, rule code, category, line number, SKU, expected value, and actual value. Re-running validation preserves existing matching active exceptions (retaining ID, status, notes, and history) and marks exceptions no longer triggered after an order edit as `isHistorical: true` with `supersededByRunId`.

---

## 7. Human Approval Engine

Implemented in `src/server/approvalAndAuditStore.ts` and enforced authoritatively in `POST /api/purchase-orders/:id/approval`.

- **Simulated Actor:** `SIMULATED_ACTOR = 'Demo User'` (clearly labeled simulated reviewer; no real authentication exists).
- **Eligibility Rules (`evaluateApprovalEligibility`):**
  - Order must be a saved PO (`isSaved: true`).
  - Order must not have `requiresRevalidation: true` (set after editing business fields).
  - Latest validation run must exist and must not have status `Validation failed`.
  - **Zero** active unresolved (`Open` or `Under investigation`) `Critical` or `High` severity exceptions may remain.
  - Active unresolved `Medium` or `Low` exceptions **do not hard-block** approval, but set `requiresJustificationForApproval: true` — approval fails with `400 JUSTIFICATION_REQUIRED` unless a non-empty justification is submitted.
- **Rejection Rules:** Rejecting any saved PO always requires a non-empty explanation (`400 EXPLANATION_REQUIRED`).
- **Duplicate Prevention:** Repeating `Approved` on an already-`Approved` order (or `Rejected` on an already-`Rejected` order) without an intervening edit returns `409 DUPLICATE_DECISION`.
- **Edit Reset & Re-validation:** `updateSavedPurchaseOrder()` compares `computeOrderDataHash()` before and after edits. If business-relevant fields change:
  - `requiresRevalidation` is set to `true`.
  - If previous `approvalStatus` was `Approved` or `Rejected`, it resets to `Pending Approval` and logs an `APPROVAL_RESET` event by `'SmartOps System'`. Prior decisions remain preserved in `data/approval-decisions.json`.
  - Re-validating an unchanged approved PO clears `requiresRevalidation: false` and **does not** reset `approvalStatus` or `reviewStatus`.

---

## 8. Persistence Architecture

SmartOps AI persists runtime state in **five local JSON files** inside `data/`. All writes use an atomic temp-file + `fs.renameSync()` pattern (`atomicWriteJson` / `writeSavedPurchaseOrders`).

| File | Current Record Count* | Write Behaviour | Purpose |
|---|---:|---|---|
| `data/saved-purchase-orders.json` | 6 orders | Mutable per order | Saved PO records, line items, original vs. saved extraction snapshots, linked statuses |
| `data/validation-runs.json` | 10 runs | Prepended history | Every deterministic validation run with `orderDataHash`, rule outputs, and counts |
| `data/managed-exceptions.json` | 9 exceptions | Mutable status/notes; historical retained | Active and superseded exceptions with `statusHistory` timeline |
| `data/approval-decisions.json` | 3 decisions | **Append-only** (newest first) | Every human `Approved` / `Rejected` decision with actor, ISO 8601 `decidedAt`, and justification |
| `data/audit-events.json` | 20 events | **Append-only** (newest first) | Lifecycle audit trail across 16 event types with ISO 8601 `timestamp` |

*\*Counts verified at the time of documentation from `data/*.json` (schema `version: 1`).*

Data survives browser refreshes and server restarts because every API read/write accesses `data/*.json` on disk. However, **this is a single-instance proof-of-concept file store — not a production database.** It provides no ACID transactions, row-level locking, multi-instance replication, concurrent write serialization across multiple workers, or automated backups.
