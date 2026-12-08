# Salon POS — System Features

This document describes the Salon POS functionality implemented in the `feature/hair-salon-pos` branch. It covers the salon back office, appointment workflow, salon checkout, staff commissions, cashier shifts, reporting and receipt printing. It distinguishes implemented behaviour from setup requirements and operational boundaries.

## 1. Application areas

| Area | Entry point | Purpose |
|---|---|---|
| Salon workspace | `homepage.php` | Back-office shell; opens the Salon Dashboard in its workspace. |
| Salon Dashboard | `SalonDashboard.php` | Daily activity, sales figures, recent receipts, shift status and shortcuts. |
| Salon Management | `SalonManagement.php` | Hairdressers, services, staff skills, commission rules, appointments and payouts. |
| Salon checkout terminal | `SalonPOS.php` | Touch-oriented point of sale for salon services and retail products. |
| Sales and shift reports | `POSReports.php` | Shared POS sales and cashier/Z-report reporting. |

The salon terminal reuses the existing ERP POS sales, VAT, receipt and accounting workflow. Salon functionality is an operational layer over the ERP item master; it is not a separate accounting or stock system.

## 2. Salon Dashboard

The dashboard provides:

- Today's posted POS receipt count and sales value.
- Today's cash and M-Pesa sales totals.
- Month-to-date posted sales value and receipt count.
- The latest eight posted POS receipts, including receipt number, date, cashier, payment method and total.
- Current open-shift information: cashier, opening time, opening float and shift sales.
- Quick links to the Salon POS terminal, appointments, salon services, hairdresser setup, sales/Z reports and the existing customer records area.
- Visible warnings when dashboard data cannot be loaded.

## 3. Staff and service administration

### Hairdressers

Salon Management maintains a hairdresser roster with:

- Unique hairdresser code and full name.
- Phone number and email address.
- Notes.
- Active/inactive status.
- Editing of existing staff records.

Inactive hairdressers are excluded from active service assignment and checkout selection.

### Salon services

A salon service is configured by selecting an existing ERP `stockmaster` item. The salon module does not maintain a duplicate service catalogue or separate commercial item identity.

The ERP stock item remains the source of truth for:

- Item code and description.
- Category.
- Selling price and barcode.
- Unit of measure.
- VAT and inventory/sales posting configuration.

Salon-specific settings stored against `stockmaster.pkey` are:

- Service duration in minutes.
- Active/inactive status for salon operations.
- Optional notes.
- Optional service-card image.

Service images can be uploaded as JPG, PNG or WebP, up to 5 MB. The files are stored under `uploads/salon-services/`; the upload directory includes a rule to prevent script execution. A service without an uploaded picture displays a neutral placeholder.

Deactivating a salon service removes it from the salon service selection workflow without deactivating the underlying ERP item in the general retail POS.

### Staff skills / service assignments

The Staff skills screen links hairdressers to the ERP service items they are allowed to perform. Each assignment can be enabled or disabled. A service appears in the salon terminal only with active salon settings and at least one active hairdresser assignment.

## 4. Commission configuration and tracking

### Commission rules

Commission rules support:

- Percentage-based commission.
- Fixed KSh commission per service unit.
- A global rule applying to all hairdressers and services.
- A hairdresser-specific rule.
- A service-specific rule.
- A rule for one particular hairdresser and service.
- Effective-from and optional effective-to dates.
- Active/inactive rule status.
- Editing of existing rules.

When more than one active rule could apply, the checkout resolves the most specific matching rule first: hairdresser plus service, then a single-scope rule, then the global rule. The most recent effective rule is used within the same specificity level.

### Commission calculation

A commission is recorded only for a completed, paid salon service line. The eligible service value excludes VAT; retail product lines do not earn hairdresser service commission. Percentage commission is calculated from the eligible service value. Fixed commission is calculated per service quantity.

The transaction records a snapshot of the applicable rule, rate/value, quantity, eligible amount and calculated commission. Later edits to ERP prices or commission rules do not recalculate historic commission records. A unique source-document/line/hairdresser key protects against duplicate commission creation on a retried checkout.

Checkout is rejected if no active, date-valid commission rule applies to a salon service line.

### Commission payouts

The payout screen provides:

- Pending commission balances grouped by hairdresser.
- Number of pending commission entries and total amount due.
- Recording of a payout reference, such as an M-Pesa or voucher reference.
- The user who recorded the payout and the payout date.
- A grouped payout history.

**Payout recording is a tracking operation.** It marks the selected hairdresser's pending commission records as paid and stores the reference; it does not initiate an M-Pesa transfer or create a cashbook, bank or general-ledger payment voucher.

## 5. Appointment management

### Booking

An appointment records:

- Generated appointment reference.
- Customer name and optional phone number.
- Appointment date and time.
- Selected active salon service.
- Assigned active hairdresser.
- Notes.
- The booked service's agreed selling price and duration snapshots.
- The user who created the appointment.

