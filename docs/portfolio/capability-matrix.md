# SmartOps AI — Implementation Capability Matrix

Every assessment below is based strictly on verified repository source code and executed tests across Phases 1–4. Roadmap mentions or UI labels alone are not treated as implemented features.

## Status Legend
- **Implemented and verified** — present in source code, wired end-to-end, and exercised by automated API checks and/or build/type checks.
- **Implemented with known limitations** — functional in this proof of concept, with documented constraints preventing production use.
- **Not implemented – future enhancement** — absent from current codebase and listed as roadmap scope only.

---

## Capability Assessment Table

| Capability | Assessment | Evidence (Source Files / Routes) | Notes & Constraints |
|---|---|---|---|
| **PDF and image upload** | **Implemented and verified** | `src/components/documentProcessing/DocumentProcessingView.tsx`, `server.ts` (`POST /api/documents/extract`) | Supports PDF, PNG, and JPEG up to 10 MB; inline PDF preview depends on browser support (graceful fallback retained). |
| **Binary file verification** | **Implemented and verified** | `DocumentProcessingView.tsx` (`file.arrayBuffer()`), `server.ts` (`hasValidMagicBytes`) | Verifies non-empty binary readability client-side and validates `%PDF-`, PNG, and JPEG magic bytes server-side. |
| **Gemini document extraction** | **Implemented with known limitations** | `server.ts` (`ai.interactions.create`, `gemini-helium`), `src/services/documentExtractionService.ts`, `src/services/extractionContract.ts` | Uses strict JSON schema and `store: false`. Requires runtime `GEMINI_API_KEY` secret; output quality still depends on document legibility and model availability. |
| **Editable extracted information** | **Implemented and verified** | `src/components/documentProcessing/ExtractionReviewPanel.tsx` | All header and line-item fields are editable; users can add/remove line items; original extraction snapshot is retained for comparison. |
| **Missing field detection** | **Implemented and verified** | `src/utils/extractionValidator.ts` (`countMissingOrUncertainFields`), `ExtractionReviewPanel.tsx`, `businessValidationEngine.ts` (`RULE_MANDATORY`) | Null/absent values normalize to `status: 'missing'` and highlight in amber; Rule 6 independently flags missing required fields during validation. |
| **Purchase order persistence** | **Implemented with known limitations** | `src/server/purchaseOrderStore.ts`, `data/saved-purchase-orders.json` | Survives refresh and server restart via atomic JSON writes. Single-instance PoC file store only (no database transactions or multi-node concurrency). |
| **Business validation** | **Implemented and verified** | `src/server/businessValidationEngine.ts`, `server.ts` (`POST /api/purchase-orders/:id/validate`) | Pure deterministic Rules 1–6 separated cleanly from AI extraction. Currency mismatch note: saved POs store `currency: 'USD'` while catalogue/tolerances evaluate in `AUD`. |
| **Product catalogue checks** | **Implemented with known limitations** | `src/data/productCatalogue.ts`, `GET /api/catalogue`, `businessValidationEngine.ts` (`RULE_SKU`) | Validates against **10 fictional static SKUs** (including active, out-of-stock, and inactive items). Not connected to a live ERP/PLM master. |
| **Inventory availability checks** | **Implemented with known limitations** | `src/data/productCatalogue.ts`, `businessValidationEngine.ts` (`RULE_INVENTORY`) | Flags zero-stock (Critical) and shortage (High) against static synthetic quantities. Does **not** read live stock, reserve stock, or deduct quantities. |
| **Pricing and quantity validation** | **Implemented and verified** | `businessValidationEngine.ts` (`RULE_QUANTITY`, `RULE_UNIT_PRICE`, `RULE_FINANCIAL`) | Checks positive quantity, MOQ/max limits, ±1% unit price tolerance, and ±AUD 0.01 financial reconciliation (no FX conversion). |
| **Exception investigation** | **Implemented and verified** | `src/components/exceptions/ExceptionsView.tsx`, `PATCH /api/exceptions/:id` | Supports severity/status filters, investigation notes, status transitions (`Open`, `Under investigation`, `Resolved`, `Accepted with justification`), and mandatory resolution explanation. |
| **Exception resolution history** | **Implemented and verified** | `src/server/validationStore.ts`, `data/managed-exceptions.json` | Deduplicates unchanged active exceptions by fingerprint, preserves `statusHistory`, and retains fixed issues as `isHistorical: true` with `supersededByRunId`. |
| **Human approval and rejection** | **Implemented with known limitations** | `src/components/purchaseOrders/ApprovalWorkflowSection.tsx`, `src/components/approvals/ApprovalsView.tsx`, `POST /api/purchase-orders/:id/approval` | Approve (with confirmation step) and Reject (with required explanation) work end-to-end and prevent duplicates (`409`). Uses simulated actor **`Demo User`** without real login. |
| **Approval eligibility controls** | **Implemented and verified** | `src/server/approvalAndAuditStore.ts` (`evaluateApprovalEligibility`), `src/server/purchaseOrderStore.ts` | Server authoritatively blocks unsaved POs, unvalidated/edited POs, and active Critical/High exceptions; mandates justification for active Medium/Low exceptions; resets approval on material edit. |
| **Append-only audit history** | **Implemented with known limitations** | `src/server/approvalAndAuditStore.ts`, `src/components/auditTrail/AuditTrailView.tsx`, `data/audit-events.json`, `data/approval-decisions.json` | No edit/delete API endpoints exist; captures 16 event types with ISO 8601 timestamps. Backed by local JSON files rather than immutable WORM/cloud audit storage. |
| **Dashboard metrics** | **Implemented with known limitations** | `src/components/dashboard/DashboardView.tsx`, `GET /api/approvals`, `GET /api/exceptions` | Approval counts (`Pending Approval`, `Approved Orders`, `Rejected Orders`, `Awaiting Attention`), exception KPIs, and order value totals are live. The **Processing Volume** stacked bar chart uses static demo arrays (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`). |
| **ERP integration** | **Not implemented – future enhancement** | No ERP client, webhook, or sync routes exist | Simulated catalogue and demo orders only. |
| **Real user authentication and roles** | **Not implemented – future enhancement** | `SIMULATED_ACTOR = 'Demo User'` in `src/server/approvalAndAuditStore.ts` | No login flow, sessions, SSO, or RBAC permissions. |
| **Production database** | **Not implemented – future enhancement** | Local JSON files under `data/*.json` | No PostgreSQL, Cloud SQL, Firestore, or ORM configured. |
| **Automated notifications** | **Not implemented – future enhancement** | No email, Slack, Teams, or Power Automate integration in codebase | All updates are visible only inside the web UI. |
| **Production deployment** | **Not implemented – future enhancement** | Runs in Google AI Studio Build preview environment (`npm run dev` / `npm run start`) | No CI/CD pipeline, container orchestration, TLS termination config, external observability, or SLA monitoring in repo. |

---

## Verification Scope Summary
- Automated checks executed in Phase 4 verified REST API behaviour (Tests A–H), server restart persistence across `data/*.json`, TypeScript strict checking (`tsc --noEmit`), Vite + esbuild bundling (`npm run build`), and client bundle secret hygiene.
- Live Gemini extraction requests depend on a valid runtime `GEMINI_API_KEY` secret and external API availability.
- End-to-end manual browser testing in Preview covers visual layout, drag-and-drop uploads, editable review panel, drawer interactions, and navigation.
