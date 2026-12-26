# SmartOps AI — Technical Limitations & Future Roadmap

> **Scope note:** Section 1 reflects verified limitations of the current Phases 1–4 proof of concept. Every item in Section 2 is a **future enhancement — not implemented** in this codebase.

---

## 1. Current Known Limitations

| Area | Limitation in Current PoC | Practical Impact |
|---|---|---|
| **Identity & Actor Attribution** | Single hardcoded simulated reviewer: `SIMULATED_ACTOR = 'Demo User'`. | Cannot attribute actions to real employees or enforce segregation of duties (preparer vs. approver). |
| **Authentication & RBAC** | No login, sessions, SSO, or role-based permissions. | Any user with access to the Preview URL can upload, edit, validate, resolve exceptions, and approve/reject orders. |
| **Persistence Architecture** | Local JSON files (`data/*.json`) with atomic rename writes. | Designed strictly for a single-instance PoC. Not suitable for multi-instance deployment, high concurrency, complex reporting queries, or ACID transactions. |
| **Audit Storage Immutability** | Append-only enforced at the application API layer only. | Local JSON files on disk are mutable by anyone with filesystem/container access; not cryptographic WORM storage. |
| **ERP Integration** | No connection to any ERP, procurement, or order-entry system. | Approved POs remain inside `data/saved-purchase-orders.json`; no downstream sales order is created. |
| **Live Inventory System** | Validation checks static fictional quantities in `src/data/productCatalogue.ts` (10 SKUs). | Stock levels do not reflect real warehouses, incoming receipts, or concurrent orders. |
| **Inventory Reservation / Adjustment** | `RULE_INVENTORY` is strictly read-only. | Approving a PO does **not** allocate, reserve, or deduct inventory. |
| **Production Scheduling & Capacity** | No work-order generation, BOM explosion, or machine/labour capacity checks. | Cannot assess manufacturing lead time or plant feasibility. |
| **Automated Notifications** | No email, Teams, Slack, webhook, or Power Automate triggers. | Stakeholders must manually open the app to see exceptions or pending approvals. |
| **Currency Consistency** | Saved POs default to `currency: 'USD'` (`purchaseOrderStore.ts`), while catalogue unit prices and financial tolerances evaluate in `AUD` (`productCatalogue.ts`, `businessValidationEngine.ts`). | No multi-currency handling or FX conversion exists; needs unification before real use. |
| **Dashboard Chart Data** | The Dashboard **Processing Volume** bar chart uses static demo series (`WEEKLY_VOLUME`, `MONTHLY_VOLUME`), even though approval/exception KPIs and tables are live. | Historical throughput charts do not yet dynamically aggregate `data/saved-purchase-orders.json`. |
| **Production Deployment & Ops** | Runs within Google AI Studio Build preview environment. | No production CI/CD pipeline, API rate limiting, centralized log aggregation, alerting, backup automation, or SLA monitoring. |

---

## 2. Future Enhancements (Not Implemented)

All items below are proposed future directions grouped by domain. None are present in the current codebase.

### Integration
- **ERP and procurement system integration** — bi-directional sync (e.g., SAP, NetSuite, Dynamics 365) to create draft sales orders after human approval and pull master contract terms.
- **Live inventory data** — real-time stock API/webhook queries including on-hand, allocated, and in-transit quantities.
- **Supplier and customer master data** — verified customer IDs, billing/shipping addresses, credit holds, and approved price lists instead of static fictional records.

### Manufacturing Operations
- **Production scheduling** — link validated demand to MRP/MPS runs and promised delivery dates.
- **Capacity and material availability** — validate raw-material BOM availability, tooling, and work-centre capacity before committing delivery dates.
- **Inventory replenishment and forecasting** — surface reorder alerts and safety-stock recommendations from recurring shortages.

### Document Intelligence
- **Additional document types** — extend extraction schemas beyond purchase orders to quotes, order confirmations, change orders, and credit notes.
- **Packing slip and invoice reconciliation** — three-way matching across PO, goods receipt/packing slip, and supplier invoice.
- **Improved document classification** — pre-classification step to route multi-document packets, reject non-PO attachments early, and handle multi-page tables robustly.

### Automation and Reporting
- **Power Automate notifications** — automated Teams/email alerts for new Critical/High exceptions, approval escalations, and SLA breaches.
- **Management reporting** — exception root-cause breakdowns, straight-through vs. edited extraction rates, and cycle-time dashboards built from live records (replacing static chart series).
- **SQL-based reporting and Power BI** — analytical views over structured relational tables for leadership reporting and historical trend analysis.

### Enterprise Readiness
- **Authentication and role-based access control** — SSO (OIDC/SAML), verified user identity, and distinct roles (Intake, Exception Analyst, Approver, Auditor, Admin) with segregation of duties.
- **Production database** — migration from local JSON files to a managed relational database (e.g., PostgreSQL / Cloud SQL) with migrations, indexes, ACID transactions, and automated backups.
- **Multi-user concurrency** — optimistic locking/version checks on orders and exceptions to prevent lost updates across concurrent reviewers.
- **Monitoring, logging and operational support** — structured centralized logging, error tracking, metrics, health probes, and runbooks.
- **Deployment and security hardening** — containerized production CI/CD, API rate limiting, CSRF/CORS hardening, secrets rotation, immutable external audit storage, and formal security/privacy review.
