# Architecture Baseline

## 1. Architecture decision

Start with a **modular monolith**, not microservices. The project is a single integrated business system with a small development team and interdependent project, stock and finance transactions. A modular monolith is faster to build, test and deploy while keeping domain boundaries clear. Extract a module only when an actual scaling or operational need appears.

## 2. Proposed technology baseline

The repository was empty, so there is no inherited stack. The recommended baseline is:

| Concern | Proposed choice | Reason |
|---|---|---|
| Web application | Next.js with TypeScript | One deployable web app with typed server/client boundaries |
| UI | React, Tailwind CSS, accessible component primitives | Responsive role-based portals and data-heavy screens |
| API/business layer | Server-side application services and validated route handlers | Centralized business rules and authorization |
| Database | PostgreSQL | Relational integrity, reporting queries and transactional workflows |
| ORM/migrations | Prisma ORM (or an equivalent typed migration-capable ORM) | Typed access, schema migrations and seed support |
| Validation | Zod or equivalent schema validation | Validate forms, API input and import rows |
| Charts | Recharts or equivalent | Native operational dashboards |
| Authentication | Mature server-side session/auth library | Password hashing, sessions and role identity |
| Tests | Unit/integration tests plus Playwright end-to-end tests | Verify formulas, authorization and real workflows |
| Import/export | Dedicated CSV/XLSX/PDF adapters | Actual data transfer, not placeholder controls |

Pin exact dependency and runtime versions in the application scaffold and lockfile. Do not write “latest” in deployment documentation; record the exact versions actually installed and tested.

## 3. High-level shape

```text
Browser (role-specific portals)
        |
Next.js UI / route handlers
        |
Authentication + server-side RBAC
        |
Domain application services
  |       |        |        |
Projects Schedule Procurement Finance
  |       |        |        |
        PostgreSQL
        |
Reporting views / read-only API
        |                 |
    Power BI         CSV/XLSX/PDF
        |
P6 file adapters (XER/XML/CSV) ↔ Schedule domain
```

The browser must never connect directly to PostgreSQL. All write operations pass through authenticated, authorized and validated server-side application services.

## 4. Domain modules

Organize code by business capability rather than one giant shared folder:

- `identity`: users, sessions, roles, permissions and account administration.
- `organization`: company profile, departments and business partners.
- `projects`: project master data, project categories and project lifecycle.
- `contracts`: contract terms, approved variations, advance and retention rules.
- `wbs`: hierarchical work packages and phase weights.
- `schedule`: activities, relationships, dates, baselines, milestones, progress and P6 adapters.
- `procurement`: requisitions, RFQs, quotations, supplier comparison, purchase orders and approvals.
- `inventory`: stores, goods receipts, material issues/returns/adjustments and stock ledger.
- `finance`: expense records, budgets, bills, certification, payments, receivables/payables and profitability.
- `reporting`: KPI queries, dashboards, export jobs and reporting views.
- `integrations`: P6 file exchange, Power BI data access and import/export job tracking.
- `audit`: immutable business event history.

Modules may share common IDs and read services, but should not write each other's tables ad hoc. Cross-module operations should use explicit application services and database transactions.

## 5. Suggested source layout

```text
src/
  app/                    # routes, layouts, route handlers
  components/              # shared UI primitives
  features/
    identity/
    organization/
    projects/
    contracts/
    wbs/
    schedule/
    procurement/
    inventory/
    finance/
    reporting/
    integrations/
    audit/
  lib/
    auth/
    db/
    validation/
    permissions/
    files/
    errors/
prisma/
  schema.prisma
  migrations/
  seed.ts
tests/
  unit/
  integration/
  e2e/
docs/
```

Keep route components relatively thin. Domain calculations, workflow validation and access checks belong in tested server-side services.

## 6. Data and consistency rules

- Use PostgreSQL foreign keys, unique constraints, check constraints and transactions wherever appropriate.
- Use UUIDs or another stable non-guessable identifier for application records.
- Store currency amounts as fixed-precision decimal/numeric values, not binary floating point.
- Store quantity/rate values with suitable decimal precision and a unit of measure.
- Keep currency code explicit on money records. PKR is a reasonable development seed default, not a universal hard-coded assumption.
- Store timestamps in UTC; display in the configured company/user timezone.
- Record who created/updated/approved a business record and when.
- Do not hard-delete posted financial, purchase, receipt or stock records. Use controlled reversal/void workflows with audit history.
- Keep original imported values and external identifiers where traceability is needed.
- Use database transactions for goods receipt/stock posting, issue posting, bill certification, payments and approvals.

## 7. Application service patterns

Each important workflow should have explicit commands, for example:

- `createProject`, `updateContractTerms`, `approveVariation`
- `createWbsNode`, `importSchedule`, `recordActivityProgress`
- `submitRequisition`, `approvePurchaseOrder`, `postGoodsReceipt`
- `issueMaterial`, `recordExpense`, `submitBill`, `certifyBill`, `recordPayment`

A command should:
1. Authenticate the actor.
2. Authorize the specific action against the target resource.
3. Validate input and current workflow state.
4. Perform related writes in a transaction.
5. Write an audit event.
6. Return a typed result suitable for the UI/API.

Never rely on a hidden button or client-side route guard as the access-control boundary.

## 8. Reporting design

Use a clear split between transactional records and reporting projections:

- Transactional tables are the source of truth.
- Server-side queries or database views calculate KPIs.
- Dashboard filters (company/project/date/status) must be reflected consistently.
- Define the meaning and calculation basis of every financial KPI.
- Use read-only credentials or restricted endpoints for external BI access.
- Avoid duplicated manual KPI values and hard-coded sample chart arrays in production screens.

## 9. File and import pipeline

For CSV/XLSX/P6 files:
1. Validate file type, size and encoding.
2. Parse into a staging representation.
3. Display a preview and mapping summary.
4. Validate required fields, references and duplicates.
5. Present row-level errors before commit.
6. Commit valid data transactionally, with an import batch ID.
7. Preserve a result report and audit event.

An import must be re-runnable safely or detect duplicate external identifiers; it must not silently create duplicate projects/activities.

## 10. Environments and deployment

Target environments: local development, test/CI and production. Use environment variables for credentials; commit only a documented `.env.example` with placeholder values. Include database migrations, deterministic development seed data, health checks, logs, backup/restore instructions and a deployable production build.

Do not commit secrets, real client data, database dumps or uploaded commercial documents.