The end time is calculated from the configured service duration. The price and duration are saved with the booking so later changes to the ERP selling price or salon duration do not silently change an existing appointment.

### Appointment lifecycle

The implemented appointment statuses are:

- **Booked** — appointment has been created.
- **Arrived** — customer has checked in.
- **In service** — the service has been started in the Salon POS.
- **Completed** — successful POS checkout has completed the appointment.
- **Cancelled** — appointment cancelled before service starts.
- **No show** — customer did not attend.

From the appointment schedule, a booked appointment can be checked in, cancelled or marked as a no-show. An arrived appointment can be started in the Salon POS. An in-service appointment can be resumed in the terminal. An appointment that has started or has a linked POS transaction cannot be cancelled or marked as a no-show. Cancelled and no-show appointments cannot be reopened; a new booking is required.

### Appointment-to-sale integration

Starting an arrived appointment loads its booked service, hairdresser, agreed price and customer details into the Salon POS. The booked service line is protected: it cannot be removed or have its quantity changed, and its assigned hairdresser and booked price are revalidated at checkout.

Additional salon services and retail products can be added to the same sale. The booked appointment service must appear exactly once in its checkout basket. The database permits only one POS sale to be linked to an appointment, preventing duplicate checkout.

The appointment customer name and phone are stored on the appointment itself. They are not automatically converted into or linked to an ERP debtor/customer account; the POS uses its configured default debtor for accounting.

## 6. Salon point of sale

### Service catalogue

The Salon POS displays active salon services as service cards, including available picture, service name, category, duration and ERP selling price. The cashier selects an assigned hairdresser before adding a service to the sale.

A salon service line carries its ERP item identity and selected hairdresser through checkout. The server revalidates the service, ERP item code, active status and hairdresser assignment; browser-submitted prices are not treated as the source of truth.

### Retail products and mixed sales

The terminal also supports normal ERP retail products in the same basket as salon services:

- Barcode scanner input.
- Find product search by barcode or description.
- Product category filtering.
- Product selection from catalogue tiles.
- Quantity editing for sale lines.
- Mixed checkout of salon services and retail products.

Salon service items are identified through their direct ERP `stockmaster.pkey` mapping. They do not need a barcode. A configured salon service cannot be sold as an ordinary retail line without the required salon service and hairdresser information.

### Sale totals and VAT

The terminal displays line totals, VAT and the amount due in KSh. VAT-inclusive or VAT-exclusive calculation follows the configured POS default debtor's posting-group setting. At checkout, the server recalculates totals from ERP item prices, units, VAT rates and posting configuration and validates the required sales/VAT accounts.

### Payment methods

Two payment methods are implemented:

- **Cash:** cashier enters the amount received; the terminal calculates and validates change.
- **M-Pesa:** cashier enters the customer's Kenyan mobile number and the M-Pesa transaction code from the payment confirmation, then confirms the payment.

M-Pesa is a **manual verification workflow** in this implementation. The cashier verifies the payment and enters its reference; the code does not initiate an STK Push or independently query Safaricom to confirm the transaction.

### Save and recall sale

The terminal can save an in-progress basket under a reference and recall it later. These saved/ recalled baskets use the browser's local storage on that device/browser; they are not server-side suspended sales and are not automatically shared with another terminal.

## 7. Cashier shifts and X/Z reporting

The POS includes cashier shift controls:

- Open a shift with an opening cash float.
- View the current shift's receipt count, sales, VAT, cash sales, M-Pesa sales and expected cash.
- Generate an X report for the current open shift without closing it.
- Close the shift with the actual cash counted.
- Calculate expected cash and cash variance.
- Save the Z report number and final shift totals.

A cashier cannot open a second concurrent open shift under the same cashier account. Checkout requires an open shift belonging to the logged-in cashier. Shift closing checks the associated receipts for required receipt, debtor, general-ledger and customer-statement postings; it blocks closure when it detects missing or unbalanced accounting entries.

The dashboard and `POSReports.php` provide access to shift and sales reporting.

## 8. Receipt printing

Receipt printing is integrated with the local POS Print Agent for Windows receipt printers:

1. The PHP application commits the sale and its ERP accounting entries.
2. The server queues the receipt payload in the MySQL print queue.
3. The Windows print agent polls the HTTPS endpoint, claims the queued job and sends it to the configured Windows printer.
4. The agent acknowledges success or failure to the server.

The print agent registers its device identity, reports its last-seen status, and retries eligible expired print jobs up to the configured attempt limit. A printer or network failure does not reverse a sale that has already committed.

The documented queue design is shared by the POS company database and is intended for one active print agent per company database. It does not yet route jobs to separate printers by cashier terminal. A successful print-agent acknowledgement means the printer adapter accepted the job; physical paper output should still be checked. Cash-drawer control depends on the selected printer connection/profile and is not enabled by the generic Windows queue configuration.

