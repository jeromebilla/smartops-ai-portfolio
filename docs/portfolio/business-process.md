# SmartOps AI — End-to-End Business Process

> **Audience:** Designed for business stakeholders, manufacturing operations leads, recruiters, and technical reviewers tracing how a customer purchase order moves from document upload to human decision and audit history.

## 1. Workflow Overview

```
Upload PO (PDF/PNG/JPG)
  → Binary Verification & Preview
  → Gemini Structured Extraction (AI)
  → Human Review & Editing
  → Save Purchase Order (Pending Approval / Awaiting human review)
  → Deterministic Business Validation (Rules 1–6)
  → Exception Generation & Investigation (if triggered)
  → Server-Side Approval Eligibility Check
  → Human Approve (with confirmation) or Reject (with explanation)
  → Append-Only Audit Trail
```

No step automatically approves an order, reserves live stock, or transmits data to an ERP.

---

## 2. Stage-by-Stage Breakdown

### Stage 1: Purchase Order Document Upload
- **What happens:** A user selects or drops a PDF, PNG, or JPG purchase order document (or selects one of two built-in fictional sample images).
- **Components:** `DocumentProcessingView.tsx`, `App.tsx`.
- **Output:** Active `SelectedDocument` metadata plus the live retained `File` object and browser object URL preview.
- **Controls:** Rejects unsupported MIME types/extensions, zero-byte files, and files over **10 MB**. Emits a `PO_UPLOADED` client audit event (filename/MIME/size only).
- **On error:** Displays an inline alert and leaves the previous valid state untouched.

### Stage 2: Binary File Verification
- **What happens:** Immediately on local selection, the browser reads `await file.arrayBuffer()` to confirm actual binary bytes are readable (not just filename metadata). On extraction submission, the Express server decodes base64 and checks file magic bytes (`%PDF-`, PNG signature, JPEG SOI marker).
- **Components:** `DocumentProcessingView.tsx` (client readability check), `server.ts` `hasValidMagicBytes()` (server signature check).
- **Output:** `binaryVerified: true` and `verifiedByteLength` on `SelectedDocument`; server accepts or rejects buffer.
- **Controls:** Request-sequence ref (`uploadRequestIdRef`) prevents stale async reads from overwriting newer uploads. Server rejects mismatched extensions/content with `400 INVALID_FILE_SIGNATURE` and oversized payloads with `413 DOCUMENT_TOO_LARGE`.
- **On error:** Inline upload or extraction error alert; file is not forwarded to Gemini.

### Stage 3: Gemini Document Extraction
- **What happens:** The user clicks **Process with Gemini**. `documentExtractionService.ts` base64-encodes the retained `File` bytes and posts to `POST /api/documents/extract`. The server invokes Gemini (`gemini-helium`) via `ai.interactions.create()` with `store: false` and a strict JSON schema.
- **Components:** `documentExtractionService.ts`, `server.ts`, `src/services/extractionContract.ts`, `src/utils/extractionValidator.ts`.
- **Output:** Normalized `PurchaseOrderExtraction` containing header fields (`customerName`, `customerPoNumber`, `purchaseOrderDate`, `requestedDeliveryDate`, `deliveryAddress`, `currency`, `subtotal`, `taxAmount`, `grandTotal`) and multiple `lineItems` (`productSku`, `productDescription`, `quantity`, `unitPrice`, `lineItemTotal`). Each field carries `{ value, status, confidence }`.
- **Controls:** API key stays strictly server-side; system prompt forbids inventing missing values; both server and client validate schema; metadata-only `EXTRACTION_COMPLETED` or `EXTRACTION_FAILED` audit event is logged.
- **On error:** One automatic retry on transient `500/502/503/504` errors; otherwise returns user-safe error messages (`MISSING_API_KEY`, `EMPTY_MODEL_OUTPUT`, `INVALID_MODEL_JSON`, `SCHEMA_VALIDATION_FAILED`, `GEMINI_REQUEST_FAILED`) and displays **Retry extraction**.

### Stage 4: Human Review & Editing of Extracted Data
- **What happens:** Extracted fields populate an editable form beside the preview pane. Fields marked `missing` or `uncertain`/`low` confidence are highlighted in amber. Users can correct values, fill missing fields, or add/remove line items.
- **Components:** `ExtractionReviewPanel.tsx`, `DocumentProcessingView.tsx`.
- **Output:** Updated in-memory `PurchaseOrderExtraction` with edited fields tagged `status: 'edited'`, while preserving `originalExtraction` untouched for later comparison.
- **Controls:** On the first manual edit per extraction session, logs `EXTRACTION_EDITED` to `/api/audit-events/client`.
- **On error:** Validation warnings stay visible inline until corrected.

