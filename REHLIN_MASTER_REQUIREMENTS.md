# REHLIN Business Management System --- Master Requirements

**Purpose:** Single requirements baseline for development, testing and
eventual DigitalOcean migration. This document specifies what must be
built; it does not claim these features are already implemented.

## 1. Product goal

One secure, mobile-friendly application and URL for REHLIN, usable on
iPhone and desktop by the owner/admin and authorised staff, backed by
one central PostgreSQL database.

## 2. Architecture and portability

-   PostgreSQL database; portable backend/API containing business rules.
-   Supabase may be used during development, but avoid unnecessary
    Supabase-only dependencies.
-   Final target: self-managed Ubuntu + PostgreSQL on DigitalOcean.
-   Use versioned database migrations; separate development, test and
    production environments.
-   Keep secrets out of GitHub; use environment variables/secret
    management.
-   Back up database and uploaded documents separately.
-   Target rolling 15-day point-in-time recovery using tested PostgreSQL
    base backups and WAL archiving; monthly archives for 12 months and
    yearly archives for 5 years. Test restores regularly.
-   Do not migrate to production hosting until acceptance and restore
    tests pass.

## 3. Staff accounts, roles and permissions

### Individual staff logins

-   Each staff member has an individual username and password; no shared
    staff password.
-   Staff do not need personal email addresses.
-   Admin creates, edits, deactivates/reactivates accounts and securely
    resets passwords.
-   Passwords must be securely hashed, never stored in plaintext.
-   Use secure persistent sessions, expiry and logout.
-   Record who created/changed important records and when.

### Permission levels, assigned by admin per module/page

1.  **No Access:** Hide navigation and reject requests at the
    backend/database layer.
2.  **View Only:** Read, but cannot add/edit/delete.
3.  **Add Only:** Create records, but cannot edit/delete existing
    records.
4.  **Full Access:** View/add/edit/delete, subject to audit logging and
    protected-operation rules.

Admin has full access and alone manages staff and permissions. Staff
cannot change their own or other users' permissions. Financial pages and
data must be hidden from unauthorised staff and blocked server-side. UI
hiding alone is not security; enforce every permission in backend/API
and appropriate database policies.

**Attendance-app precedent:** The previous attendance app used a shared
`APP_PASSWORD` and in-memory session map. Reuse only the simple staff
experience, not that shared-password implementation. The new system
requires individual accounts, secure password hashing, persistent
sessions and server-side RBAC.

## 4. Modules

Dashboard; production; fabric/inventory; job orders/stages; QC; finished
goods; suppliers/vendors; vendor invoices/costing; finance/accounting;
reports/P&L; Shopify; orders/customers; couriers; WhatsApp
inbox/automation; reviews; staff/permissions; settings/audit logs.

## 5. Production and fabric

-   Supplier challans with multiple fabric lines, supplier, challan
    number/date, fabric/type, colour/print, meters/yards, quantity, rate
    and value.
-   Fabric warehouse ledger with dated receipts, issues, returns,
    leftovers and wastage.
-   Optional direct issue from receipt to vendor and article/job.
-   Article-wise job orders and stage tracking.
-   Show all available fabrics, names and quantities; allow
    full-quantity selection or manual quantity.
-   Manual next-stage quantity selection; support partial issues, claims
    and receipts.
-   Always-ready entry workflow; no Start/End Session. Save immediately
    and remember previous selections where safe.
-   Support vendors with different skills (embroiderer, tailor, or both)
    and multi-vendor workflows.
-   Receive production by size (e.g. S/M/L); track outstanding quantity
    at each stage/vendor.
-   Temporary sample article name/code can later be linked to final
    product code, preserving all issues, receipts, costing, QC and
    invoices; prevent duplicates.
-   Retain dated transactions even when article ledgers aggregate
    totals.

## 6. Costing, WIP and QC

-   Article/per-piece costing includes fabric consumption, vendor rates
    and configured cost components.
-   Prevent duplicate costing from vendor invoices.
-   Finished goods received under a job card must link and remove
    corresponding in-process fabric value from WIP to avoid double
    counting.
-   QC prompted at relevant stage transfers; separate finished-goods QC
    by size.
-   Finished QC categories: Accepted, Rework, Defective.
-   Track QC batch, article, size, quantity, reason, date and
    responsible person.
-   Accepted goods enter finished stock; rework returns to production;
    defective goods enter separate defective inventory.
-   Defective-item sale costing includes fabric plus vendor rate;
    optional approved vendor share of positive loss with audit trail.

## 7. Suppliers and vendors

-   Vendor/supplier profiles and work capabilities.
-   Dated vendor ledger for issues, receipts, invoices, claims, payments
    and balances.
-   Invoice entry prefilled with pending items/quantities; user enters
    invoice number/date/rates.
-   One invoice can contain multiple article lines; support partial
    payments and outstanding payables.
-   Show consistent party/vendor outstanding balances.

## 8. Finished goods and inventory

-   Finished goods initially enter stock through production.
-   Track article/SKU, size/variant, colour, accepted, rework, defective
    and adjustments.
-   Define the authoritative stock source before enabling Shopify live
    sync.
-   Prevent duplicate stock movements; retain full movement history and
    reconciliation tools.

## 9. Finance and accounting

-   Multiple cash/bank accounts and opening balances.
-   Supplier/vendor payments linked to invoices where applicable.
-   Paid/unpaid expenses with category, date, account, amount, reference
    and notes.
-   Track cash, bank balances, payables and receivables.
-   Customer receipts and refunds linked to original transactions.
-   Use auditable correction/reversal workflows rather than silently
    rewriting posted entries.
-   Monthly P&L, sales, returns/refunds, COGS, production costs,
    delivery income, expenses, gross/net profit, cash flow and inventory
    valuation (fabric, WIP, finished and defective).
