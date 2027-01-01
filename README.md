# SmartOps AI â€“ Manufacturing Document Intelligence

> **Proof of Concept:** An AI-assisted purchase order processing proof of concept demonstrating document extraction, field-level confidence and extraction validation, deterministic business validation, exception management, human-controlled approval, and live operational metrics. Built with synthetic data only â€” **not a production system**.

---

## Executive Overview

Manufacturing teams often receive customer purchase orders (POs) as PDF or scanned image attachments that must be manually re-keyed into internal workflows. That process creates risk of missing fields, pricing discrepancies, quantity mismatches, and stock shortages, while leaving limited visibility into who reviewed or approved an order.

**SmartOps AI** separates incoming PO handling into three controlled stages: **Google Gemini** extracts structured fields and qualitative confidence indicators from uploaded PDF or image documents; a **deterministic validation layer** checks extracted formatting/math and then validates saved orders against a simulated 10-SKU product catalogue using explicit rules; and a **human approval workflow** enforces eligibility checks, requires justification or rejection explanations where appropriate, and records an append-only application audit trail. AI assists with data capture â€” it never validates business rules or approves orders on its own.

---

## Business Problem & Proposed Solution

| Before (Manual PO Handling) | SmartOps AI Proof-of-Concept Workflow |
|---|---|
| Manual re-keying of purchase order headers and line items | AI-assisted structured extraction from PDF, PNG, and JPEG files |
| Repetitive manual checks of SKUs, quantities, prices, and totals | Field-level confidence indicators, extraction validation, and editable review |
| Late discovery of discrepancies or missing information | Deterministic rule-based validation against catalogue, stock, MOQ, price, and math checks |
| Limited visibility into exception resolution and approval decisions | Exception investigation with history, explicit human approve/reject controls, and append-only audit records |
| No visibility into AI extraction runs or manual correction rates | Live AI Performance Dashboard reporting actual persisted metrics and explicit data provenance |

*Note: This proof of concept has not been benchmarked in live manufacturing operations, so no productivity, time-saving, or accuracy percentages are claimed.*

---

## End-to-End Workflow

1. **Upload purchase order** (PDF, PNG, or JPEG up to 10 MB, or built-in fictional sample scan).
2. **Verify PDF/image file** (client binary readability check and server magic-byte signature validation).
3. **Extract document information using Gemini** (structured JSON schema, server-side only, `store: false`, metadata-only run logging).
4. **Assess AI confidence and review extracted fields** (qualitative confidence indicators, format/math validation, prioritized review recommendations, editable fields; original snapshot preserved).
5. **Save purchase order** (persists as `Awaiting human review` and `Pending Approval`; prevents duplicates).
6. **Run business validation** (deterministic Rules 1â€“6 checked independently of AI).
7. **Investigate and manage exceptions** (status tracking, notes, mandatory resolution explanations, history).
8. **Assess approval eligibility** (server-side checks on validation state and exception severity).
9. **Human approves or rejects** (inline confirmation for approve; mandatory explanation for reject; simulated actor `Demo User`).
10. **Record events in the audit trail** (append-only chronological log across 16 lifecycle event types).

```mermaid
flowchart TD
    A["1. Upload PO (PDF / PNG / JPG)"] --> B["2. Binary & Magic-Byte Verification"]
    B --> C["3. Gemini Structured Extraction (AI)"]
    C --> D["4. AI Confidence, Extraction Check & Human Edit"]
    D --> E["5. Save Purchase Order (Pending Approval)"]
    E --> F["6. Deterministic Business Validation (Rules 1â€“6)"]
    F --> G{"Exceptions Detected?"}
    G -- "Yes" --> H["7. Exception Investigation & Resolution"]
    H --> I["8. Server-Side Approval Eligibility Check"]
    G -- "No" --> I
    I --> J{"Eligible for Approval?"}
    J -- "Blocked (Unvalidated / Edited / Critical / High)" --> H
    J -- "Yes (Medium/Low require justification)" --> K["9. Human Decision: Approve or Reject (Demo User)"]
    K --> L["10. Append-Only Audit Trail & Decision History"]
    E -. "Material Edit After Decision" .-> M["Reset to Pending Approval & Require Re-Validation"]
    M --> F
```

---

## Key Implemented Capabilities