### Stage 5: Saving the Purchase Order
- **What happens:** The user clicks **Save Purchase Order**. The frontend validates required fields and submits both `originalExtraction` and `savedExtraction` to `POST /api/purchase-orders`.
- **Components:** `ExtractionReviewPanel.tsx`, `purchaseOrderService.ts`, `server.ts`, `src/server/purchaseOrderStore.ts`.
- **Output:** Persistent record in `data/saved-purchase-orders.json` with:
  - `processingStatus: 'Extraction completed'`
  - `reviewStatus: 'Awaiting human review'`
  - `approvalStatus: 'Pending Approval'`
  - `requiresRevalidation: false`
  - `originalExtraction` and `savedExtraction` snapshots preserved for audit diff comparison.
- **Controls:** Requires customer name, PO number, PO date, ≥1 line item, description, positive quantity, and non-negative unit price. Prevents duplicate saves (`409 DUPLICATE_ORDER`) by normalized PO#/customer or source doc/PO#. Blocks double-submission while `saveStatus === 'saving'`. Logs `PO_SAVED`.
- **On error:** Shows inline error or duplicate alert with link to existing order if applicable.

### Stage 6: Deterministic Business Validation
- **What happens:** From the Purchase Orders detail drawer, the user clicks **Run Business Validation** (`POST /api/purchase-orders/:id/validate`). The server evaluates Rules 1–6 deterministically against the simulated 10-SKU catalogue.
- **Components:** `BusinessValidationSection.tsx`, `validationService.ts`, `server.ts`, `src/server/businessValidationEngine.ts`, `src/server/validationStore.ts`.
- **Output:** Persistent `ValidationRunRecord` in `data/validation-runs.json` containing `orderDataHash`, per-rule results (`passed` / `exception` / `skipped`), tolerances (`±1%`, `±AUD 0.01`), and `validationStatus` (`Validation passed` or `Exceptions detected`). Clears `requiresRevalidation: false`.
- **Controls:** Never calls Gemini; never alters `reviewStatus` or `approvalStatus`; never modifies PO prices or stock counts. Logs `VALIDATION_EXECUTED` and `VALIDATION_RESULTS_GENERATED`.
- **On error:** Displays error state (`Validation failed`) and preserves prior records.

### Stage 7: Exception Generation
- **What happens:** Any rule violation creates a deterministic exception draft with a SHA-256 `fingerprint`, severity (`Critical`, `High`, `Medium`, `Low`), expected vs. actual values, and initial status `Open`.
- **Components:** `src/server/validationStore.ts`.
- **Output:** Records persisted in `data/managed-exceptions.json` with human-readable IDs (`EXC-YYYY-XXXXXX`).
- **Controls:** Repeat runs on unchanged failures **reuse** the existing exception (no duplicates created). If an edited order fixes a previous issue, the old exception is retained with `isHistorical: true` and `supersededByRunId`, and `EXCEPTION_SUPERSEDED` is logged.

### Stage 8: Exception Investigation & Resolution
- **What happens:** Reviewers open the **Exceptions** workspace to filter active/historical exceptions, inspect expected vs. actual values against the read-only product catalogue, add investigation notes, and transition statuses (`Open` → `Under investigation` → `Resolved` or `Accepted with justification`).
- **Components:** `ExceptionsView.tsx`, `validationService.ts`, `server.ts` (`PATCH /api/exceptions/:id`).
- **Output:** Updated exception record with appended `statusHistory` entry, refreshed exception and approval metrics, and audit event (`EXCEPTION_STATUS_CHANGED`, `EXCEPTION_NOTES_UPDATED`, `EXCEPTION_RESOLVED`, or `EXCEPTION_ACCEPTED`).
- **Controls:** Marking an exception `Resolved` or `Accepted with justification` **requires** a non-empty `resolutionExplanation` (`400 RESOLUTION_REQUIRED`). Notes and explanations are capped at 2,000 characters.

### Stage 9: Approval Eligibility Assessment
- **What happens:** Whenever orders are loaded or mutated, `evaluateApprovalEligibility()` on the server computes `canApprove`, `canReject`, `requiresJustificationForApproval`, `blockingReasons`, and active exception counts.
- **Components:** `src/server/approvalAndAuditStore.ts`, `server.ts`, `ApprovalWorkflowSection.tsx`.
- **Output:** Read-only eligibility object returned on `GET /api/purchase-orders`, `PUT /api/purchase-orders/:id`, `POST /api/purchase-orders/:id/validate`, and re-evaluated inside `POST /api/purchase-orders/:id/approval`.
- **Controls:**
  - Unsaved demo records cannot be approved or rejected.
  - Edited POs (`requiresRevalidation: true`) are blocked until re-validated.
  - Orders with unresolved `Critical` or `High` exceptions are blocked.
  - Orders with unresolved `Medium` or `Low` exceptions require mandatory approval justification.

