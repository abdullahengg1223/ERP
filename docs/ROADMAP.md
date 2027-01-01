# Delivery Roadmap

## Guiding approach

Build a usable vertical slice through the system before implementing every screen. The priority is to prove shared data, real workflow transitions, calculations, authorization and auditability early.

Status at baseline commit: **planning/context only; no application code exists yet.**

## Phase 0 — Repository and application foundation

- [ ] Select and pin runtime/framework/dependency versions.
- [ ] Scaffold the web application and shared UI system.
- [ ] Add PostgreSQL connection, ORM schema and first migration.
- [ ] Add environment validation and a safe `.env.example`.
- [ ] Add lint, type-check, unit test and production build scripts.
- [ ] Add deterministic development seed data.
- [ ] Add CI checks and local run instructions.
- [ ] Add authentication, session lifecycle and permission service.
- [ ] Create initial ER diagram from the implemented schema.

**Exit gate:** a developer can clone, configure, migrate, seed, test and run the application; an authenticated user can be authorized by role.

## Phase 1 — Project and contract control (first product slice)

- [ ] Company/department and business-partner master data.
- [ ] Project create/edit/list/detail and project categories.
- [ ] Contract record and configurable contract terms.
- [ ] Variation order submission, approval/rejection and audit trail.
- [ ] Server-calculated revised contract value.
- [ ] Project-scoped permissions and audit history.

**Exit gate:** create a project and contract, approve a variation and verify the revised contract value from database records.

## Phase 2 — WBS, schedules and progress

- [ ] Hierarchical WBS CRUD and parent/child validation.
- [ ] Activities, dates, durations, relationships and milestones.
- [ ] Baseline records where supported.
- [ ] Planned and actual activity/phase progress.
- [ ] Configurable phase weights and validated weighted progress.
- [ ] Planned-vs-actual curve, variance, delayed/upcoming activities.
- [ ] Schedule reports and CSV template import/export.

**Exit gate:** a planning engineer and site engineer can update separate responsibilities and the project progress dashboard recalculates accurately.

## Phase 3 — Procurement and stores

- [ ] Material and unit master data.
- [ ] Material requisition and approval workflow.
- [ ] RFQ, quotations and supplier comparison.
- [ ] Purchase order and approval workflow.
- [ ] Goods receipt and inspection.
- [ ] Store ledger, material issue/return/adjustment and reconciliation.
- [ ] Supplier invoice/payment status.
- [ ] Procurement dashboard.

**Exit gate:** trace a requested material through purchase, receipt, stock and issue without manually editing stock balances.

## Phase 4 — Finance, billing and profitability

- [ ] Project budgets and cost categories.
- [ ] Project expenses and approval states.
- [ ] Running bills, deductions, retention and tax components.
- [ ] Bill certification, payment allocations and outstanding balance.
- [ ] Advance and retention tracking/recovery/release.
- [ ] Cost commitments vs posted actual costs.
- [ ] Project/company profitability and cash-flow measures.
- [ ] Finance and accounts permissions/reports.

**Exit gate:** bill and expense events flow into project financial summaries without double counting contract value, bills, receipts or purchase commitments.

## Phase 5 — Imports, exports and external integration

- [ ] CSV/XLSX templates, preview, validation, imports and exports.
- [ ] PDF reports from database data.
- [ ] Primavera P6 CSV baseline exchange.
- [ ] XER and/or Primavera XML import adapter, after fixture/version validation.
- [ ] Supported schedule export and round-trip tests.
- [ ] Power BI reporting views/API and connection documentation.
- [ ] Integration run history and error reports.

**Exit gate:** demonstrate real file transfer and a verified Power BI data connection path. Clearly list unsupported P6 fields/formats.

## Phase 6 — Executive readiness and deployment

- [ ] Executive/project/finance/procurement dashboards with real measures.
- [ ] Accessibility, responsive layout and user-facing error handling.
- [ ] Full RBAC/resource-scope/security regression tests.
- [ ] End-to-end workflow test covering the acceptance scenario.
- [ ] Backup and restore procedure verified on a test database.
- [ ] Production deployment configuration, logging and health checks.
- [ ] User guide, technical documentation and demo dataset.
- [ ] Final ERD, schema, version matrix and testing evidence.

**Exit gate:** reproducible deployment and complete demonstration of the integrated project lifecycle.

## First development sprint — recommended order

1. Scaffold and CI.
2. PostgreSQL/ORM and schema conventions.
3. Authentication plus permissions.
4. Company, user and project master data.
5. Contract + variation workflow and tests.
6. Seed data and first project overview.

Do not begin with decorative dashboards. The first dashboard should be powered by the project/contract records the team has already implemented.

## Definition of done for a feature

- Business rule and permissions documented.
- Server-side validation and workflow transitions implemented.
- Database constraints/migration included.
- Unit and integration tests cover calculations and invalid states.
- Audit event written for significant actions.
- UI handles loading, empty, success and error states.
- Relevant reports use actual stored data.
- Documentation and seed data updated.
