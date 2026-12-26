# SmartOps AI — Screenshot Capture Guide

No synthetic or generated images are stored in `docs/portfolio/screenshots/`. Capture genuine screenshots directly from the running **SmartOps AI** Preview application and save them using the exact filenames below so they render automatically in `README.md`.

---

## General Capture Guidelines

- **Recommended viewport:** Desktop browser at **1440 × 900** (or 1280 × 800 minimum), `100%` zoom, light OS appearance.
- **Framing:** Capture the full application viewport (floating top navigation rail + main content area).
- **Exclude from every screenshot:**
  - Browser address bar, bookmarks bar, tabs, and OS taskbar/dock.
  - Browser developer tools (Console / Network / Elements).
  - Local filesystem paths, terminal windows, `.env` files, or API keys/secrets.
  - Any real customer documents or personal data (use only the fictional records listed below).
- **Format:** PNG (`.png`).

---

## Required Screenshots

### 1. `docs/portfolio/screenshots/dashboard.png`
- **Screen to open:** **Dashboard** (default landing view).
- **Record / state to show:** Current persisted data displaying the live 4-card approval summary strip (`Pending Approval`, `Approved Orders`, `Rejected Orders`, `Awaiting Attention`), KPI row, Order Value Processed gauge, Sample Documents card, Document Queue, and Recent Purchase Orders table.
- **Must be visible:** Top navigation rail showing all six active modules (`Dashboard`, `Orders`, `Documents`, `Exceptions`, `Approvals`, `Audit`), the four live approval metric cards, and at least the top rows of Recent Purchase Orders.
- **Exclude:** Hovered tooltips that obscure chart labels; browser chrome.

### 2. `docs/portfolio/screenshots/document-processing.png`
- **Screen to open:** **Document Processing**.
- **Record / scenario to use:** Select one of the two built-in fictional sample PO scans (e.g., Sample PO 1) and run **Process with Gemini** if `GEMINI_API_KEY` is configured — or frame the upload panel, retained binary badge, Gemini Extraction Pipeline card, and side-by-side document preview.
- **Must be visible:** Left upload & extraction pipeline cards, right document preview, and (if extracted) the top of the editable **Extracted Purchase Order Details** review panel showing confidence/missing indicators and **Save Purchase Order**.
- **Exclude:** Any real/personal PDFs or raw error messages showing internal configuration.

### 3. `docs/portfolio/screenshots/business-validation.png`
- **Screen to open:** **Purchase Orders** → click **`PO-P4-TEST-CRIT`** (*Meridian Robotics*) to open the slide-over detail drawer, then scroll to the **Business Validation** section.
- **Record / state to show:** Shows `Exceptions detected` status alongside rule-by-rule results (`Rule 1 – Product SKU Validation` failing on unknown SKU, plus remaining rules).
- **Alternate clean-pass option:** `PO-2026-7788` (*Alder Valley Assemblies*) shows `Validation passed`.
- **Must be visible:** PO header number, separate Validation vs. Review/Approval status readouts, **Run Business Validation** button, and expanded rule summary.
- **Exclude:** Unrelated browser pop-ups or overlapping scrollbars if avoidable.

### 4. `docs/portfolio/screenshots/exception-management.png`
- **Screen to open:** **Exceptions**.
- **Record / state to show:** Keep filter on **All Active** (showing active exceptions for `PO-2026-4121`, `PO-P4-TEST-CRIT`, and `PO-P4-TEST-MED`) and click one exception row (e.g., the Critical unknown SKU exception on `PO-P4-TEST-CRIT` or an exception on `PO-2026-4121`) so the investigation drawer is visible on the right.
- **Must be visible:** Live exception summary metrics, severity/status filter controls, active exception rows, and the investigation panel showing Expected vs. Actual values, status selector, notes, and status history.
- **Exclude:** Avoid modifying/saving test notes just for the screenshot unless intentional.

### 5. `docs/portfolio/screenshots/approval-workflow.png`
- **Screen to open:** **Purchase Orders** → open either:
  - **`PO-P4-TEST-VALID`** (*Apex Precision Manufacturing*) — recommended because it demonstrates `Pending Approval`, the re-validation required banner after a material edit, **Approve** blocked until re-validated, and the preserved prior `Approved` decision under **Approval History**; **or**
  - **`PO-P4-TEST-MED`** (*Southern Cross Hydraulics*) — shows `Approved` status with an active Medium exception and recorded justification; **or**
  - **`PO-P4-TEST-REJ`** (*Kestrel Automation*) — shows `Rejected` status with recorded explanation.
