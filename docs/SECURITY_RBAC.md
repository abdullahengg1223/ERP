# Security and Role-Based Access Control

## 1. Security boundary

Authorization is enforced on the server for every read and write. Hiding a menu item, disabling a button or checking a role only in React is not security. Direct API calls, guessed identifiers and URL changes must not expose unauthorized records or actions.

Use deny-by-default permissions. A user gets only the minimum permissions required for assigned responsibilities and project scope.

## 2. Initial role capability matrix

This is a starter policy derived from the role descriptions in the source document. Exact approval limits and visibility boundaries require business confirmation.

| Capability | System Admin | Managing Director | Project Manager | Planning Engineer | Site Engineer | Procurement Officer | Store Officer | Finance Officer | Accounts Officer | HR/Admin |
|---|---|---|---|---|---|---|---|---|---|---|
| System/user configuration | Full | View | — | — | — | — | — | — | — | Limited user/admin tasks |
| Company-wide overview | Full | View | Assigned/managed scope | Assigned scope | Assigned scope | Procurement scope | Store scope | Finance scope | Accounts scope | Admin scope |
| Create/manage projects | Full | Approve/view | Assigned projects | — | — | — | — | — | — | — |
| Contract/variation records | Full | View/approve per policy | Create/view in scope | View relevant schedule data | View assigned scope | View needed values | — | Financial view | Financial view | — |
| WBS and schedule | Full | View | Coordinate | Create/update | View/update site progress only | View needed scope | View needed scope | View reporting | View reporting | — |
| Activity progress | Full | View | Review | Update/monitor | Submit/update assigned work | — | — | View | View | — |
| Procurement requisition/RFQ/PO | Full | Approve per policy | Request/approve per policy | Request | Request | Manage workflow | Receive/view | Budget/financial review | Payable records | — |
| Inventory transactions | Full | View | View assigned project | View | Request issue | View purchase/receipt | Post receipt/issue/adjustment | Cost view | Cost view | — |
| Expenses and bills | Full | View/approve per policy | Submit/review in scope | — | Submit supporting site expense | Supplier invoice handoff | — | Manage | Verify/post payment records | — |
| Company/project profitability | Full | View | Project scope | Progress/cost view | Own work scope | Procurement cost scope | Stock cost scope | Manage finance | Accounts view | — |
| Reports/exports | Full | Executive reports | Project reports | Schedule reports | Site reports | Procurement reports | Inventory reports | Financial reports | Accounts reports | Admin reports |
| Audit logs | Full | Read relevant | Project-scope read | Relevant read | Own/relevant read | Procurement events | Store events | Financial events | Accounts events | Admin events |

**Client/Consultant portal:** optional and deferred. If added, external users must be restricted to explicitly shared projects, documents and approved reports.

## 3. Permission model

Use permissions such as:

- `projects.read`, `projects.create`, `projects.update`, `projects.archive`
- `contracts.read`, `contracts.manage`, `variations.submit`, `variations.approve`
- `schedule.read`, `schedule.manage`, `progress.submit`, `progress.approve`
- `procurement.requisition.create`, `procurement.approve`, `purchase_orders.issue`
- `inventory.receipt.post`, `inventory.issue.post`, `inventory.adjust`
- `finance.expense.manage`, `billing.submit`, `billing.certify`, `payments.record`
- `reports.executive.read`, `reports.project.read`, `reports.finance.read`
- `users.manage`, `roles.manage`, `audit.read`, `imports.run`, `exports.run`

Combine role permission with resource scope (company-wide, department, assigned project, assigned store or own records). Avoid broad “admin” checks scattered throughout the code; define one shared authorization service.

## 4. Authentication/session controls

- Use a mature authentication library and secure password hashing (Argon2id or a vetted equivalent).
- Use secure, HttpOnly, SameSite cookies; enable Secure in production.
- Protect state-changing requests against CSRF according to the chosen framework/auth pattern.
- Rate-limit login and sensitive authentication endpoints.
- Support logout/session invalidation and secure password reset.
- Do not log passwords, tokens, session IDs or secrets.
- Require re-authentication or stronger verification for especially sensitive administrative actions if appropriate.

## 5. Input, file and application security

- Validate all input on the server, including identifiers, numeric precision, status transitions and uploaded files.
- Use parameterized ORM/database access; never build SQL from untrusted strings.
- Escape/encode output and avoid rendering untrusted HTML.
- Restrict uploads by size, allowed file type, content signature where feasible, generated storage name and access policy.
- Store uploaded documents outside public web roots; authorize every download.
- Apply least privilege to database and integration credentials.
- Configure security headers, HTTPS, error handling and dependency updates.
- Use environment secrets, not source-controlled credentials.

## 6. Audit trail

Record security- and business-significant events, including user/role changes, project/contract edits, variation decisions, schedule/progress updates, procurement approvals, goods receipts/issues/adjustments, bill certification, payment posting, imports/exports and administrative actions.

An audit event should capture actor, action, target record, UTC timestamp, result and useful before/after metadata. Treat the audit log as append-only for normal application users. Do not place passwords, access tokens or unnecessary personal/file contents into audit records.

## 7. Mandatory authorization tests

Tests must prove that:
- An unauthenticated request cannot access protected application data.
- A Site Engineer cannot call Finance Officer endpoints merely by editing a URL.
- A Procurement Officer cannot post stock issues unless explicitly permitted.
- A Finance Officer cannot change schedule activity completion without permission.
- A project-scoped user cannot read another project's records by substituting its ID.
- External users (if enabled) can read only assigned/shared projects.
- A user cannot approve their own transaction if a separation-of-duties rule is configured.
- Revoked permissions take effect for subsequent requests/sessions as designed.

These tests are part of the acceptance gate, not optional polish.
