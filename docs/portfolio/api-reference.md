# SmartOps AI — API Reference

All routes are served by the Express backend in `server.ts` on the same origin as the React frontend (default port `3000`). Responses are JSON. No authentication header is required in this proof of concept (actor attribution uses simulated `Demo User`).

> **Security note:** Endpoints never return `GEMINI_API_KEY`, raw base64 document payloads, or internal server filesystem paths.

---

## Endpoint Summary

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/api/health` | Check server status, Gemini key configuration flag, and persistence mode |
| `GET` | `/api/catalogue` | Fetch the simulated 10-SKU product catalogue and validation tolerances |
| `POST` | `/api/documents/extract` | Validate and extract structured PO fields via server-side Gemini API |
| `GET` | `/api/purchase-orders` | List saved POs enriched with validation status, approval eligibility, and latest decision |
| `POST` | `/api/purchase-orders` | Save a reviewed/edited PO (duplicate-checked) |
| `PUT` | `/api/purchase-orders/:id` | Update a saved PO; flags re-validation and resets approval if business content changes |
| `POST` | `/api/purchase-orders/:id/validate` | Execute deterministic Rules 1–6 and persist run + exceptions |
| `GET` | `/api/validation/runs` | List historical validation runs (optional `?orderId=` filter) |
| `GET` | `/api/exceptions` | List active and historical exceptions plus computed metrics (optional `?orderId=` filter) |
| `PATCH` | `/api/exceptions/:id` | Update exception status, investigation notes, or resolution explanation |
| `GET` | `/api/approvals` | List append-only approval decisions and live approval dashboard metrics |
| `POST` | `/api/purchase-orders/:id/approval` | Record human `Approved` or `Rejected` decision with authoritative server checks |
| `GET` | `/api/audit-events` | List newest-first append-only audit events (`?orderId=&eventType=&actor=`) |
| `POST` | `/api/audit-events/client` | Log allowlisted client lifecycle events (`PO_UPLOADED`, `EXTRACTION_EDITED`) |

---

## 1. Operational & Reference Endpoints

### `GET /api/health`
- **Purpose:** Basic liveness and configuration check.
- **Response (`200`):**
  ```json
  {
    "status": "ok",
    "geminiConfigured": true,
    "persistence": "server-json-file"
  }
  ```

### `GET /api/catalogue`
- **Purpose:** Returns the read-only simulated manufacturing product catalogue (`SIMULATED_PRODUCT_CATALOGUE`) and default tolerance configuration (`priceTolerancePercent: 1`, `financialRoundingTolerance: 0.01`, `currencyLabel: "AUD"`).
- **Response (`200`):** `{ status: "ok", isSimulated: true, config, products[] }`.

---

## 2. Document Extraction Endpoint

### `POST /api/documents/extract`
- **Purpose:** Validates an uploaded PDF, PNG, or JPEG document and submits it server-side to Gemini (`gemini-helium`, `store: false`) for structured JSON extraction.
- **Request Body:**
  - `fileName` (`string`, required, max 260 chars)
  - `mimeType` (`"application/pdf" | "image/png" | "image/jpeg"`, required)
  - `dataBase64` (`string`, required; raw base64 or data URL)
- **Success Response (`200`):**
  - `status`: `"completed"`
  - `model`: `"gemini-helium"`
  - `extractedAt`: ISO 8601 timestamp
  - `extraction`: normalized `PurchaseOrderExtraction` (`{ value, status, confidence }` per field, plus `lineItems[]`)
- **Validation & Error Responses:**
  - `400 INVALID_REQUEST` — malformed JSON body
  - `400 INVALID_FILENAME` — missing or > 260 chars
  - `400 UNSUPPORTED_MIME_TYPE` — MIME not in PDF/PNG/JPEG allowlist
  - `400 INVALID_BASE64` — empty or invalid base64 characters
  - `400 EMPTY_DOCUMENT` — decoded buffer is 0 bytes
  - `400 INVALID_FILE_SIGNATURE` — buffer magic bytes do not match declared MIME type
  - `413 DOCUMENT_TOO_LARGE` — decoded binary exceeds 10 MB
  - `503 MISSING_API_KEY` — server `GEMINI_API_KEY` missing or placeholder
  - `502 EMPTY_MODEL_OUTPUT` / `INVALID_MODEL_JSON` / `SCHEMA_VALIDATION_FAILED` — invalid model output
  - `4xx/502 GEMINI_REQUEST_FAILED` — sanitized upstream error message (safe for UI display)
- **Audit Side Effect:** Appends `EXTRACTION_COMPLETED` or `EXTRACTION_FAILED` (filename and safe message only; no binary bytes).

---

## 3. Purchase Order Management Endpoints

### `GET /api/purchase-orders`
- **Purpose:** Returns all saved POs enriched with latest `validationStatus`, `validationResult`, `approvalStatus`, `requiresRevalidation`, `approvalEligibility`, and `latestApprovalDecision`.
- **Response (`200`):** `{ status: "ok", orders: PurchaseOrder[] }`.
- **Note:** Does not include static frontend demo orders (`SIMULATED_PURCHASE_ORDERS`).

### `POST /api/purchase-orders`
- **Purpose:** Persists a reviewed/edited extraction as a new saved PO. Initializes `reviewStatus: "Awaiting human review"`, `approvalStatus: "Pending Approval"`, and `requiresRevalidation: false`.
- **Request Body:**
  - `sourceDocumentName` (`string`, required)
  - `extractionModel` (`string | null`)
  - `extractedAt` (`string | null`)
  - `originalExtraction` (`PurchaseOrderExtraction | null`)
  - `savedExtraction` (`PurchaseOrderExtraction`, required)
  - `hasManualEdits` (`boolean`)
- **Success Response (`201`):** `{ status: "saved", order: PurchaseOrder }`
- **Error Responses:**
  - `400 INVALID_REQUEST` / `INVALID_EXTRACTION_DATA` / `VALIDATION_FAILED` — missing customer name, PO number, PO date, line items, description, invalid quantity (≤ 0), or negative unit price
  - `409 DUPLICATE_ORDER` — matching normalized PO# + customer name or source document + PO# (returns `existingOrderId`)
- **Audit Side Effect:** Appends `PO_SAVED`.

### `PUT /api/purchase-orders/:id`
- **Purpose:** Edits a saved PO's header fields and/or line items. Compares SHA-256 `computeOrderDataHash()` before and after.
- **Request Body:** Partial update supporting `poNumber`, `customerName`, `orderDate`, `requestedDeliveryDate`, `deliveryAddress`, `subtotal`, `taxAmount`, `totalValue`, `lineItems[]`.
- **Success Response (`200`):** `{ status: "updated", order, approvalWasReset, approvalMetrics }`.
- **Error Responses:** `400 INVALID_ID` / `INVALID_REQUEST` / `VALIDATION_FAILED` (empty line items), `404 ORDER_NOT_FOUND`.
- **Audit Side Effect:** If business content changed, sets `requiresRevalidation: true` and appends `PO_EDITED`. If previous `approvalStatus` was `Approved` or `Rejected`, resets it to `Pending Approval` and appends `APPROVAL_RESET` (actor: `"SmartOps System"`).

---

## 4. Business Validation & Exception Endpoints

### `POST /api/purchase-orders/:id/validate`
- **Purpose:** Executes deterministic Rules 1–6 (`evaluatePurchaseOrderBusinessRules`) against either a saved PO or a simulated demo PO, persists the `ValidationRunRecord`, deduplicates/supersedes exceptions, and clears `requiresRevalidation` on saved POs **without** altering `reviewStatus` or `approvalStatus`.
- **Success Response (`200`):**
  - `status`: `"validated"`
  - `run`: `ValidationRunRecord`
  - `orderValidationStatus`: `"Validation passed" | "Exceptions detected"`
  - `validationResult`: summarized `ValidationResult`
  - `orderExceptions`: active + historical `ManagedException[]` for that order
  - `updatedOrder`: enriched saved PO (or `null` for simulated demo order)
  - `metrics`: `ExceptionDashboardMetrics`
  - `approvalMetrics`: `ApprovalDashboardMetrics`
- **Error Responses:** `400 INVALID_ID`, `404 ORDER_NOT_FOUND`, `500 VALIDATION_ENGINE_ERROR`.
- **Audit Side Effect:** Appends `VALIDATION_EXECUTED`, `VALIDATION_RESULTS_GENERATED`, and (if any) `EXCEPTION_SUPERSEDED`.

### `GET /api/validation/runs`
- **Query Params:** `orderId` (optional exact match).
- **Response (`200`):** `{ status: "ok", runs: ValidationRunRecord[] }`.

### `GET /api/exceptions`
- **Query Params:** `orderId` (optional exact match).
- **Response (`200`):** `{ status: "ok", exceptions: ManagedException[], metrics: ExceptionDashboardMetrics }`.

### `PATCH /api/exceptions/:id`
- **Purpose:** Updates exception workflow status and/or notes, appending to `statusHistory`.
- **Request Body:**
  - `status` (`"Open" | "Under investigation" | "Resolved" | "Accepted with justification"`, required)
  - `investigationNotes` (`string`, optional, max 2,000 chars)
  - `resolutionExplanation` (`string`, optional, max 2,000 chars; **required** when status is `Resolved` or `Accepted with justification`)
- **Success Response (`200`):** `{ status: "updated", exception, metrics, approvalMetrics }`.
- **Error Responses:** `400 INVALID_ID` / `INVALID_REQUEST` / `INVALID_STATUS` / `NOTES_TOO_LONG` / `EXPLANATION_TOO_LONG` / `RESOLUTION_REQUIRED`, `404 EXCEPTION_NOT_FOUND`.
- **Audit Side Effect:** Appends `EXCEPTION_RESOLVED`, `EXCEPTION_ACCEPTED`, `EXCEPTION_NOTES_UPDATED`, or `EXCEPTION_STATUS_CHANGED`.

---

## 5. Approval Endpoints

### `GET /api/approvals`
- **Purpose:** Returns append-only approval decision history (newest first) and live `ApprovalDashboardMetrics` computed across all saved POs and exceptions.
- **Response (`200`):** `{ status: "ok", decisions: ApprovalDecisionRecord[], metrics: ApprovalDashboardMetrics }`.

### `POST /api/purchase-orders/:id/approval`
- **Purpose:** Records a human `Approved` or `Rejected` decision for a saved PO using simulated actor `"Demo User"`. Re-evaluates all eligibility rules authoritatively on the server.
- **Request Body:**
  - `decision` (`"Approved" | "Rejected"`, required)
  - `justification` (`string`, max 2,000 chars; required for `Rejected` and required for `Approved` whenever active unresolved Medium/Low exceptions exist)
- **Success Response (`200`):** `{ status: "decided", decision: ApprovalDecisionRecord, order: PurchaseOrder, metrics: ApprovalDashboardMetrics }`.
- **Error Responses:**
  - `400 INVALID_ID` / `INVALID_REQUEST` / `INVALID_DECISION` / `JUSTIFICATION_TOO_LONG` / `ORDER_NOT_SAVED`
  - `400 APPROVAL_BLOCKED` — includes `blockingReasons: string[]` (missing validation, `requiresRevalidation: true`, failed validation, or active Critical/High exceptions)
  - `400 JUSTIFICATION_REQUIRED` — approving with active Medium/Low exceptions and blank justification
  - `400 EXPLANATION_REQUIRED` — rejecting with blank explanation
  - `404 ORDER_NOT_FOUND` — order ID does not match a saved PO
  - `409 DUPLICATE_DECISION` — repeating the current status without an intervening edit
- **Audit Side Effect:** Appends decision to `data/approval-decisions.json` and `PO_APPROVED` or `PO_REJECTED` to `data/audit-events.json`.

---

## 6. Audit Trail Endpoints

### `GET /api/audit-events`
- **Query Params (all optional):**
  - `orderId` — case-insensitive substring match against `orderId` or `poNumber`
  - `eventType` — exact match against one of the 16 `AuditEventType` values
  - `actor` — case-insensitive substring match against `actor`
- **Response (`200`):** `{ status: "ok", totalEvents: number, events: PersistentAuditEvent[] }` (newest first).

### `POST /api/audit-events/client`
- **Purpose:** Allows the browser to log only two safe client-initiated lifecycle events (`PO_UPLOADED`, `EXTRACTION_EDITED`). Actor is forced server-side to `"Demo User"`.
- **Request Body:**
  - `eventType` (`"PO_UPLOADED" | "EXTRACTION_EDITED"`, required)
  - `description` (`string`, required)
  - `orderId`, `poNumber`, `statusOrDecision`, `details` (optional strings)
- **Success Response (`201`):** `{ status: "logged", event: PersistentAuditEvent }`.
- **Error Responses:** `400 INVALID_REQUEST` / `DISALLOWED_EVENT_TYPE` / `DESCRIPTION_REQUIRED`.