## 9. ERP integration and required configuration

The Salon POS uses the existing ERP database and posting pipeline.

### Item and service setup

Before enabling an ERP item as a salon service, configure:

- A valid, unique ERP item code and description.
- Selling price and unit of measure.
- Active item status.
- Inventory posting group, VAT category/rate, sales account and VAT account.
- A non-stock/service item classification where the service must not consume physical inventory.

Do not configure a physical inventory item as a salon service if selling it should reduce ordinary retail stock. Retail products continue through the normal inventory-aware POS workflow.

### POS configuration

The shared POS requires valid configuration for:

- Default POS debtor/customer (`POS_DefaultCustomer`) with a valid `debtors.customerposting` posting group and debtor account.
- Default store (`POS_DefaultStore`).
- Default currency (`POS_DefaultCurrency`).
- Cash bank account (`POS_CashBankAccount`).
- M-Pesa bank account (`POS_MPesaBankAccount`).

The configured payment bank accounts must use the POS currency and have valid posting groups. The ERP debtor posting group supplies the VAT-inclusive setting used by the POS.

## 10. Database objects and migrations

Salon data is stored in dedicated operational tables while ERP item and accounting identity remains in the existing ERP tables.

| Table | Responsibility |
|---|---|
| `salon_hairdressers` | Hairdresser roster and contact/status details. |
| `salon_service_settings` | Salon duration, active status, notes and image path for an ERP `stockmaster.pkey`. |
| `salon_hairdresser_services` | Active service permissions/assignments for hairdressers. |
| `salon_commission_rules` | Effective-dated percentage/fixed commission rules. |
| `salon_service_commissions` | Immutable transaction-level commission snapshots and payout state/reference. |
| `salon_appointments` | Appointment header, customer contact, time, status and notes. |
| `salon_appointment_lines` | Booked ERP service item, hairdresser, agreed price and duration snapshot. |
| `salon_appointment_transactions` | One-to-one appointment-to-POS receipt link. |
| `pos_shifts` | Cashier shift, X/Z totals, counted cash and variance. |
| `pos_print_devices`, `pos_print_jobs` | Printer-agent registration and queued receipt jobs. |

### Salon schema migration order

Back up the company database first. Apply the salon migrations once, in this order:

1. `SQL/20261107_hair_salon_pos_foundation.sql`
2. `SQL/20261107_hair_salon_pos_operations.sql`
3. `SQL/20261107_hair_salon_pos_item_mapping.sql`
4. `SQL/20261107_hair_salon_pos_master_alignment.sql`
5. `SQL/20261107_hair_salon_stockmaster_direct.sql`
6. `SQL/20261107_hair_salon_pos_payout_audit.sql`
7. `SQL/20261107_hair_salon_appointment_pos_integration.sql`
8. `SQL/20261125_hair_salon_service_images.sql` (optional service pictures).

The stockmaster-direct migration requires the stockmaster mapping to be unambiguous. Review its diagnostic counts and resolve all unmapped legacy service references before proceeding; it removes the old duplicate `salon_services` catalogue after migrating references to `stockmaster.pkey`.

### Optional demo data

`SQL/20261125_hair_salon_complete_demo_seed.sql` is an optional demo-data script. It creates/reuses non-stock salon service items in ERP `stockmaster`, demo hairdressers, service assignments, a global demo commission rule, a sample appointment and bundled service illustrations. It does not create fake invoices, payments, stock movements or general-ledger transactions. Review its posting-group and service-unit prerequisites before running it against a company database.

### Receipt printer setup

For local Windows receipt printing, also apply `SQL/pos_print_queue.sql` and follow `docs/POS-PRINT-AGENT-INSTALLATION.md` / `POSPrinter/README.md`. Printer setup is optional for sale posting; the sale and its accounting records are committed before receipt delivery is handled by the print queue.

## 11. Important implementation boundaries

The following distinctions are important when describing or deploying the current implementation:

- Appointment booking is an internal Salon Management workflow; no public/customer online booking portal is implemented here.
- An appointment currently contains exactly one booked service line. Extra services can be added at POS checkout, but they are additional sale lines rather than additional appointment-booking lines.
- Appointment customer details are free-text name/phone fields and are not automatically linked to an ERP debtor account.
- M-Pesa payment entry is cashier-verified and reference-based; there is no STK Push or automatic Safaricom transaction verification in this workflow.
- Commission payout recording updates commission records and stores a reference; it does not disburse funds or post a financial voucher.
- Saved/recall baskets are local to the browser/device.
- The receipt queue is not yet partitioned by cashier terminal/printer.
- The Salon POS reuses the ERP's configured default debtor for accounting; it does not create a separate debtor account for every walk-in appointment.

