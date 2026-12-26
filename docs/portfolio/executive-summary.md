# SmartOps AI – Executive Summary

*One-page overview for hiring managers, business leaders, and non-technical reviewers.*

## Project Name
**SmartOps AI – Manufacturing Document Intelligence Proof of Concept**

## Business Problem
In manufacturing operations, customer purchase orders frequently arrive as PDF or image attachments. Manually reading, re-keying, and checking those documents is slow, repetitive, and prone to errors such as missing delivery details, wrong product codes, pricing variances, or insufficient stock. Without a structured workflow, teams also lose visibility into why an exception was accepted or who signed off on an order.

## Proposed Solution
SmartOps AI demonstrates a practical, controlled alternative: pair **generative AI** for reading documents with **rule-based business checks** for validating facts and **explicit human decision-making** for approving orders. Rather than claiming autonomous procurement, the proof of concept shows where AI adds value safely and where deterministic controls and human judgment remain essential.

## How the Process Works
1. A purchase order document (PDF or image) is uploaded, verified, and extracted by Google Gemini into structured fields.
2. A reviewer inspects the extracted data alongside the document preview, corrects or fills in any highlighted missing or uncertain values, and saves the order.
3. Deterministic business rules automatically check the saved order against a simulated product catalogue for SKU validity, stock availability, order quantity limits, price tolerances, financial arithmetic, and mandatory fields.
4. Any discrepancies become tracked exceptions that reviewers can investigate, document, and resolve.
5. An eligible order is then explicitly **Approved** or **Rejected** by a human reviewer (simulated `Demo User`), with full context recorded in an append-only audit history.

## Key Implemented Capabilities
- PDF, PNG, and JPEG upload with binary and file-signature verification.
- Structured AI extraction with explicit handling of missing and uncertain fields.
- Side-by-side editable review preserving the original extracted snapshot.
- Six deterministic business validation checks with configurable tolerances (±1% price, ±AUD 0.01 rounding).
- Exception lifecycle management (`Open`, `Under investigation`, `Resolved`, `Accepted with justification`) with preserved history.
- Server-enforced approval rules, live dashboard metrics, and a searchable audit trail.

## Human Oversight and Governance
Governance is built directly into the workflow rather than left to policy:
- Automated extraction and rule checks **never** auto-approve an order.
- Unvalidated orders, orders edited since last validation, and orders with active Critical or High exceptions are blocked from approval on the server.
- Approving with remaining Medium or Low exceptions requires a written justification; rejecting an order requires an explanation.
- Editing a purchase order after a decision automatically resets its approval status to `Pending Approval`, requires re-validation, and preserves the prior decision in history.
- All key lifecycle actions are appended to a chronological audit log without delete or edit controls in the application.

## Technology Stack (At a Glance)
React 19, Vite, TypeScript, and Tailwind CSS for the web interface; an Express backend handling server-side Google Gemini API calls (`@google/genai`) and deterministic validation logic; and local atomic JSON files for proof-of-concept persistence.

## Current Scope and Limitations
This is a **deliberately scoped proof of concept** running on synthetic/fictional data:
- Uses simulated actor `Demo User` rather than real user authentication or role-based permissions.
- Uses local JSON files rather than a production database.
- Validates against a fictional 10-SKU catalogue with static stock counts (no live ERP connection or stock reservation).
- Has a known currency consistency gap (`USD` on saved POs vs. `AUD` in catalogue pricing and tolerances) that would require resolution prior to real-world use.
- Not deployed to production and does not claim measured ROI, accuracy rates, or third-party certification.

## What This Project Demonstrates
- **Business Analysis:** Translating messy real-world procurement intake into clear states, exception severities, acceptance rules, and independent lifecycle statuses.
- **Responsible AI Design:** Constraining generative AI to structured extraction, verifying outputs, and never delegating approval authority to a language model.
- **Process Controls & Auditability:** Implementing practical human-in-the-loop gates, mandatory justifications, re-review triggers, and traceable history.
- **Honest Scoping:** Clearly distinguishing what is built and verified from what belongs on a production roadmap.

---
*For full technical detail, see the root [README](../../README.md) and the six source-verified documents inside `docs/portfolio/`.*
