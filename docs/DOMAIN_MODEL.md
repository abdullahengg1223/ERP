# Domain Model Baseline

This is a conceptual relational model to guide the first database schema. It is not yet a generated ER diagram or a committed database migration. Refine cardinalities and fields during schema implementation.

## 1. Organization and identity

- **Company** — legal/business identity and system defaults.
- **Department** — organizational unit.
- **User** — login identity, status and profile.
- **Role** — named business role.
- **Permission** — action/resource capability.
- **UserRole** and **RolePermission** — many-to-many assignments.
- **Client**, **Consultant**, **Supplier**, **Contractor/Subcontractor** — business partners. Consider a shared business-partner base with typed roles, while preserving type-specific fields.

A user may hold more than one role, but every operation must be evaluated against the user's effective permissions and the target project/resource.

## 2. Projects and commercial terms

- **Project** — code/name, category, location, client, consultant, project manager, status and dates.
- **Contract** — project, contract number/date, original value, currency, start/completion dates, defects liability period, retention terms and advance terms.
- **VariationOrder** — project/contract, reference, description, amount, status, submission/approval metadata and audit history.
- **ProjectBudget** (or budget line) — approved budget by project/category/WBS/period when that policy is defined.

A project may have one primary contract in the MVP unless the actual business process requires multiple contracts. Do not assume one contract forever; keep the relationship extensible.

### Revised contract value

`revised_contract_value = original_contract_value + sum(approved_variation_amounts)`

Pending, rejected or withdrawn variation orders are excluded. Calculate on the server from persisted records; do not trust a client-provided revised amount.

## 3. WBS and scheduling

- **WbsNode** — project, parent node, code, name, discipline/category, sequence and optional weight.
- **ScheduleActivity** — project, activity ID, name, WBS node, planned/actual start/finish, duration, percent complete, status, external P6 identifier and source metadata.
- **ActivityRelationship** — predecessor, successor, relationship type and lag.
- **ScheduleBaseline** — project/baseline version, status and snapshot metadata.
- **ActivityBaseline** — activity baseline dates/duration/units for a baseline.
- **Milestone** — project/activity association, target date and achieved date.
- **ProgressUpdate** — activity or WBS target, reported date, planned/actual quantity or percent, reporter, approval/status and notes.
- **ProgressWeight** — weight assigned to a phase/WBS node, with effective dates or baseline/version if required.

Keep the hierarchy explicit using `parent_id` and enforce same-project parent/child relationships. A WBS code or path can be cached for querying, but parent-child relationships remain authoritative.

### Weighted progress

For a phase-based project where phase weights total 100%:

`planned_overall_% = Σ(phase_weight_% × phase_planned_completion_%) / 100`

`actual_overall_% = Σ(phase_weight_% × phase_actual_completion_%) / 100`

If the stored weights are proportions summing to 1, the equivalent formula is `Σ(weight × completion)`. Choose one representation and document it; never mix 0–1 and 0–100 scales.

`variance_percentage_points = actual_overall_% - planned_overall_%`

`remaining_% = 100 - actual_overall_%`

Validate weights, completion range (0–100), duplicate weight allocation and the treatment of unweighted/unstarted work. Do not double-count both parent and child progress in the same aggregation.

## 4. Procurement

- **Material** — SKU/code, description, specification and default unit.
- **UnitOfMeasure** — controlled units and conversions where needed.
- **Store/Warehouse** — location and owning project/company scope.
- **MaterialRequisition** and **RequisitionLine** — requirement, requester, project/WBS, required quantity and approval.
- **RFQ** and **RFQSupplier** — invited suppliers and due dates.
- **SupplierQuotation** and **QuotationLine** — supplier offer, quantities, rates, taxes/terms and validity.
- **PurchaseOrder** and **PurchaseOrderLine** — approved procurement commitment.
- **GoodsReceipt** and **GoodsReceiptLine** — received quantities and inspection/status.
- **InventoryTransaction** — immutable stock ledger movements (receipt, issue, return, transfer, adjustment/reversal).
- **SupplierInvoice** and **SupplierPayment** — invoice and settlement records.