### Core Purchase Order Workflow

| Capability | Summary |
|---|---|
| PDF and image upload | Drag-and-drop or file picker for PDF, PNG, and JPEG (max 10 MB) with client/server verification |
| Gemini-powered structured extraction | Server-side `@google/genai` extraction into typed header and multi-line-item JSON fields |
| Editable fields & missing-field detection | Highlighted indicators for missing/uncertain/low-confidence values, editable `Currency`, add/remove line items, original vs. saved diff snapshot |
| Purchase order persistence | Atomic JSON storage preserving records across refreshes and server restarts with duplicate checks |
| SKU and catalogue validation | Rule 1 checks missing, unknown, and inactive/discontinued SKUs against 10 fictional items |
| Inventory availability checks | Rule 2 compares requested quantities against static simulated stock (read-only) |
| Quantity, MOQ, and pricing checks | Rules 3â€“4 verify positive quantity, MOQ/max limits, and Â±1% unit price tolerance |
| Financial reconciliation | Rule 5 verifies line totals, subtotal, tax validity, and grand total (Â±AUD 0.01 tolerance) |
| Exception investigation & history | Filterable workspace with notes, mandatory resolution explanations, deduplication, and superseded history |
| Human approval & rejection safeguards | Server-enforced eligibility, Critical/High blocking, Medium/Low justification, duplicate prevention |
| Append-only application audit history | 16 event types with ISO 8601 timestamps, filters, search, and event detail drawer |
| Live dashboard approval & exception metrics | Persisted counts for Pending Approval, Approved, Rejected, Awaiting Attention, and Open Exceptions |

### Completed Enhancements

#### 1. AI Performance Dashboard (`Dashboard â†’ AI Performance`)
- Reports extraction performance and processing telemetry from `data/ai-extraction-events.json` (total submitted, succeeded/failed counts, success rate, average and min/max processing duration, and recent run history).
- Displays field-level **confidence distribution** (`High`, `Medium`, `Low`, `Missing / null`), **manual correction rates** (pre-save snapshot diffs and all manual edits), **deterministic validation outcomes**, **exception counts**, and **human-oversight indicators** strictly separated from AI extraction metrics.
- Includes a **Data Sources & Measurement Transparency** table identifying whether each metric group comes from actual persisted records or lacks data.
- **No fabricated telemetry:** When extraction telemetry records are missing, the dashboard explicitly reports **Insufficient data** rather than presenting simulated or invented performance numbers. Static demo volume charts remain isolated on the **Overview** tab.

#### 2. AI Confidence and Validation (`Document Processing` & `Purchase Orders`)
- Displays **field-level qualitative confidence indicators** (`High`, `Medium`, `Low`, `Missing`, `Edited`) across header fields (including `Currency`) and every line-item column, paired with an inline explanation of what the indicator represents.
- Runs deterministic **extraction validation** (`src/utils/extractionAssessment.ts`) checking mandatory completeness, impossible/invalid dates, currency format, negative/zero values, suspicious header values, duplicate SKU advisories, line math (`qty Ã— unitPrice`), subtotal sums, and grand total reconciliation (Â±0.01).
- Generates prioritized, filterable **human review recommendations** with one-click jump-to-field focus while preserving editable fields and compatibility with saving, re-validation, and approval.
- Displays a document-level **overall extraction assessment** (`High`, `Medium`, `Low`, or `Insufficient confidence data`) with explicit rationale bullets, and surfaces a read-only **Original AI Extraction Assessment** snapshot on saved Gemini purchase orders.
- **Qualitative only:** Confidence labels are self-reported by Gemini based on visual clarity and unambiguityâ€”they are **not** statistically calibrated probability scores or guarantees of accuracy.

#### 3. Solution Architecture (`Dashboard â†’ Architecture`)
- Interactive as-built **Layered Architecture** view showing Presentation, Express API, External Gemini AI, Deterministic Validation/Business Logic, and Local JSON Data layers with a clear legend distinguishing external services, AI processing, deterministic rules, human controls, and simulated data.
- Clickable **architecture node inspector** revealing exact source file paths, HTTP endpoints, and component boundaries.
- Dedicated **Document Flow** view illustrating the 8-step progression from upload through extraction, validation, human approval, and audit logging.
- Full written reference with Mermaid diagrams: **[Solution Architecture](docs/solution-architecture.md)**.

