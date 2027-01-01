# Project 1 — Product Context

## 1. Source of truth

This document distils **Project 1 only** from the supplied *Project Allocation.docx*, pages 1–17 and the common requirements on pages 29–35. The selected project is:

> Integrated ERP, Project Management, Financial Management and Business Intelligence System for Electrical, Mechanical & Civil Works.

Project 2, the university FYP lifecycle system, is explicitly excluded.

The screenshots on pages 2–6 are visual examples of project-control, Gantt/schedule, financial and management dashboards. They communicate the intended information density and reporting style; they do not establish an existing system, data model, framework or pixel-perfect UI requirement.

## 2. Problem and product outcome

An engineering/construction contractor needs to manage a project from award to execution and commercial close-out. Project data currently tends to be separated across schedules, site updates, purchase records, stores, bills and spreadsheets. The ERP should connect these records so management can answer:

- What work was contracted, and what is the current approved contract value?
- What was planned, what has actually been completed, and what is delayed?
- Which materials were requested, ordered, received, issued and left in stock?
- How much has been billed, certified, paid and left outstanding?
- What has been spent, what cost is committed, and what is the current project/company profitability?
- Which projects, activities, suppliers, costs or receivables need management attention?

## 3. Product boundaries

### In scope

1. User, role and permission management.
2. Company, departments, clients, consultants, contractors/subcontractors and projects.
3. Contract records, retention, advance payments, variation orders and revised value.
4. Hierarchical WBS for Civil, Mechanical, Electrical and project-specific work.
5. Phase-wise and activity-wise progress with planned/actual/weighted calculations.
6. Schedule management, milestones, delayed/upcoming/critical activities and planned-vs-actual curves.
7. Primavera P6 schedule data import/export through documented supported formats.
8. Procurement workflow: requisitions, RFQs, quotations, supplier selection, purchase orders, goods receipts, invoices and payment status.
9. Material/store balances and movements.
10. Financial records: bills, payments, expenses, receivables/payables, project costs and profitability.
11. Executive, project, finance and procurement dashboards.
12. Excel/CSV import and Excel/CSV/PDF export based on actual data.
13. A data interface suitable for Microsoft Power BI.
14. Authentication, server-side RBAC, validation, audit logs, backup/restore and deployability.

### Not specified as a full module

The document lists HR/Admin as a role but does not define payroll or a full HR information system. It also does not prescribe a complete double-entry general ledger. Do not silently expand the MVP into payroll or a full accounting package. These can be proposed as later extensions.

A Client/Consultant external portal is optional in the source specification and should be deferred until internal workflows are stable.

## 4. User roles

The source lists these roles:

- System Administrator
- Managing Director
- Project Manager
- Planning Engineer
- Site Engineer
- Procurement Officer
- Store Officer
- Finance Officer
- Accounts Officer
- HR/Admin
- Client/Consultant (optional external portal)

The role names are starting points, not a substitute for a permission matrix. Permission checks must be enforced on every protected server action/API and every data query.

## 5. Functional modules and expected behaviour

### 5.1 Company and project master data

Maintain company details, departments, business partners, project locations, contract identifiers and dates, project manager, status, contract amount and project type/category.

Project categories from the source include Civil, Mechanical, Electrical, Combined/MEP, Water Treatment, Infrastructure, Industrial and Building Works.

### 5.2 Contract management

A project contract records its original amount, contract number/date, project start and completion dates, defects liability period, client, consultant, retention percentage and advance payment.

Variation orders must have status and approval history. Revised contract value is calculated from the original amount plus **approved** variations. Pending or rejected variations must not silently change the approved value.

Source example: PKR 250 million original contract + PKR 35 million variation = PKR 285 million revised contract value.

### 5.3 Work Breakdown Structure and schedule

WBS is hierarchical. The source example groups work into Civil, Mechanical and Electrical branches, each with lower-level work packages.

Schedule activities need stable activity IDs, names, WBS assignment, planned/actual dates, duration, percentage complete, relationships and baseline information where available. Support milestones and identify delayed, upcoming and critical activities.

### 5.4 Progress management

Track planned work, completed work, remaining work, planned percentage, actual percentage, phase weights and overall project completion.

The source formula is:

`Overall progress = Σ(weight × completion)`

Store weights and progress values on a 0–100 percentage basis. Validate the phase/weight set; when weights are intended to total 100%, enforce or clearly normalize that rule. Compute planned and actual weighted progress independently. Variance is actual minus planned, in percentage points.

Source example: Civil 30% weight / 80% complete; Mechanical 40% / 55%; Electrical 20% / 35%; Testing 10% / 10%.

### 5.5 Procurement and materials

Implement the business sequence:

**Material requirement → purchase requisition → RFQ → quotations → supplier selection → purchase order → goods receipt → store entry → supplier invoice → payment.**

Track material specification, unit, required/purchased/received/issued/remaining quantities, rate, total cost and supplier. Stock must change through traceable transactions (receipt, issue, return and adjustment), not by overwriting a displayed balance.