### Procurement status flow

`Draft requisition → Submitted → Approved → RFQ → Quotations received → Supplier selected → PO approved/issued → Goods receipt → Store ledger → Supplier invoice → Payment`

Actual status names and approval transitions should be configurable/validated. Do not allow a receipt beyond ordered quantity without an explicit over-receipt policy and approval.

### Stock balances

`on_hand = posted receipts + posted returns + positive adjustments - posted issues - negative adjustments`

Stock is derived from posted ledger transactions (or maintained by a transactionally updated balance projection). Do not allow users to directly edit an arbitrary balance without a controlled adjustment event.

## 5. Finance and billing

- **Expense** — project, category, date, amount/currency, supplier/payee, optional WBS/procurement reference, attachments and approval/status.
- **Bill** — project, unique bill number, billing date, gross amount, deductions, retention, tax, net payable and workflow status.
- **BillCertification** — certified amount/date/actor and remarks/history.
- **Payment** — payer/payee, date, amount, reference, direction and allocation.
- **PaymentAllocation** — links a payment to one or more bills/invoices/advances.
- **AdvancePayment** — contract/project advance, paid/recovered balance and terms.
- **RetentionLedger** — retained amount, release conditions and release/payment events.
- **Receivable/Payable** — derived from certified billing/supplier invoices and allocated payments, or represented as explicitly controlled open-item records.
- **CostBudget/CostActual/CostCommitment** — distinguish planned budget, committed purchase-order exposure and actual posted costs.

Avoid storing duplicate totals as editable values. If aggregate balances are stored for performance, update them transactionally and test reconciliation against underlying rows.

### Bill calculation

Conceptually:

`net_payable = gross_amount - deductions - retention - tax_withheld`

The exact meaning/sign of tax depends on the bill's tax treatment. Model tax components explicitly (including taxes added to a bill, if applicable) rather than hard-coding one formula for every case. Certified amount, paid amount and outstanding balance are distinct.

`outstanding = certified_amount - allocated_payments`

Clamp/reconcile overpayments according to an explicit policy; do not silently discard them.

### Profitability

`profit = recognized_revenue - actual_cost`

`profit_margin_% = profit / recognized_revenue × 100` when recognized revenue is greater than zero.

Keep separate figures for contract value, billed, certified, paid/cash received, committed cost, actual cost, estimated cost-to-complete and recognized revenue. The source example uses PKR 270M revenue and PKR 185M cost to produce PKR 85M profit and 31.48% margin. The system must label which revenue basis it is showing.

## 6. Reporting and integration records

- **AuditEvent** — actor, action, resource type/id, timestamp, request/correlation ID and relevant before/after summary. Avoid storing secrets or unnecessary sensitive payloads.
- **ImportBatch** — source format, file metadata, actor, mapping, validation status and counts.
- **ImportRowError** — row, field, error and source value summary.
- **ExportJob** — actor, report/export type, filters, status, file metadata and expiry.
- **ExternalRecordMapping** — source system, external key, local record type/id and last sync metadata.
- **IntegrationRun** — adapter, start/end, status, warnings, errors and correlation ID.

## 7. ERD relationships to draw during implementation

At minimum show:

- Company 1—many Departments, Users and Projects.
- Project 1—many Contracts/Variations, WBS nodes, Activities, Budgets, Requisitions, Expenses and Bills.
- WBS node 1—many child WBS nodes and many Activities.
- Activity many-to-many relationships through ActivityRelationship.
- Requisition 1—many lines; RFQ 1—many supplier invitations/quotations; PO 1—many lines; GoodsReceipt 1—many receipt lines.
- Store/Material 1—many InventoryTransactions.
- Bill 1—many certifications and payment allocations.
- User 1—many created/approved business records and audit events.

The final ER diagram and migrations must match the implemented schema and include primary keys, foreign keys, uniqueness and check constraints.
