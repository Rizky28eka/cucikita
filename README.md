<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Cucikita: per-kilo and per-item laundry, from weighing to delivery

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](#tech-stack)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](#tech-stack)
[![Ktor](https://img.shields.io/badge/Ktor-087CFA?style=flat-square&logo=ktor&logoColor=white)](#tech-stack)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](#tech-stack)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](#tech-stack)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white)](#tech-stack)

Cucikita manages one laundry business: barcoded tickets per item, processing stages, per-kilo and per-item services, express service, pickup and delivery, subscription packages, damage claims and customer deposits. The cashier receives the laundry, weighs or counts it, and prints a ticket and barcode labels; operators scan items at each stage; the customer receives a tracking link. Pickup and delivery are scheduled and routed, and payment can use a package or a deposit.

**Product form:** a native Android app for the cashier, operators and couriers, a light tracking link for customers and a backend service, with a Bluetooth thermal printer for tickets and labels.

## Table of contents

- [Background](#background)
- [Roles and permissions](#roles-and-permissions)
- [Features](#features)
- [Benefits](#benefits)
- [Design reference](#design-reference)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Data model](#data-model)
- [Key flows](#key-flows)
- [Security and reliability](#security-and-reliability)
- [Testing](#testing)
- [Development phases](#development-phases)
- [Customization](#customization)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Laundry gets mixed up or swapped because of handwritten tickets. Customers ask "is it done yet?" by chat all day. Express orders stall among regular ones, couriers deliver in no order, and damaged-clothing claims end in arguments with no evidence of the initial condition.

Tracking every item by barcode reduces mix-ups and claims. Customers who can see their own status stop asking. The cashier keeps working when the internet is down because the app stores data on the device.

## Roles and permissions

One client per installation, not multi-tenant. Roles are access control inside one laundry, enforced on the server. Hiding a menu in the app is never the control.

| Role | Who | Can | Cannot |
| --- | --- | --- | --- |
| **Owner** | The laundry owner | Everything: services and rates, packages, deposits, claim decisions up to and beyond the limit, cash close approval, reports, users and devices, settings, backups | Delete the audit log |
| **Cashier** | Staff at the counter | Receive orders, weigh and count, print tickets and labels, take payment (cash, QRIS, package, deposit), hand over laundry, top up deposits, register claims, open and close their own till | Change rates, decide a claim above their limit, see other cashiers' tills, cancel an order after washing began without the owner |
| **Operator** | Washing, drying and ironing staff | Scan items to advance a stage, see the work queue and deadlines, report a problem item | See prices, payments, customer phone numbers or any financial data; skip or reverse a stage without a written reason |
| **Courier** | Pickup and delivery staff | See their own list of stops, mark picked up or delivered, take the handover photo and signature, report a failed attempt | See orders not assigned to them, prices beyond the amount to collect, or other couriers' stops |
| **Customer** (no login) | Anyone with a tracking link | See the status, the estimate and the pickup or delivery window for their own order | See other orders, the full address, prices of other customers or any internal note |

Sensitive actions (stage reversal, cancellation after washing, claim compensation, deposit adjustment, discount, till variance write-off) need the owner's PIN or a written reason and are always written to the audit log with who, what, why and when.

## Features

**Intake and tickets**
- Per-kilo orders (rounded to 0.5 kg or by rule), per-item orders (suit, blanket, shoes) or a mix on one ticket.
- A barcode label per item or per bag; per-item pieces record the initial condition and photos of stains or defects, and the customer's acknowledgement of that condition is recorded at intake.
- Express and rush priority with different rates and deadlines; express orders move up the work queue automatically.
- A thermal ticket with a number, estimated completion and a tracking link; a reprint is recorded as a copy.
- Intake works offline; ticket numbers are generated per device (for example `CK-A2-20261209-0015`) so they do not clash on sync.
- Customer records with phone numbers, an optional address and a note such as "no starch"; a returning customer is found by phone number.
- Orders can be edited before washing begins (weight, items, service) with the change recorded; after that only the owner can change them.

**Processing stages**
- Stages: received, wash, dry, iron, ready; some services skip stages (wash and dry without ironing).
- Operators scan the barcode to advance a stage; a stage cannot be skipped or reversed without a written reason.
- Scanning an item not on the ticket is refused; the item count at "ready" must match intake, and a difference raises an alert.
- The work queue is ordered by deadline; items past the deadline are marked red.
- Two operators scanning the same item at once cannot both advance it: the stage only moves forward and the second scan is told it is already done.
- A problem item (colour run, a missing button, a stain that will not come out) is flagged with a photo at the stage where it was found and can open a claim or a note to the customer.

**Pricing, packages and deposits**
- Rates per kilo, per item and extras (special softener, heavy stains); a minimum rate per order.
- Subscription packages (for example 20 kg a month) with a validity period; quota does not accumulate, and the balance is deducted from the next order. An order larger than the remaining quota uses the quota and charges the rest at the normal rate.
- A prepaid deposit: the balance drops when an order is collected; it cannot go negative and each top-up is recorded per payment. A refund of a deposit is an owner-only action with a reason.
- Payment by cash, QRIS or balance; settled on collection or in advance; a partly paid order shows the amount still due.
- Money is stored as integer rupiah, and the rounding policy is configured and shown on the ticket.

**Pickup, delivery and routes**
- Pickup requests with a time window and an address; zones with different delivery fees.
- Grouping per zone and an efficient route order; couriers see the list of stops in the app and can reorder them.
- A failed pickup or delivery (nobody home): call, reschedule once, then return to the shop with the cost recorded.
- Proof of handover as a photo and signature; works offline then syncs.
- Cash on delivery is recorded against the courier and settled at the end of the day; a difference is shown at the courier's close.

**Claims and collection**
- Damage or loss claims linked to the item, initial-condition photos and stage history; the compensation decision has a configured amount limit, and above it only the owner decides.
- Items are handed over only if the ticket or barcode matches; collection by someone else needs a code.
- Laundry uncollected beyond a day limit is flagged and reminded; the storage policy is set by the owner.
- A claim can be settled as a discount on the next order, a deposit credit or cash, and every settlement is recorded.

**Customer tracking**
- A link with a long random token shows a status timeline (received, washing, drying, ironing, ready, on its way, delivered), the estimate and the pickup or delivery window; it shows no prices of other orders and no full address.
- A "ready" message can be sent through a WhatsApp link composed by the cashier; nothing is sent automatically unless the owner switches the adapter on.

**Reports**
- Daily revenue, till cash, receivables, package and deposit usage, productivity per operator, claim counts and the average time per stage.
- A daily till close compares system cash with a physical count; the difference is recorded against the cashier.

**Administration**
- Device registration with revocation; local data on a device is encrypted and wiped on revocation.
- Daily backup with retention, and a documented restore.
- An append-only audit log filtered by user, action and date.

**Roles in one business:** owner, cashier, operator and courier. An operator does not see prices or financial data.

## Benefits

**For the owner:** laundry does not get swapped, claims have evidence, express orders do not stall and daily cash matches.

**For customers:** status is visible without asking, estimates are clear and pickup and delivery are scheduled.

## Design reference

Follows `../../refrensi-design/web/dashboard/dashboard-fleetyu-logistics.png`. What the image shows: a dark green sidebar with grouped menus (Logistics, Orders, Inventory, Fleet) on a light grey-green content background; rounded white cards with titles and small filters; a "Delivery Vehicle" card listing vehicles with status badges and ETA; a "Tracking Delivery" card with a map and a status-dot timeline (Checking, In Transit, Delivered); a capacity card as horizontal bars per day; and a payments table with Paid, Pending and Unpaid badges. Borrowed: the status timeline for the customer tracking page, a courier list with status badges, a capacity card for queue load per stage, and the green-teal palette. The cashier Android app condenses this style into a single card per screen.

## Architecture

```mermaid
flowchart LR
    A["Cashier Android<br/>Compose + Room"] -- "sync" --> B["Ktor API"] --> C[("PostgreSQL")]
    A -- "Bluetooth" --> D["Thermal printer"]
    B --> E["QRIS, WhatsApp adapters"]
    B --> F["Tracking page (link)"]
    G["Courier Android"] -- "sync" --> B
```

## Tech stack

The cashier stands at the counter with a cheap Android tablet or phone, a Bluetooth thermal printer and a shop internet that often drops. The customer only opens a link now and then.

| Layer | Technology | Why |
| --- | --- | --- |
| Cashier and operator app | Kotlin with Jetpack Compose (native Android) | Direct access to the barcode-scanning camera and Bluetooth printer; good performance on cheap devices. |
| Local storage | Room (SQLite) | The cashier works fully offline; sync when signal returns. |
| Printer | ESC/POS over Bluetooth | The standard for cheap thermal ticket and label printers. |
| Sync and backend | Ktor (Kotlin) | One language with the app; the data model is shared. |
| Database | PostgreSQL, one database per client | Transactions for deposit balances and package quota. Not multi-tenant. |
| Tracking page | A light static page served by Ktor | Opens fast from a WhatsApp link on a slow network, with no install. |
| Scheduled jobs | A scheduler in Ktor with a queue in PostgreSQL | Collection reminders and cash close. |
| Integration | QRIS and WhatsApp through adapters | Can be switched off by configuration. |

## Data model

Customer, Order, OrderItem, Barcode, WorkStage, StageHistory, Service, Rate, Package, PackageUsage, Deposit, DepositEntry, Payment, Pickup, Delivery, HandoverProof, Claim, ConditionPhoto, CashClose, User, Device, SyncOperation, AuditLog.

## Key flows

- **Order:** `received`, `washed`, `dried`, `ironed`, `ready`, `delivered or collected`, `done`. Branches: `cancelled` before washing, `problem item` (claim), `failed delivery` (rescheduled or returned to the shop), `uncollected`.
- **Pickup:** `scheduled`, `picked up`, `received at the shop`; a failed attempt is rescheduled once, then returned.
- **Package and deposit:** quota and balance are deducted inside one transaction when the order is collected; a retried request cannot deduct twice.
- **Claim:** `registered`, `under review`, `decided` (within the limit or by the owner), `settled`.
- **Sync:** `queued`, `sent`, `acknowledged`; a duplicate upload is ignored by its idempotency key, and a stage only moves forward.
- **Till:** `open`, `closing` (blind count), `closed` with the variance.

Every stage change records the operator and time in the audit log.

## Security and reliability

- Access rights per role are checked on the server, including hiding prices from operators and couriers.
- Tracking links use long random tokens and show only status, not the full address.
- Payment callbacks are verified and idempotent; a deposit top-up cannot be counted twice.
- Sync uses an idempotency key per operation; conflicts follow a clear rule (a stage only moves forward).
- Local data on a device is encrypted, and a revoked device is wiped at its next contact.
- Third-party services (QRIS, WhatsApp) are reached only through adapters that can be switched off.
- Encrypted daily PostgreSQL backup with a restore test.

## Testing

- Unit tests for kilo rounding, rates, package quota (including an order larger than the quota) and deposit balance.
- Concurrency tests for two devices advancing the same item and simultaneous balance deductions.
- Offline sync with ticket numbers from two devices.
- Device tests for the thermal printer (a disconnect mid-ticket) and the barcode scanner (low light).
- Flows from receipt to collection, failed delivery and claims.
- Permission tests for every role against every sensitive endpoint, including that an operator never receives a price.
- Tracking-page tests that a token reveals only its own order.

## Development phases

1. Intake, barcode tickets and basic payment (offline-first).
2. Work stages, the queue and the tracking page.
3. Packages, deposits, express and pickup and delivery with routes.
4. Damage claims, cash close and reports.

## Customization

Business name, logo, colours, services and rates, rounding rules, express rates, delivery zones, claim limits, storage day limit and ticket format, through configuration. One client per installation, not multi-tenant; a business with several outlets is an open question for the owner.

## Status

The project skeleton is installed: a Ktor backend (`backend/`) with a health endpoint and passing starter tests, an Android project (`android/`, Kotlin, Jetpack Compose) with a placeholder screen, a placeholder tracking page (`tracking/`) and CI. **The Android app has not been built or tested on the author's machine because the Android SDK is not installed there;** the CI job builds it. Features are not implemented yet.

## Getting started

### Requirements

- JDK 17+ (backend)
- The Android SDK (Android app, optional for the backend)
- PostgreSQL 16+ (not needed yet by the skeleton)

### 1. Backend (API)

Tested from a clean copy.

```bash
cd backend
./gradlew test             # downloads Gradle 9.5 and dependencies on first run
./gradlew run              # http://127.0.0.1:8080  (health check: /health)
```

Settings come from environment variables listed in `backend/.env.example`; never commit real values.

### 2. Android app

Not built or tested on this machine (no Android SDK). With the SDK installed:

```bash
cd android
./gradlew assembleDebug
```

### Deployment

Build the backend with `./gradlew installDist` and run it behind Nginx with a PostgreSQL database; the tracking page is a static file in `tracking/public/`. Containerisation is done by hand on the VPS and is not part of this repository.

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