Source example: SS Plate 10 mm; required 25 tons, purchased 20, received 18, issued 12.

### 5.6 Financial and billing management

Revenue-related records include contract value, approved variations, running bills, interim payments, advance, retention and receivables.

Expense categories include materials, labour, machinery, transport, subcontractors, site expenses, administration and other expenses.

A bill tracks bill number/date, gross amount, deductions, retention, tax, net payable, certified amount, paid amount and outstanding amount. The reporting chain is:

**Contract → Billed → Certified → Paid → Outstanding.**

Do not conflate a contract value, submitted bill, certified bill and cash receipt. They are separate measures and states.

### 5.7 Profitability

The source expects total revenue, total cost, gross/estimated profit and profit margin at both project and company level.

Source example: PKR 270M revenue less PKR 185M cost = PKR 85M profit; margin = 85 / 270 = 31.48%.

The precise recognition basis (contract value, earned revenue, certified billing or cash received) must be explicitly identified per metric. Do not sum contract value, bills and payments together as if each were independent revenue.

### 5.8 Dashboards and reporting

Required dashboards:

- **Executive:** number of projects, total contract value, billing, expenditure, profit, average completion and delayed projects.
- **Project:** planned vs actual progress, cost vs budget, procurement, billing, outstanding and profitability.
- **Financial:** revenue, costs, profit, cash flow, receivables and payables.
- **Procurement:** material purchased, supplier spending, pending purchases and material consumption.

All displayed KPIs and charts must be calculated from actual database data, with clear filters and date/project scope.

## 6. External system requirements

### Primavera P6

The source explicitly rejects a fake Primavera-looking screen. Investigate real schedule exchange. The proposed flow is:

**P6 → XER/XML/CSV file → validated import/mapping → ERP schedule database → ERP changes/export file → P6.**

At minimum, schedule import should account for activity ID/name, WBS, planned and actual dates, duration, completion, relationships and baseline data where supported. Record the exact import/export formats, fields, limitations and test evidence.

### Microsoft Power BI

Provide an actual reporting interface, such as curated read-only database views or authenticated reporting endpoints, so Power BI can consume the same data as the ERP. Document refresh, authentication and deployment assumptions. A chart that merely resembles Power BI is not an integration.

## 7. Common quality requirements

The source requires a functional, deployable web application; relational database design; ER diagram/schema, primary/foreign keys, constraints, relationships, sample data and backup/restore procedure; secure login and password hashing; RBAC; session management; input and upload validation; audit logging; basic web vulnerability protection; reports generated from database data; CSV/Excel import and CSV/Excel/PDF export; version and environment documentation; and evidence of development/testing.

The source also expects a Git repository, commit history, design iterations, requirements versions, meeting records, screenshots, testing evidence and change logs.

## 8. End-to-end MVP acceptance scenario

The first complete demonstration should prove that connected modules work:

1. An administrator creates accounts and assigns roles.
2. A project manager creates a project and contract, records an approved variation, and sees the revised contract value recalculate.
3. A planning engineer defines WBS phases, schedule activities, dates, relationships and weights.
4. A site engineer records actual progress against a valid activity/phase.
5. The system recalculates planned progress, actual weighted progress, variance and remaining work.
6. A procurement officer raises a requisition, compares supplier quotations and issues a purchase order.
7. A store officer records a goods receipt and material issue; stock balances reconcile.
8. Finance/accounts record project expenses, bills, certification and payments.
9. Project and executive dashboards reflect those same records, including outstanding amounts and profitability.
10. An authorized user imports/exports real data; an unauthorized user is blocked even when calling an endpoint or changing a URL directly.
11. Important changes appear in the audit trail.

A workflow is not accepted merely because the UI allows a user to click through it. State transitions, calculations, persistence, authorization and audit evidence must all be verified.

## 9. Non-functional principles

- Relational integrity and transactional updates for commercial/stock workflows.
- Server-side authorization and input validation.
- Decimal-safe money and quantity arithmetic.
- Traceability for approvals, imports, billing and stock movements.
- Useful validation errors and import error reports.
- Responsive, role-appropriate portals and dashboards.
- Reproducible setup, migration, seed, test, backup and deployment procedures.

## 10. Explicitly unresolved business decisions

These must be configurable or recorded as decisions rather than guessed in code:

- Approval limits and approval chains for variations, requisitions, purchase orders, goods receipts, bills and payments.
- Tax and withholding rules, deduction types and retention release rules.
- Project budget structure and committed-cost vs actual-cost policy.
- Whether progress is updated at activity, WBS package, phase or multiple levels, and who certifies it.
- Critical-path definition and which scheduling fields will round-trip through P6.
- Power BI deployment/refresh mode and credentials.
- File storage/retention policy, company timezone and multi-company needs.

Use sensible defaults for development seed data, but keep policy values configurable.