#### 4. Enterprise Readiness (`docs/enterprise-readiness.md`)
- Evaluates the current proof of concept against practical enterprise requirements across **Security & Privacy**, **AI Governance & Human Oversight**, **Data Management & Auditability**, **Operational Readiness**, and **Enterprise Integration**.
- Classifies each area as *Implemented*, *Partially implemented*, *Not implemented*, or *Requires further assessment*, backed by repository evidence, identified gaps/risks, and a **3-stage prioritised improvement roadmap**.
- Clearly distinguishes the current proof of concept from a production-ready enterprise solution: **[Enterprise Readiness Summary](docs/enterprise-readiness.md)**.

---

## Technology Architecture

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite 8, TypeScript, Tailwind CSS v4, `lucide-react` |
| Backend | Express 4 server (`server.ts`, port `3000`) serving REST endpoints (`GET /api/ai-performance`, extraction, PO CRUD, validation, exceptions, approvals, audit) and frontend assets |
| AI Integration | Google Gemini API via `@google/genai` (`ai.interactions.create`, `gemini-helium`, server-side only, `store: false`) |
| Persistence | Six local atomic JSON files in `data/` (`saved-purchase-orders.json`, `ai-extraction-events.json`, `validation-runs.json`, `managed-exceptions.json`, `approval-decisions.json`, `audit-events.json`) |

**Three Separated Responsibilities:**
1. **Gemini (AI)** â€” reads uploaded document content and proposes structured purchase order fields with qualitative confidence metadata. It does **not** make approval decisions.
2. **Deterministic validation logic** â€” runs repeatable code-based extraction checks (`src/utils/extractionAssessment.ts`) and business rules (`Rules 1â€“6` in `src/server/businessValidationEngine.ts`) with zero AI involvement.
3. **Human approval workflow** â€” requires explicit human action to approve or reject eligible orders, with server-enforced rules and persistent history.

---

## Human Oversight and Governance

- **Independent statuses:** Extraction/processing status, review status, business validation status, exception status, and approval status are tracked separately so automated steps never imply human approval.
- **Server-side eligibility checks:** `POST /api/purchase-orders/:id/approval` authoritatively enforces rules regardless of client UI state.
- **Critical & High blocking:** Orders with unresolved Critical or High exceptions cannot be approved.
- **Justification & explanation controls:** Approving with active Medium/Low exceptions requires a written justification; rejecting any order requires an explanation.
- **Re-review on material edit:** Editing business fields after approval or rejection resets `approvalStatus` to `Pending Approval`, requires fresh validation, preserves previous decisions, and logs `APPROVAL_RESET`.
- **Append-only audit trail:** Application endpoints provide no edit or delete operations for `data/audit-events.json` or `data/approval-decisions.json`.
- **Simulated actor:** All human actions currently attribute simulated **`Demo User`** (no real login or role-based access control is implemented).

---

## Screenshots

Screenshots are organized into **Dashboard & AI Capabilities**, **Architecture**, and **Core Business Workflow**. Capture guidelines and synthetic record details are documented in the **[Screenshot Capture Guide](docs/portfolio/screenshot-guide.md)**.

### Dashboard & AI Capabilities

1. **Updated Dashboard** â€” `docs/portfolio/screenshots/dashboard-updated.png`
   ![Updated Dashboard showing key KPIs and segmented tabs](docs/portfolio/screenshots/dashboard-updated.png)
2. **AI Performance Dashboard** â€” `docs/portfolio/screenshots/ai-performance.png`
   ![AI Performance Dashboard showing extraction telemetry, confidence distribution, validation outcomes, and oversight metrics](docs/portfolio/screenshots/ai-performance.png)
3. **AI Confidence and Validation** â€” `docs/portfolio/screenshots/ai-confidence-validation.png`
   ![Document Processing extraction review panel with field-level confidence indicators, validation issues, and review recommendations](docs/portfolio/screenshots/ai-confidence-validation.png)

### Architecture

4. **Solution Architecture Diagram** â€” `docs/portfolio/screenshots/solution-architecture.png`
   ![Dashboard Architecture tab displaying the layered architecture and interactive node inspector](docs/portfolio/screenshots/solution-architecture.png)