### Stage 10: Human Approval or Rejection
- **What happens:** Reviewer (simulated actor `Demo User`) submits either:
  - **Approve Purchase Order** — opens an inline confirmation step before calling `POST /api/purchase-orders/:id/approval` with `decision: 'Approved'`.
  - **Reject Purchase Order** — requires non-empty explanation before submitting `decision: 'Rejected'`.
- **Components:** `ApprovalWorkflowSection.tsx`, `ApprovalsView.tsx`, `approvalAuditService.ts`, `server.ts`, `src/server/approvalAndAuditStore.ts`.
- **Output:** Append-only `ApprovalDecisionRecord` in `data/approval-decisions.json`, updated `approvalStatus` on the saved PO, updated dashboard metrics, and `PO_APPROVED` or `PO_REJECTED` audit event.
- **Controls:** Duplicate decisions return `409 DUPLICATE_DECISION`. Server re-runs eligibility checks regardless of client UI state. Editing business content after a decision resets `approvalStatus` to `Pending Approval`, flags `requiresRevalidation: true`, retains the previous decision in history, and logs `APPROVAL_RESET`.

### Stage 11: Persistent Audit Event Recording
- **What happens:** Key actions across document upload, extraction, saving, editing, validation, exceptions, and approvals append immutable records to `data/audit-events.json`.
- **Components:** `src/server/approvalAndAuditStore.ts`, `server.ts`, `AuditTrailView.tsx`.
- **Output:** Chronological newest-first history searchable by PO ID/number/description and filterable by Event Type (16 types) and Actor.
- **Controls:** No update or delete endpoints exist for audit events or approval decisions. Binary content, API keys, and internal server paths are excluded from events.

---

## 3. Independent Status Dimensions

A core design principle of SmartOps AI is keeping lifecycle statuses strictly independent so an automated step never silently implies human sign-off.

| Status Dimension | Type & Values | Owner / Source | What It Does **Not** Change |
|---|---|---|---|
| **Document Processing / Extraction Status** | `DocumentProcessingStatus`: `Uploaded`, `Processing`, `Extraction completed`, `Extraction failed`, `Awaiting human review`<br>`ProcessingStatus`: `Pending Upload`, `Awaiting Extraction`, `Queued for Validation`, `Extraction completed`, `Processed (Simulated)` | `DocumentProcessingView.tsx` / `purchaseOrderStore.ts` | Does not validate rules, resolve exceptions, or approve orders |
| **Purchase Order Review Status** | `ReviewStatus`: `Awaiting human review`, `Pending Review`, `Needs Attention`, `Approved (Simulated)`, `On Hold` | Set to `Awaiting human review` on save (`purchaseOrderStore.ts`); static values on fictional demo rows | Preserved unchanged by editing, validation runs, and Phase 4 approval decisions |
| **Business Validation Status** | `ValidationStatus`: `Not validated`, `Validation in progress`, `Validation passed`, `Exceptions detected`, `Validation failed` | Deterministic rule engine (`validationStore.ts`) | Never changes `reviewStatus` or `approvalStatus`; re-validating an unchanged approved PO keeps `Approved` |
| **Exception Status** | `ExceptionStatus`: `Open`, `Under investigation`, `Resolved`, `Accepted with justification` (plus `isHistorical` flag for superseded items) | Human investigation (`PATCH /api/exceptions/:id`) and engine superseding | Resolving exceptions enables eligibility but **never** auto-approves the PO |
| **Approval Status** | `ApprovalStatus`: `Pending Approval`, `Approved`, `Rejected` | Human decision via `POST /api/purchase-orders/:id/approval` (or reset to `Pending Approval` by system on material edit) | Strictly separate from `reviewStatus`, `validationStatus`, and `processingStatus` |

---

## 4. Note on Saved vs. Simulated Demo Records

`PurchaseOrdersView.tsx` displays two sets of records in one table:
- **Saved purchase orders** (`isSaved: true`, persisted in `data/saved-purchase-orders.json`) — support editing, business validation, exception tracking, human approval/rejection, and full audit trail history.
- **Simulated demo orders** (`SIMULATED_PURCHASE_ORDERS` in `src/data/mockData.ts`) — seeded fictional records included for visual demonstration. They can be inspected and validated against the rule engine, but are marked **`Demo only`** in the Approval Status column and cannot be approved or rejected on the server (`404 ORDER_NOT_FOUND`).