- **Must be visible:** Clearly labeled simulated actor (`Demo User`), **Approval Status** label separate from Validation/Review statuses, eligibility/blocking explanation, Approve/Reject controls, and Approval History section (expanded if showing `PO-P4-TEST-VALID`).
- **Exclude:** Do not alter existing decisions solely to take a screenshot.

### 6. `docs/portfolio/screenshots/audit-trail.png`
- **Screen to open:** **Audit Trail**.
- **Record / state to show:** Unfiltered chronological list showing diverse append-only event types (`PO_UPLOADED`, `PO_SAVED`, `VALIDATION_EXECUTED`, `PO_APPROVED`, `PO_EDITED`, `APPROVAL_RESET`, `PO_REJECTED`), with one event clicked (e.g., `APPROVAL_RESET` or `PO_APPROVED`) to open its detail drawer.
- **Must be visible:** Search bar, Event Type & Actor filters, ISO 8601 timestamps, `Demo User` / system actors, and detail drawer showing the `Open Purchase Order` shortcut.
- **Exclude:** Any raw personal data or developer consoles.

### 7. `docs/portfolio/screenshots/dashboard-updated.png`
- **Screen to open:** **Dashboard** (updated header showing the segmented tab toggle: `Overview` | `AI Performance` | `Architecture`).
- **Record / state to show:** Default **Overview** tab framed to capture the key live approval/exception KPI cards alongside the updated tab switcher leading to the AI Performance section.
- **Must be visible:** Top navigation rail, the `Overview` / `AI Performance` / `Architecture` segmented control, key dashboard KPI cards, and live summary metrics.
- **Exclude:** Browser chrome, developer tools, or hovered tooltips covering metrics.

### 8. `docs/portfolio/screenshots/ai-performance.png`
- **Screen to open:** **Dashboard → AI Performance**.
- **Record / state to show:** Live metrics returned from `GET /api/ai-performance` showing AI extraction performance KPIs (submitted, succeeded/failed, success rate, average processing time), **Extraction Confidence Distribution**, **Documents Requiring Manual Corrections**, and **Deterministic Business Validation & Human Oversight** indicators.
- **Must be visible:** Clear provenance badges (`Actual` vs. `Insufficient data` where tracked runs do not exist) and the separation between AI extraction performance and deterministic business validation/human oversight. Do **not** imply that missing telemetry represents measured performance.
- **Exclude:** Fabricated numbers, edited screenshots, or developer consoles.

### 9. `docs/portfolio/screenshots/ai-confidence-validation.png`
- **Screen to open:** **Document Processing** → extract one of the fictional sample PO documents with Gemini and scroll to the **Extracted Purchase Order Details** review panel.
- **Record / state to show:** Overall extraction assessment banner (`High` / `Medium` / `Low`), confidence distribution strip, **Fields Recommended for Review** list, and editable header/line-item inputs showing distinct field-level confidence indicators (`High`, `Medium`, `Low`, `Missing`) and inline validation issues.
- **Must be visible:** Overall assessment banner, field-level confidence badges, at least one validation issue or review recommendation, and editable field controls (using fictional sample data only).
- **Exclude:** Any real customer documents, PII, or personal email addresses.

### 10. `docs/portfolio/screenshots/solution-architecture.png`
- **Screen to open:** **Dashboard → Architecture** (default **Layered View**).
- **Record / state to show:** Full layered architecture showing Presentation, Express API, External AI Service (Google Gemini), Deterministic Validation & Business Logic, and Local JSON Data layers, with one component selected (such as **Google Gemini API**) so the right-hand **node inspector** panel is populated.
- **Must be visible:** Legend badges, layer headers and directional arrows showing component relationships, clear external vs. internal boundaries, and the node inspector displaying verified source file paths.
- **Exclude:** Cropped layer headers or browser developer tools.

---

## Verification After Capturing

Once all ten PNG files are placed in `docs/portfolio/screenshots/`:
1. Confirm exact lowercase filenames match `README.md`:
   - `dashboard-updated.png`
   - `ai-performance.png`
   - `ai-confidence-validation.png`
   - `solution-architecture.png`
   - `dashboard.png`
   - `document-processing.png`
   - `business-validation.png`
   - `exception-management.png`
   - `approval-workflow.png`
   - `audit-trail.png`
2. Inspect each image to verify valid PNG format and confirm no API keys, real customer data, personal emails, or browser developer tools appear.
3. Preview `README.md` in GitHub or a Markdown viewer to confirm all ten images render cleanly with no broken paths.