-   Drill down from report totals to source transactions; date filters
    and Excel/PDF export.
-   For a delivered-order product refund, refund product value only
    unless policy says otherwise; retain delivery charge as income when
    not refunded. Reduce product sales and cash/bank by the refunded
    product amount; do not classify retained delivery charge as an
    ordinary expense.

## 10. Shopify integration

-   Use supported Shopify APIs/webhooks and least-privilege scopes.
-   Import last 12 months of orders plus all older
    still-open/unfulfilled operational orders regardless of age. Older
    completed history may remain archived if agreed.
-   Import orders, line items, SKUs, sizes/variants, customers,
    payment/fulfilment states, cancellations, returns, tracking and
    timestamps.
-   Support order processing, fulfilment updates and inventory sync.
-   Show committed inventory and the unfulfilled order numbers
    contributing to it.
-   Handle cancellations, returns and fulfilments correctly.
-   Idempotent imports/webhooks; prevent duplicate orders, fulfilments
    and stock movements.
-   Sync logs, retry queue and error dashboard; reconciliation before
    automatic live sync.

## 11. Courier integrations

-   Provider-independent adapter for Pakistani courier providers.
-   Booking, AWB, labels, tracking, delivered/returned/failed statuses
    and COD reconciliation where APIs support them.
-   Store request/response references and status history; idempotent
    booking/status updates.
-   Manual fallback and reconciliation. Provider choices and credentials
    to be confirmed; do not assume API availability.

## 12. Meta WhatsApp and AI customer service

-   Official Meta WhatsApp Business Platform; customer consent, opt-out,
    approved templates and current Meta policy compliance.
-   Order confirmation and address verification; valid addresses may
    proceed to confirmed orders, ambiguous/incomplete addresses go to
    manual queue.
-   Dispatch notices with courier/tracking link; delivered-order review
    requests.
-   Shared staff inbox: assignment, conversation history, internal
    notes, unread/pending status and staff replies.
-   REHLIN-specific AI agent uses verified order/courier data for order
    status; asks for order number when needed and verifies
    customer/order association.
-   Product recommendations query live Shopify catalogue and inventory;
    show actual images, product codes, prices and sizes; suggest real
    alternatives when unavailable.
-   Collect product, variant/size, quantity, address and payment
    preference.
-   **Before creating a Shopify order, show full order summary and
    require explicit customer confirmation.** Recheck price/stock;
    prevent duplicate confirmations/orders; log WhatsApp AI origin and
    link approval/conversation to order.
-   Escalate complaints, disputes and uncertainty to staff. Never invent
    order, tracking, product or stock data.

## 13. Reviews

-   Review requests after delivery, subject to consent and platform
    rules.
-   Manual approval/rejection before publishing/importing.
-   Approved reviews export in Judge.me-compatible import format.
-   Rejected/negative reviews export to PDF for production quality
    improvement and customer recovery.
-   Track status, reason, product/article, order and follow-up.

## 14. Dashboard and UX

-   Mobile-first iPhone and desktop interface.
-   Dashboard tiles: cash, each bank balance, payables, receivables,
    inventory values and operational alerts.
-   Quick access to pending production, vendor balances, QC, shortages,
    unfulfilled orders and integration failures.
-   Immediate-save forms, remembered selections where safe,
    search/filters/date ranges and Excel/PDF exports.
-   Avoid unnecessary horizontal scrolling on mobile; provide
    print-friendly PDFs.

## 15. Security, audit and reliability

-   Creator/time and last editor/time on records.
-   Audit trails for inventory, production, finance, permissions and
    integrations.
-   Server-side authorization for every read/write; validate input
    server-side.
-   Secure cookies/sessions, rate limits, webhook signature verification
    and database transactions.
-   Database constraints for stock/financial operations; monitor errors
    and background jobs.
-   Document retention/export procedures; prevent unauthorised access to
    customer/financial data.

## 16. Acceptance tests

A screen is not complete until its workflow is tested. Include unit,
integration, end-to-end, permission, duplicate-webhook, reconciliation,
mobile and restore tests. Critical scenarios: 1. Fabric receipt → issue
→ partial return/wastage → consumption → finished goods. 2. Multi-stage
vendor transfer and partial size-wise receipt. 3. Vendor invoice and
partial payment without duplicate costing. 4. QC
accepted/rework/defective split and correct valuation. 5. Refund
accounting with delivery-charge treatment. 6. Shopify import,
cancellation, fulfilment and committed-stock reconciliation. 7. WhatsApp
address verification and explicit confirmation before order creation. 8.
Courier booking, tracking and COD reconciliation. 9. Actual API-level
permission tests for every staff permission level. 10. Full database
backup restoration and application recovery.

## 17. Delivery and migration

1.  Inspect existing Rehlin Production code and database; do not assume
    features work just because they were previously tested.
2.  Back up the existing project before changes.
3.  Reuse verified production workflows and document gaps/bugs.
4.  Implement missing features incrementally with migrations and tests.
5.  Complete integration sandbox and operational acceptance.
6.  Freeze an approved release; export database, documents and
    configuration inventory.
7.  Deploy app and PostgreSQL to DigitalOcean; restore data and
    configure secrets, DNS, TLS, backups and monitoring.
8.  Reconcile and verify production before switching staff; retain old
    environment as rollback reference until accepted.

## 18. Decisions still to confirm

-   Final staff list and per-module permission matrix.
-   Courier providers and API credentials.
-   Shopify scopes and production credentials.
-   Meta Business/WhatsApp account, phone and approved templates.
-   Chart of accounts and detailed accounting policies.
-   Payment-provider requirements for receipts/refunds/COD.
-   Applicable data-retention requirements.
-   Production domain and hosting budget.