### Core Business Workflow

5. **Dashboard (Core View)** â€” `docs/portfolio/screenshots/dashboard.png`
   ![Dashboard with live approval and exception metrics](docs/portfolio/screenshots/dashboard.png)
6. **Document Processing** â€” `docs/portfolio/screenshots/document-processing.png`
   ![Document upload and Gemini extraction](docs/portfolio/screenshots/document-processing.png)
7. **Business Validation** â€” `docs/portfolio/screenshots/business-validation.png`
   ![Business validation results](docs/portfolio/screenshots/business-validation.png)
8. **Exception Management** â€” `docs/portfolio/screenshots/exception-management.png`
   ![Exception list and investigation](docs/portfolio/screenshots/exception-management.png)
9. **Approval Workflow** â€” `docs/portfolio/screenshots/approval-workflow.png`
   ![Purchase order approval controls and status](docs/portfolio/screenshots/approval-workflow.png)
10. **Audit Trail** â€” `docs/portfolio/screenshots/audit-trail.png`
    ![Chronological audit history](docs/portfolio/screenshots/audit-trail.png)

---
## SmartOps AI Demonstration

Watch the demonstration walkthrough to see SmartOps AI in action, showcasing AI-powered purchase order extraction, deterministic business rule validation, exception handling, human approval and audit traceability.



https://github.com/user-attachments/assets/350637a0-397f-4f1a-947f-9ff5851cdd35



*The demonstration uses synthetic data and represents a proof of concept, not a production deployment.*

---

## Current Limitations

- **Proof of concept** using fictional/synthetic data only â€” not deployed for production use and holding no enterprise security certification.
- **Simulated `Demo User`** instead of real user authentication, SSO, or role-based access control (RBAC).
- **Local JSON persistence** (`data/*.json`) designed strictly for a single-instance PoC (no database transactions, automated backups, or multi-user concurrency).
- **Fictional product catalogue** (10 SKUs) with static read-only inventory quantities.
- **No live ERP integration**, inventory reservation, stock adjustment, or automated notifications.
- **Currency consistency limitation:** Saved purchase orders currently default to `currency: 'USD'`, whereas catalogue unit prices and financial validation tolerances evaluate in `AUD` without currency conversion. This must be resolved before any real-world use.
- **Qualitative AI confidence:** Gemini confidence labels (`high`/`medium`/`low`) are not statistically calibrated probabilities or guarantees of accuracy.
- **Static chart series:** While approval, exception, order, and AI performance metrics are live, the Dashboard **Overview** **Processing Volume** bar chart uses static simulated demo arrays.

See full details in [Limitations and Roadmap](docs/portfolio/limitations-and-roadmap.md) and [Enterprise Readiness Summary](docs/enterprise-readiness.md).

---

## Technical Documentation

- [Solution Architecture](docs/solution-architecture.md)
- [Enterprise Readiness Summary](docs/enterprise-readiness.md)
- [Architecture (Portfolio Summary)](docs/portfolio/architecture.md)
- [Business Process](docs/portfolio/business-process.md)
- [Capability Matrix](docs/portfolio/capability-matrix.md)
- [API Reference](docs/portfolio/api-reference.md)
- [Security and Governance](docs/portfolio/security-and-governance.md)
- [Limitations and Roadmap](docs/portfolio/limitations-and-roadmap.md)
- [Executive Summary](docs/portfolio/executive-summary.md)
- [Screenshot Capture Guide](docs/portfolio/screenshot-guide.md)

---

## Verification

Phases 1â€“4 and Enhancements 1â€“4 have passed TypeScript checking (`tsc --noEmit`), production builds (`npm run build`), targeted backend/API checks (including `GET /api/ai-performance` and missing-telemetry handling), and deterministic extraction assessment checks. Core workflow Preview testing records are documented in the project portfolio.

No independent third-party security audit, load testing, calibrated AI accuracy benchmark, or production acceptance testing has been conducted.

---

## Project Purpose

SmartOps AI demonstrates applied business analysis, AI-assisted document processing, field-level confidence assessment, deterministic business rules, exception management, human oversight, operational metrics, solution architecture documentation, and enterprise readiness evaluation in a realistic manufacturing procurement scenario â€” deliberately scoped as a transparent, verifiable proof of concept.
