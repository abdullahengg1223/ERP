# Development Guide

## Current state

This repository was empty at inspection. The initial baseline adds documentation only; application scripts, package manager, runtime, framework and database migrations are not present yet. Do not assume `npm run dev` works until the application scaffold commit adds those scripts.

## First local setup after the scaffold lands

The scaffold commit must provide an exact, tested sequence similar to:

1. Install the documented Node.js LTS version.
2. Install dependencies using the committed lockfile and the selected package manager.
3. Copy `.env.example` to a local `.env` and set local database/auth values.
4. Start PostgreSQL (Docker Compose may be supplied).
5. Run database migrations.
6. Seed development-only synthetic data.
7. Start the web server.
8. Run lint, type-check, unit/integration tests and production build.

The exact commands belong here once they exist in `package.json` and the deployment setup.

## Engineering rules

- Use TypeScript strict mode and avoid untyped escape hatches.
- Keep business logic out of UI components.
- Validate server input with schemas at every trust boundary.
- Centralize permission checks and apply resource/project scope.
- Use database transactions for multi-record business operations.
- Use decimal-safe types for money and quantities.
- Never hard-delete posted financial or inventory transactions; implement reversal/void flows.
- Add migrations for schema changes; do not rely on manually editing a shared database.
- Keep synthetic seed data clearly separated from production data.
- Add tests alongside business logic and workflow changes.
- Keep error messages useful but do not expose stack traces, secrets or raw internal query details to end users.
- Make imports previewable and repeatable; log import batch outcomes.
- Make dashboards query real business records; no production hard-coded KPI arrays.

## Git workflow

- Use short feature branches for substantial features.
- Keep commits focused and descriptive.
- Do not commit secrets, real project files, database dumps, build output, dependency directories or local environment files.
- Update the relevant docs, tests and requirement status in the same feature branch.
- Open a pull request with behavior summary, test evidence, migration notes and screenshots where useful.

## Required quality gates

The CI pipeline should run:
- formatting/lint
- TypeScript type-check
- unit tests
- database-backed integration tests
- build
- e2e smoke/workflow tests where the CI environment supports them

Before a feature is called complete, verify both allowed and forbidden role paths, plus empty/error states.

## Data handling

Only synthetic or explicitly approved data belongs in development and test environments. Uploaded schedules, bills, supplier quotations, contact data and contract documents may be commercially sensitive. Restrict access and document retention/deletion behavior.
