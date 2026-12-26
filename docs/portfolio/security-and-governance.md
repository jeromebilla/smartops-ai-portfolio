# SmartOps AI — Security, Privacy & Governance

> **Important Notice:** SmartOps AI is a **proof of concept using fictional/synthetic data only**. It is **not** production-ready, has **not** undergone formal security or regulatory certification, and must **not** be fed real customer purchase orders, personally identifiable information (PII), or live commercial contracts without comprehensive security, privacy, vendor, and legal reviews.

---

## 1. Controls Actually Implemented

The following safeguards are verified in the repository source code:

| Control Area | Implemented Mechanism | Source Reference |
|---|---|---|
| **Server-side AI integration** | All Gemini API calls execute exclusively on the Express backend (`@google/genai`). No Gemini SDK imports exist in client code or `dist/`. | `server.ts`, `src/services/extractionContract.ts` |
| **API key protection** | `process.env.GEMINI_API_KEY` is read strictly on the server; missing/placeholder values return `503 MISSING_API_KEY`. The key is never returned in API responses or exposed to the browser. | `server.ts` (`getGeminiClient`) |
| **Zero-retention AI request flag** | Calls to `ai.interactions.create()` set `store: false`. | `server.ts` (`runGeminiExtractionWithRetry`) |
| **MIME type allowlist** | Accepts only `application/pdf`, `image/png`, and `image/jpeg`. | `DocumentProcessingView.tsx`, `server.ts` (`ALLOWED_MIME_TYPES`) |
| **File signature (magic-byte) validation** | Server verifies actual buffer headers (`%PDF-`, PNG 8-byte signature, JPEG `FF D8 FF`) before sending data to Gemini. | `server.ts` (`hasValidMagicBytes`) |
| **Upload size limits** | Client and server enforce a **10 MB** binary file limit (`413 DOCUMENT_TOO_LARGE`); Express JSON body limit is `16mb` for base64 overhead. Filename length capped at 260 characters. | `DocumentProcessingView.tsx`, `server.ts` |
| **Binary handling & log hygiene** | Client verifies readability via `File.arrayBuffer()` without storing contents in `localStorage`. Server logs operational metadata only (MIME type, size, line count, duration, status) — never base64 strings, document text, API keys, or stack secrets. | `DocumentProcessingView.tsx`, `server.ts` |
| **Safe error responses** | Upstream Gemini failures map to sanitized user-facing messages (`extractSafeErrorMessage`). `x-powered-by` header is disabled. | `server.ts` |
| **Input & schema validation** | Both server and client normalize/validate Gemini output (`validateAndNormalizeExtraction`). Save/edit/exception/approval routes validate field types, enums, and length limits (notes/justifications capped at 2,000 chars). | `src/utils/extractionValidator.ts`, `server.ts`, `src/server/*` |
| **AI vs. deterministic separation** | Gemini performs extraction only. All business validation (SKU, inventory, MOQ, price tolerance, math) uses pure deterministic code with zero LLM calls. | `src/server/businessValidationEngine.ts` |
| **Server-side approval enforcement** | `POST /api/purchase-orders/:id/approval` authoritatively re-evaluates eligibility on the server regardless of UI button state. Blocks unsaved POs, unvalidated/edited POs, and active Critical/High exceptions. | `server.ts`, `src/server/approvalAndAuditStore.ts` |
| **Justification & explanation controls** | Rejections require an explanation (`400 EXPLANATION_REQUIRED`). Approving with active Medium/Low exceptions requires justification (`400 JUSTIFICATION_REQUIRED`). Resolving/accepting exceptions requires an explanation (`400 RESOLUTION_REQUIRED`). | `src/server/approvalAndAuditStore.ts`, `src/server/validationStore.ts` |
| **Duplicate decision prevention** | Repeating the same decision without an intervening business edit returns `409 DUPLICATE_DECISION`. Duplicate PO saves return `409 DUPLICATE_ORDER`. | `src/server/approvalAndAuditStore.ts`, `src/server/purchaseOrderStore.ts` |
| **Material edit reset & historical retention** | Business content edits (via SHA-256 hash diff) reset `Approved`/`Rejected` back to `Pending Approval`, require fresh validation, preserve prior decisions, and supersede old exceptions instead of deleting them. | `src/server/purchaseOrderStore.ts`, `src/server/validationStore.ts` |
| **Append-only audit & decision stores** | No update or delete endpoints exist for `data/audit-events.json` or `data/approval-decisions.json`. Client audit logging (`POST /api/audit-events/client`) allowlists only `PO_UPLOADED` and `EXTRACTION_EDITED` and forces `actor = 'Demo User'` server-side. | `server.ts`, `src/server/approvalAndAuditStore.ts` |

---

## 2. Explicit Non-Claims (Not Implemented in This PoC)

To avoid overstating maturity, SmartOps AI explicitly does **not** provide:
- Real user authentication, SSO, MFA, or session management (actor attribution is always simulated **`Demo User`**).
- Role-based access control (RBAC) or segregation-of-duties enforcement (e.g., preventing the same user from editing and approving an order).
- Multi-user identity verification or cryptographic signing of audit entries.
- Regulatory compliance certifications (e.g., SOC 2, ISO 27001, GDPR, HIPAA, SOX).
- Enterprise security certification, penetration testing, WAF, or rate limiting on API endpoints.
- Tamper-proof WORM / external immutable log storage (files on local disk can be edited by anyone with OS/container filesystem access).
- Encrypted-at-rest database storage or customer data retention/erasure workflows.

---

## 3. Data Privacy & Synthetic Data Policy

- All built-in sample documents (`src/data/mockData.ts`), demo purchase orders, product catalogue SKUs (`src/data/productCatalogue.ts`), and verification records are **synthetic/fictional**.
- External AI processing sends uploaded document bytes from the Express server to the Google Gemini API (`ai.interactions.create`, `store: false`). Any future use with real customer documents requires formal evaluation of vendor data-processing terms, regional data residency, retention policies, and customer consent.
- Note on client-side CSV export: `DashboardView.tsx` includes a client-side CSV export of visible PO summary rows (fictional demo data in this PoC).

---

## 4. Requirements Before Production Use

Before introducing real manufacturing purchase orders, the organisation would need to implement:
1. Identity provider integration (OIDC/SAML SSO), verified user attribution, and RBAC (separating Intake Clerk, Exception Analyst, and Approver roles).
2. Rate limiting, CSRF protection, strict CORS configuration, and automated security scanning on all API routes.
3. Migration from local JSON files to a managed database with encryption at rest, point-in-time recovery, and immutable cloud audit logging.
4. Formal privacy impact assessment, vendor agreement review for AI document processing, and documented incident response/monitoring procedures.
5. Currency handling controls and live master-data governance (removing hardcoded fictional SKUs and demo records).
