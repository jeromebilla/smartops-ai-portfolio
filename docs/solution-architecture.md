# SmartOps AI — Solution Architecture

> **Status:** Proof of Concept (PoC) — As-Built Documentation  
> **Scope:** Describes the SmartOps AI application **as currently implemented** in this repository. It does **not** claim production readiness, databases, authentication, role-based access control (RBAC), or live ERP integrations.

An interactive version of this architecture diagram is also available inside the running application under **Dashboard → Architecture** (`Layered View` and `Document Flow`).

---

## 1. Architecture Overview

SmartOps AI is a full-stack TypeScript proof of concept built with **React 19 + Vite 8 + Tailwind CSS v4** on the client and **Express 4** (`server.ts`, port `3000`) on the server. It combines server-side **Google Gemini API** document extraction (`gemini-helium` via `@google/genai`) with **deterministic validation rules**, **human-in-the-loop review and approval**, **append-only audit logging**, and **local atomic JSON file persistence**.

```mermaid
flowchart TB
  subgraph PRES["1. Presentation Layer — Browser (React 19 · Vite 8 · Tailwind CSS v4)"]
    direction LR
    DASH["DashboardView<br/>Overview · AI Performance · Architecture"]
    DOCPROC["DocumentProcessingView<br/>& ExtractionReviewPanel"]
    PO["PurchaseOrdersView<br/>BusinessValidation · ApprovalWorkflow"]
    EXC["ExceptionsView"]
    APP_AUD["ApprovalsView &<br/>AuditTrailView"]
  end

  subgraph API["2. Application / API Layer — server.ts (Express 4, Port 3000)"]
    direction LR
    API_EXT["POST /api/documents/extract"]
    API_PO["GET / POST / PUT<br/>/api/purchase-orders"]
    API_VAL["POST .../validate<br/>GET /api/validation/runs<br/>GET/PATCH /api/exceptions"]
    API_APP["GET /api/approvals<br/>POST .../approval<br/>GET/POST /api/audit-events"]
    API_MET["GET /api/ai-performance<br/>GET /api/catalogue<br/>GET /api/health"]
  end

  subgraph EXT["3. External Service — AI Processing Layer"]
    GEMINI["Google Gemini API<br/>(gemini-helium · @google/genai)<br/>store: false · Structured JSON<br/>Field Confidence Metadata"]
  end

  subgraph LOGIC["4. Validation & Business Logic Layer (Deterministic + Human Gate)"]
    direction LR
    EXT_VAL["extractionValidator.ts &<br/>extractionAssessment.ts<br/>(Schema, Format, Math, Confidence)"]
    BIZ_VAL["businessValidationEngine.ts<br/>(Rules 1–6 · SHA-256 Hash)"]
    EXC_MGR["validationStore.ts<br/>(Exception Lifecycle & Dedup)"]
    APP_GATE["approvalAndAuditStore.ts<br/>(Eligibility · Actor: Demo User)"]
    METRICS["aiPerformanceMetrics.ts<br/>(Metadata-Only Telemetry)"]
  end

  subgraph DATA["5. Data Layer — Local JSON Files (/data/) & Static Reference Data"]
    direction LR
    J_PO[("saved-purchase-orders.json")]
    J_EXT[("ai-extraction-events.json")]
    J_RUN[("validation-runs.json")]
    J_EXC[("managed-exceptions.json")]
    J_DEC[("approval-decisions.json")]
    J_AUD[("audit-events.json")]
    SIM["Static In-Memory Modules<br/>productCatalogue.ts · mockData.ts<br/>(Simulated — NOT Live ERP)"]
  end

  PRES -->|"HTTP / JSON (/api/*)"| API
  DOCPROC -.->|"Client-side live checks"| EXT_VAL
  API_EXT -->|"Server-side GEMINI_API_KEY"| GEMINI
  GEMINI -->|"Structured JSON + Confidence"| API_EXT
  API_EXT --> EXT_VAL
  API_EXT --> METRICS
  API_EXT --> APP_GATE
  API_PO --> J_PO
  API_PO --> APP_GATE
  API_VAL --> BIZ_VAL
  API_VAL --> EXC_MGR
  BIZ_VAL --> SIM
  EXC_MGR --> J_RUN
  EXC_MGR --> J_EXC
  API_APP --> APP_GATE
  APP_GATE --> J_DEC
  APP_GATE --> J_AUD
  METRICS --> J_EXT
  API_MET --> METRICS
  API_MET --> J_PO
  API_MET --> J_RUN
  API_MET --> J_EXC
  API_MET --> J_DEC
  API_MET --> J_AUD
  API_MET --> SIM
```

