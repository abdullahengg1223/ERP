# Project 1 Requirements Traceability

The page references below refer to the supplied *Project Allocation.docx*. Project 2 requirements are intentionally excluded.

| Source location | Requirement | Planned module / evidence |
|---|---|---|
| pp. 1, 2–6 | Project title, objective and dashboard/schedule visual examples | Product context; role-based operational dashboards |
| p. 7 | User/role management and example permissions | Identity, RBAC matrix and authorization tests |
| p. 8 | Company, departments, clients, consultants, contractors, projects and categories | Organization and project master data |
| pp. 8–9 | Contract details, retention, advance, variations and revised value | Contracts; approved variation calculation test |
| pp. 9–10 | Hierarchical WBS and phase-wise planned/actual weighted progress | WBS, schedule, progress engine and formula tests |
| p. 11 | Primavera P6 data import/export fields and documentation | P6 adapters, mapping records, fixtures and round-trip tests |
| p. 12 | Schedule KPIs, delays, milestones and planned-vs-actual curve | Schedule dashboard and reports |
| p. 13 | Requisition-to-payment procurement workflow | Procurement state machine and end-to-end tests |
| p. 14 | Material specifications, quantities, rates and stock quantities | Material master and inventory transaction ledger |
| pp. 14–15 | Revenue, expense categories, profit and margin | Finance services and project/company profitability |
| p. 16 | Bill gross/deductions/retention/tax/net/certified/paid/outstanding | Billing, certification, payment allocation and aging |
| pp. 16–17 | Executive, project, financial and procurement dashboards; Power BI | Reporting module, read-only BI layer and connection guide |
| p. 17 | Excel/CSV import and Excel/CSV/PDF export | Import/export jobs with real data and validation |
| pp. 29–31 | RBAC, real workflows, database/ERD and web portals, authentication/security, audit trail | Schema, portal routes, auth, security suite and audit module |
| p. 32 | Database-generated reports, import/export, version/environment documentation | Reporting and development/deployment documentation |
| pp. 33–34 | AI responsibility, provenance, Git history, testing evidence and technical defensibility | Commit discipline, tests, decision log and viva-ready documentation |
| p. 35 | ERP + Primavera + Power BI + progress + financial/profitability integration | Cross-module acceptance scenario |

## Release traceability status

All rows are **planned, not implemented**, at the initial context commit. Update this document when a requirement is implemented and tested; never mark a requirement complete solely because a route or visual component exists.

Suggested status values: `Not started`, `In progress`, `Implemented`, `Verified`, `Deferred`, `Blocked`.

A requirement is `Verified` only when the relevant workflow/calculation/security behavior has automated or reproducible manual test evidence.
