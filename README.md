# Integrated Engineering & Construction ERP

A real, deployable web-based ERP for an engineering and construction contractor executing **Civil, Mechanical, Electrical and combined/MEP projects**.

This repository is for **Project 1** in the supplied *Project Allocation* specification. Project 2 (the Final Year Project Management System) is out of scope.

## Product purpose

Connect the project lifecycle in one source of truth:

**Project award → contract → WBS and schedule → site progress → procurement and stores → expenses and billing → financial control → profitability and management reporting.**

The application must implement working business workflows over a relational database. A set of attractive but disconnected CRUD screens or mocked dashboard figures does not meet the brief.

## Defining capabilities

- Project and contract control, including approved variations and revised contract value.
- Hierarchical Work Breakdown Structure (WBS), schedule activities, baselines, milestones and phase-weighted planned/actual progress.
- Primavera P6 schedule data exchange with the exact supported formats documented.
- Procurement from requisition and RFQ through supplier selection, purchase order, goods receipt, stores and invoice/payment tracking.
- Material balances and traceable stock movements.
- Project billing, certified and paid amounts, expenses, receivables, costs and profitability.
- Executive, project, financial and procurement reporting, with a real data interface for Microsoft Power BI.
- Server-enforced role-based access, audit trails, validated imports/exports and secure document handling.

## Repository status

The GitHub repository was empty when this baseline was prepared. The initial commit establishes the product context, proposed architecture, domain model, security model, integrations, requirements traceability and delivery roadmap. **Application code has not been scaffolded yet.** No pre-existing code or technology choices were available to inspect.

## Start here

1. [Project context](docs/PROJECT_CONTEXT.md) — source requirements, product boundaries and acceptance workflow.
2. [Architecture](docs/ARCHITECTURE.md) — proposed stack, application shape and engineering rules.
3. [Domain model](docs/DOMAIN_MODEL.md) — business entities, relationships and calculation rules.
4. [Security and RBAC](docs/SECURITY_RBAC.md) — role capabilities and security controls.
5. [Integrations](docs/INTEGRATIONS.md) — Primavera P6, Power BI and import/export boundaries.
6. [Roadmap](docs/ROADMAP.md) — implementation sequence and MVP gates.
7. [Requirements traceability](docs/REQUIREMENTS_TRACEABILITY.md) — mapping back to the supplied specification.
8. [Development guide](docs/DEVELOPMENT.md) — repository conventions and local setup plan.

## Initial technical direction

Use a **modular monolith** with a TypeScript web application, PostgreSQL relational database, an ORM, server-side authorization and automated tests. The concrete framework and dependency versions will be pinned when the application scaffold is added; the empty repository did not contain a pre-existing stack to inherit.

## Product principles

- One source of truth: dashboards derive from persisted business records.
- Business rules live in validated server-side services, not only in the UI.
- Financial and quantity calculations use decimal-safe types.
- Approval and status transitions are explicit and auditable.
- Imported data is previewed and validated before it changes production records.
- Integrations are described honestly: supported file/API formats only, never simulated screens.
- Build a complete vertical workflow before expanding breadth.