---

## 2. Component Descriptions

### Presentation Layer (`src/`)
- **`src/App.tsx` & `src/components/layout/TopNav.tsx`:** Root client state manager and six-section top navigation (`Dashboard`, `Purchase Orders`, `Document Processing`, `Exceptions`, `Approvals`, `Audit Trail`). Hydrates persisted state on startup via client services in `src/services/`.
- **`src/components/dashboard/DashboardView.tsx`:** Hosts three segmented tabs without adding extra top-level navigation items:
  - **Overview:** Existing operational summary, purchase order snapshots, and clearly static simulated volume charts (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`).
  - **AI Performance (`AiPerformanceSection.tsx`):** Live KPI cards, confidence distribution, manual correction rates, independent validation/exception counts, human oversight status, and source provenance table (`Actual` vs. `Insufficient data`).
  - **Architecture (`SolutionArchitectureSection.tsx`):** Interactive as-built layered diagram, document flow view, legend, and source-file inspector.
- **`src/components/documentProcessing/DocumentProcessingView.tsx` & `ExtractionReviewPanel.tsx`:** Supports local PDF/PNG/JPEG selection (≤10 MB, binary readability check) and fictional sample POs, invokes server-side Gemini extraction, displays field-level AI confidence badges (`High`, `Medium`, `Low`, `Missing`, `Edited`), runs live extraction validation and review recommendations (`src/utils/extractionAssessment.ts`), and allows manual correction before saving.
- **`src/components/purchaseOrders/PurchaseOrdersView.tsx`, `BusinessValidationSection.tsx`, `ApprovalWorkflowSection.tsx`:** Unified workspace for saved POs and simulated demo records. Displays the read-only **Original AI Extraction Assessment** separately from deterministic **Business Validation** (Rules 1–6) and the human **Approval Workflow**.
- **`src/components/exceptions/ExceptionsView.tsx`:** Manages active and historical exceptions with severity filters, status updates (`Open`, `Under investigation`, `Resolved`, `Accepted with justification`), and justification capture.
- **`src/components/approvals/ApprovalsView.tsx` & `src/components/auditTrail/AuditTrailView.tsx`:** Dedicated views for approval readiness/decisions (simulated actor: `Demo User`) and filterable append-only audit history.

### Application / API Layer (`server.ts`)
Express 4 server listening on port `3000` (with Vite middleware in development and static `dist/` serving in production). Disables `x-powered-by` and enforces a `16mb` JSON body limit for base64 document uploads.

| Method | Endpoint | Purpose | Primary Store / Module |
| --- | --- | --- | --- |
| `GET` | `/api/health` | Server health and Gemini key presence check | `server.ts` |
| `GET` | `/api/catalogue` | Serves fictional product catalogue & tolerances | `src/data/productCatalogue.ts` |
| `POST` | `/api/documents/extract` | Validates MIME/magic bytes, calls Gemini, normalizes JSON, logs metadata-only run & audit events | `aiPerformanceMetrics.ts`, `extractionValidator.ts` |
| `GET` | `/api/purchase-orders` | Returns saved POs enriched with latest validation status | `purchaseOrderStore.ts` |
| `POST` | `/api/purchase-orders` | Saves reviewed PO (with duplicate check + original/saved snapshots) | `purchaseOrderStore.ts` |
| `PUT` | `/api/purchase-orders/:id` | Updates saved PO, marks re-validation required, resets prior approval | `purchaseOrderStore.ts` |
| `POST` | `/api/purchase-orders/:id/validate` | Executes deterministic business rules 1–6 and updates exceptions | `businessValidationEngine.ts`, `validationStore.ts` |
| `GET` | `/api/validation/runs` | Lists persisted validation run snapshots | `validationStore.ts` |
| `GET` | `/api/exceptions` | Lists active/historical exceptions + summary metrics | `validationStore.ts` |
| `PATCH` | `/api/exceptions/:id` | Updates exception status and justification notes | `validationStore.ts` |
| `GET` | `/api/approvals` | Returns approval decisions and readiness metrics | `approvalAndAuditStore.ts` |
| `POST` | `/api/purchase-orders/:id/approval` | Evaluates eligibility & records human `Approved`/`Rejected` decision (`Demo User`) | `approvalAndAuditStore.ts` |
| `GET` | `/api/audit-events` | Returns filterable append-only audit events | `approvalAndAuditStore.ts` |
| `POST` | `/api/audit-events/client` | Accepts only `PO_UPLOADED` and `EXTRACTION_EDITED` client audit events | `approvalAndAuditStore.ts` |
| `GET` | `/api/ai-performance` | Aggregates live AI extraction, confidence, correction, validation, and oversight metrics | `aiPerformanceMetrics.ts` |

### AI Processing Layer (External Cloud Service)
- **Google Gemini API** invoked server-side via `@google/genai` (`ai.interactions.create`) using `process.env.GEMINI_API_KEY` (never sent to the browser).
- **Model:** `gemini-helium`
- **Configuration:** `store: false`, `thinking_level: 'low'`, structured JSON output constrained by `PURCHASE_ORDER_EXTRACTION_JSON_SCHEMA` (`src/services/extractionContract.ts`), and anti-fabrication system instructions returning `null` for missing/illegible values.
- **Resilience:** Retries transient HTTP `500`, `502`, `503`, and `504` responses up to 2 attempts with backoff (`650ms * attempt`).

### Validation & Business Logic Layer
- **`src/utils/extractionValidator.ts`:** Server-side schema validation/normalization (`validateAndNormalizeExtraction`) and shared missing/uncertain field counter (`countMissingOrUncertainFields`).
- **`src/utils/extractionAssessment.ts`:** Pure deterministic document-level quality assessment (`assessPurchaseOrderExtraction`) evaluating field confidence badges, mandatory completeness, ISO calendar dates, formatting, line/subtotal/grand-total math (`±0.01`), header consistency, and prioritized review recommendations.
- **`src/server/businessValidationEngine.ts`:** Deterministic rule engine (`evaluatePurchaseOrderBusinessRules`) evaluating Rules 1–6 against `src/data/productCatalogue.ts`:
  - Rule 1: Product SKU existence and active status.
  - Rule 2: Simulated inventory availability.
  - Rule 3: Quantity, MOQ, and maximum order quantity limits.
  - Rule 4: Unit price comparison (`±1%` tolerance).
  - Rule 5: Financial reconciliation (`±AUD 0.01` rounding tolerance).
  - Rule 6: Mandatory header and line-item information.
- **`src/server/validationStore.ts`:** Deduplicates active exceptions using deterministic SHA-256 fingerprints and archives superseded findings as historical.
- **`src/server/approvalAndAuditStore.ts`:** Enforces approval eligibility checks, records decisions under `SIMULATED_ACTOR = 'Demo User'`, and appends audit events.
- **`src/server/aiPerformanceMetrics.ts`:** Records metadata-only extraction events and computes live metrics without mixing in static demo chart data.

### Data Layer (`data/*.json` & `src/data/*.ts`)
No relational or NoSQL database is used. All runtime records are stored as versioned JSON files (`{ version: 1, ... }`) written atomically via temporary file write + `fs.renameSync`:

- `data/saved-purchase-orders.json` — saved POs, editable line items, `hasManualEdits`, and `originalExtraction` / `savedExtraction` snapshots.
- `data/ai-extraction-events.json` — metadata-only Gemini extraction log (status, model, MIME type, size, durationMs, lineItemCount, errorCode, confidenceCounts; **never** document contents or API keys).
- `data/validation-runs.json` — immutable snapshots of Rule 1–6 executions and `orderDataHash`.
- `data/managed-exceptions.json` — active and historical exceptions with status/justification notes.
- `data/approval-decisions.json` — human approval/rejection decision records (`Demo User`).
- `data/audit-events.json` — append-only chronological audit trail.
- `src/data/productCatalogue.ts` & `src/data/mockData.ts` — static, fictional reference datasets (not connected to any live ERP).

---

## 3. Document Processing Workflow

```mermaid
flowchart LR
  S1["1. Upload / Select PO<br/>(PDF, PNG, JPEG ≤10 MB)"]
  S2["2. MIME & Magic-Byte Check<br/>+ Gemini Extraction<br/>(gemini-helium, store: false)"]
  S3["3. Schema Normalize<br/>& Log Metadata Event"]
  S4["4. AI Confidence &<br/>Extraction Validation<br/>(Client, ±0.01 Math)"]
  S5["5. Human Review<br/>& Manual Corrections"]
  S6["6. Save PO<br/>(Original + Saved Snapshots)"]
  S7["7. Business Validation<br/>(Rules 1–6 vs Simulated<br/>AUD Catalogue)"]
  S8["8. Exception Triage,<br/>Human Approval (Demo User)<br/>& Audit Trail"]

  S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
```

1. **Upload / Select PO:** User chooses a local PDF, PNG, or JPEG (≤10 MB, verified readable in memory) or selects one of the sample POs.
2. **Validate & Extract:** Client posts base64 content to `POST /api/documents/extract`. Express checks MIME allowlist and file magic bytes (invalid uploads return HTTP `400` without polluting telemetry), then calls Google Gemini API server-side.
3. **Normalize & Log:** `validateAndNormalizeExtraction()` enforces schema types and records metadata-only outcome/timing/confidence counts in `data/ai-extraction-events.json` and `data/audit-events.json`.
4. **Confidence & Extraction Check:** `assessPurchaseOrderExtraction()` flags Low/Medium confidence fields, missing mandatory values, invalid formats (including impossible dates), and arithmetic mismatches.
5. **Human Review & Edit:** Reviewer inspects flagged fields using **ExtractionReviewPanel.tsx** and applies manual edits (tracked with `status: 'edited'`).
6. **Save Purchase Order:** `POST /api/purchase-orders` persists both `originalExtraction` and `savedExtraction` snapshots to `data/saved-purchase-orders.json` with duplicate PO detection.
7. **Deterministic Business Validation:** `POST /api/purchase-orders/:id/validate` runs Rules 1–6 against the simulated catalogue, writing `data/validation-runs.json` and `data/managed-exceptions.json`.
8. **Approval & Audit:** After resolving or justifying blocking exceptions, a human records `Approved` or `Rejected` (as simulated actor `Demo User`). Post-save edits set `requiresRevalidation` and reset prior approvals.

---

## 4. AI vs. Deterministic Processing Boundaries

| Concern | Mechanism | Source | Notes |
| --- | --- | --- | --- |
| Document field & line-item extraction | **AI (Probabilistic)** | Google Gemini API (`gemini-helium`) | Server-side only, `store: false`, constrained JSON schema |
| Field confidence labels | **AI (Qualitative self-assessment)** | Gemini response metadata | `high` / `medium` / `low` / `null` — not calibrated probabilities or guarantees |
| File allowlist & magic-byte checks | **Deterministic** | `server.ts` | Rejects malformed or mismatched PDF/PNG/JPEG payloads |
| Schema normalization | **Deterministic** | `src/utils/extractionValidator.ts` | Rejects invalid JSON or missing schema keys |
| Document-only format, math & consistency | **Deterministic** | `src/utils/extractionAssessment.ts` | Client-side, live during human review; no catalogue lookup |
| Rules 1–6 (SKU, stock, MOQ, price, math, mandatory) | **Deterministic** | `src/server/businessValidationEngine.ts` | Zero AI calls; SHA-256 fingerprinting against simulated catalogue |
| Exception lifecycle & approval gating | **Deterministic + Human Control** | `validationStore.ts`, `approvalAndAuditStore.ts` | Human (`Demo User`) makes final approve/reject decisions |
| AI performance & operational metrics | **Deterministic** | `src/server/aiPerformanceMetrics.ts` | Aggregated solely from persisted JSON files; reports `insufficient_data` honestly |

---

## 5. Data Persistence Approach

- All runtime data lives in six JSON files under `data/`.
- Writes use a **temp file + `fs.renameSync`** atomic pattern to avoid partial writes during single-process execution.
- Binary PO documents are **never** persisted to disk on the server or stored in audit/extraction logs; only metadata (MIME type, size, duration, line-item count, confidence counts) is logged.
- Static simulated catalogue and demo PO records reside in TypeScript modules (`src/data/`) and are read-only reference data.

---

## 6. Key Technical Design Decisions

1. **Server-side AI boundary:** Keeping `@google/genai` and `GEMINI_API_KEY` solely inside Express (`server.ts`) prevents secret exposure in browser bundles and allows magic-byte validation and retries prior to model invocation.
2. **Privacy-minimized extraction calls & telemetry:** `store: false` avoids retaining uploaded document payloads in Gemini interaction storage, and `data/ai-extraction-events.json` stores only operational metadata and confidence counts.
3. **Strict separation between AI extraction and business validation:** Gemini extracts document facts; deterministic TypeScript code enforces completeness, arithmetic, SKU/inventory/price rules, and approval eligibility.
4. **Dual extraction snapshot preservation:** Storing both `originalExtraction` and `savedExtraction` enables manual-correction metrics, original-extraction assessments, and full audit transparency.
5. **Re-using existing UI chrome:** Placing **AI Performance** and **Architecture** as segmented tabs inside `DashboardView.tsx` keeps top navigation uncluttered and preserves existing workflows.

---

## 7. Current Architectural Limitations

- **JSON file persistence (no database):** Suitable for a single-node PoC only; lacks transactional isolation, multi-instance scaling, indexing, backups, and concurrent multi-user locking.
- **No authentication or RBAC:** All human actions execute under a single simulated actor (`Demo User`). Endpoint access is unauthenticated.
- **Simulated catalogue & inventory (no live ERP):** Product SKUs, stock levels, MOQ/max rules, and pricing tolerances come from hardcoded `src/data/productCatalogue.ts`.
- **USD / AUD currency inconsistency:** Extracted or saved purchase orders may carry `USD`, whereas catalogue pricing and tolerances in `businessValidationEngine.ts` evaluate amounts in `AUD` without FX conversion.
- **Qualitative AI confidence:** Gemini confidence labels (`high`/`medium`/`low`) are self-reported indicators of visual clarity, not statistically calibrated accuracy probabilities.
- **Legacy pre-telemetry records:** Early saved POs predate `data/ai-extraction-events.json` and therefore lack request-level latency and failure records.
- **No automated CI test suite or production observability stack:** Verification relies on TypeScript checking (`tsc --noEmit`), build verification, API checks, and targeted `tsx` unit assertions rather than a full CI/CD test harness or external monitoring platform.
- **Ephemeral uploaded file previews:** Uploaded PDFs/images remain only in browser memory (`ObjectURL`) and are not archived for later viewing after page reload.
