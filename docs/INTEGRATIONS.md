# External Integrations and Data Exchange

## 1. Integration principle

The system must demonstrate real data movement and document exactly what it supports. A mock Primavera screen, hard-coded dashboard or decorative Import/Export button is not an integration.

Design adapters around stable internal domain services so external file formats do not leak throughout the application.

## 2. Primavera P6

### Intended flow

`Primavera P6 → XER/XML/CSV → staging + validation → schedule domain → ERP reporting`

And, where supported:

`ERP schedule data → export adapter → XER/XML/CSV → Primavera P6`

### Import fields in the source specification

- Activity ID and activity name
- WBS
- Planned start and planned finish
- Actual start and actual finish
- Duration
- Percentage complete
- Activity relationships
- Baseline information where feasible

### Implementation approach

1. Start with a documented CSV template to establish field mappings and validation.
2. Implement a format-specific P6 adapter (XER and/or Primavera XML) after confirming representative files and target P6 version.
3. Map external project, WBS and activity IDs to internal records and persist mappings for repeat imports.
4. Stage imports and show preview, warnings, errors and conflict handling before applying changes.
5. Detect duplicate IDs, invalid WBS references, invalid dates, broken relationships and unsupported activity fields.
6. Preserve source format/version, import batch, actor, timestamp and row-level result.
7. Export only fields the adapter can generate reliably. Re-import exported data in a test fixture to verify round-trip behaviour.

### Honest capability statement

Do not claim live P6 API synchronization unless the team has an available supported P6 API, credentials, network access and a tested environment. File-based exchange is a valid integration path when its formats and limitations are documented. The precise XER/XML support remains an implementation decision and test obligation.

### P6 test fixtures

Keep anonymized/synthetic XER, XML and CSV fixtures in a test-only directory when licensing and file redistribution permit. Include expected mappings and parser tests. Do not commit client schedules or confidential project data.

## 3. Microsoft Power BI

### Intended reporting data

- Executive KPIs: project count, contract value, billing, expenditure, profit, average completion and delayed projects.
- Project KPIs: planned/actual progress, budget/cost, procurement, billing, outstanding and profitability.
- Financial KPIs: revenue, cost, profit, cash flow, receivables and payables.
- Procurement KPIs: purchased materials, supplier spend, pending purchases and consumption.

### Recommended integration boundary

Expose a stable **read-only reporting layer** from PostgreSQL views and/or authenticated reporting endpoints. Define field names, measures, filters, data freshness and access scope. Power BI should consume the same business records as the ERP dashboard.

Document:
- Connection method (database gateway, API or approved export).
- Authentication and least-privilege read access.
- Refresh strategy and expected latency.
- Row-level security/data-scope expectations.
- Deployment assumptions (Power BI Desktop/Service and organizational licensing).

### Honest capability statement

The ERP can provide Power BI-ready data and documented connection instructions. A real Power BI report, refresh or embedded experience must be tested in an environment with the required Microsoft account, licensing, gateway and credentials. Do not describe static in-app charts as Power BI integration.

## 4. CSV and Excel

Support real CSV and XLSX imports/exports for agreed entities. Every import should provide:
- Template/header documentation.
- File size/type validation.
- Preview and column mapping.
- Row-level validation and error download.
- Duplicate/external ID strategy.
- Transactional application of valid data.
- Import batch/audit record.

Every export should apply server-side authorization and the user's selected filter scope. Prevent spreadsheet formula injection in CSV/XLSX exports by safely encoding cells that begin with formula-triggering characters.

## 5. PDF and printable reports

Generate reports on the server from current persisted records and a documented filter/snapshot timestamp. Include project/period, currency, report generation time and appropriate confidentiality markings. Never export placeholder or hard-coded values.

## 6. Integration observability

For each run, preserve integration type, user/service actor, start/end time, status, input file hash/metadata, created/updated/skipped counts, errors and warnings. Do not retain uploaded files indefinitely by default; follow a documented retention policy.
