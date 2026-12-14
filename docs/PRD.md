# Personal Finance OS
# Product Requirements Document (PRD)

**Version:** 1.0
**Status:** Approved — MVP Specification
**Project Type:** Personal Finance Management Application

---

## 1. Product Overview

Personal Finance OS is a personal finance tracking application designed to help a single user monitor financial accounts, record transactions, and maintain accurate account balances.

The application supports:
- Cash transactions.
- Bank accounts.
- GoPay and other e-wallets.
- QRIS and cash-based spending.
- Income and expenses.
- Transfers between accounts.
- Offline transaction recording on Android.
- Cross-device synchronization between Android and Web.

The system prioritizes financial accuracy, fast transaction entry, data persistence, and reliable synchronization.

## 2. Problem Statement

The user frequently forgets where money is spent and has difficulty maintaining accurate balances across multiple accounts.

Existing manual tracking methods introduce friction, especially when recording small cash transactions.

The application must make transaction recording fast while maintaining an accurate financial history.

## 3. Product Objectives

1. Track actual balances across all financial accounts.
2. Record income, expenses, transfers, and adjustments.
3. Minimize transaction recording friction.
4. Support offline transaction capture on Android.
5. Synchronize financial data across devices.
6. Maintain reliable and auditable transaction history.
7. Provide clear financial summaries and reports.

## 4. Target User

Initial target:
- One authorized user.
- Personal finance tracking.
- Android smartphone user.
- Web dashboard user.

Multi-user support is outside the initial MVP scope.

## 5. Supported Platforms

### 5.1 Android

Native Android application using Kotlin and Jetpack Compose.

Requirements:
- Offline transaction recording.
- Local persistence using Room.
- Native Home Screen Widget.
- Background synchronization using WorkManager.
- Access to synchronized financial data.

### 5.2 Web

Web dashboard using Next.js and TypeScript.

Requirements:
- View account balances.
- Manage accounts and categories.
- Record and manage transactions.
- View reports and financial summaries.
- Access synchronized data.

Full offline web functionality is excluded from the initial MVP.

## 6. Functional Requirements

### FR-001: Account Management

Users must be able to:
- Create financial accounts.
- Edit account information.
- Archive accounts.
- Set opening balances.
- View individual account balances.
- View total combined balances.

Initial account types:
- Cash.
- Bank.
- GoPay.
- Other e-wallets.

Archived accounts must retain historical transaction references.

### FR-002: Transaction Management

Supported transaction types:
- Income.
- Expense.
- Transfer.
- Balance Adjustment.

Transaction fields:
- Transaction ID.
- Transaction type.
- Amount.
- Category.
- Source account.
- Destination account when applicable.
- Date and time.
- Optional note.
- Creation timestamp.
- Update timestamp.

Requirements:
- Record transactions.
- View transaction history.
- Edit transactions through revision operations.
- Reverse incorrect posted transactions.
- Preserve financial audit history.

Hard deletion of posted financial records is prohibited.

### FR-003: Quick Add Presets

The application must provide predefined transaction buttons.

Initial presets:

| Preset | Amount | Default Account |
|---|---:|---|
| Makan | Rp15.000 | Cash |
| Makan | Rp20.000 | Cash |
| Grab | Rp7.000 | Cash |
| Grab | Rp8.000 | Cash |
| Grab | Rp9.000 | Cash |
| Grab | Rp10.000 | Cash |

Requirements:
- One-tap transaction recording.
- Automatic category assignment.
- Automatic date and time.
- Default account set to Cash.
- Immediate balance update.
- Undo capability.
- Editable presets.

### FR-004: Android Home Screen Widget

The Android application must provide a native Home Screen Widget.

Requirements:
- Display Quick Add transaction buttons.
- Allow transaction recording without opening the full application.
- Persist transactions locally.
- Update account balances.
- Support offline operation.
- Synchronize pending transactions when connectivity returns.

A web-based shortcut is not an acceptable replacement.

### FR-005: Offline-First Synchronization

Android must support offline transaction capture.

Requirements:
- Persist transactions in Room before scheduling synchronization.
- Maintain a local synchronization queue.
- Use unique UUID identifiers.
- Enforce idempotent synchronization.
- Retry failed synchronization operations.
- Prevent duplicate financial entries.
- Support incremental server synchronization.
- Report synchronization conflicts.

The server is the source of truth when online.

### FR-006: Dashboard

The dashboard must display:
- Total combined balance.
- Individual account balances.
- Total income.
- Total expenses.
- Recent transactions.
- Expense category breakdown.
- Financial summaries.

### FR-007: Reports

The application must provide:
- Weekly reports.
- Monthly reports.
- Category-based reports.
- Account-based reports.
- Income and expense summaries.

### FR-008: Balance Reconciliation

Users must be able to compare recorded balances with actual account balances.

Differences must be corrected using explicit balance adjustment transactions.

Historical financial records must remain auditable.

### FR-009: Authentication

The application must support secure single-user authentication.

Requirements:
- Secure login and logout.
- Session management.
- Authorization checks.
- Protected financial records.
- Secure credential handling.

## 7. Non-Functional Requirements

### NFR-001: Financial Accuracy

- Monetary values must use integer IDR representation.
- Floating-point arithmetic must not be used for financial calculations.
- Financial operations must be atomic.
- Posted ledger entries must be immutable.

### NFR-002: Data Integrity

- Transactions must preserve account balance consistency.
- Transfers must create balanced account movements.
- Reversals must preserve audit history.
- Duplicate synchronization must not create duplicate records.

### NFR-003: Offline Reliability

- Android transactions must persist locally.
- Application termination must not silently lose queued transactions.
- Synchronization must recover from temporary network failures.

### NFR-004: Security

- HTTPS for production communication.
- Secure session storage.
- Authorization validation.
- CSRF protection for cookie-based web authentication.
- Restricted CORS configuration.
- No secrets committed to source control.

### NFR-005: Maintainability

- Modular backend architecture.
- Database migrations using Alembic.
- Automated tests for critical financial operations.
- Clear separation between API, business logic, and persistence.

## 8. MVP Scope

Included:
1. Account management.
2. Transaction management.
3. Income, expense, transfer, and adjustment.
4. Quick Add presets.
5. Native Android Home Screen Widget.
6. Offline-first Android transaction capture.
7. Background synchronization.
8. Web dashboard.
9. Weekly and monthly reports.
10. Balance reconciliation.
11. Authentication.
12. Cloud backend and database deployment.

## 9. Out of Scope

Excluded from the initial MVP:
- GoPay Notification Listener automation.
- Bank API integrations.
- AI financial advisor.
- Advanced budgeting intelligence.
- Multi-user support.
- Full offline Web/PWA functionality.

These features may be considered in future development phases.

## 10. Acceptance Criteria

The MVP is considered functionally complete when:

1. Users can create and manage financial accounts.
2. Account balances reflect posted transactions correctly.
3. Income and expenses update the correct account balances.
4. Transfers correctly decrease the source account and increase the destination account.
5. Reversals preserve transaction history and restore correct balances.
6. Quick Add records transactions with the correct amount and category.
7. Android can record transactions without an internet connection.
8. Offline transactions synchronize successfully when connectivity returns.
9. Repeated synchronization does not create duplicates.
10. Android and Web display consistent financial data.
11. Reports correctly summarize financial activity.
12. Critical financial operations pass automated tests.
13. Actual account balances can be reconciled.

## 11. Product Priorities

Development priority:

1. Financial correctness.
2. Data integrity.
3. Offline reliability.
4. Synchronization reliability.
5. Core functionality.
6. Automation.
7. UI polish.

No feature is considered complete without appropriate testing.

---

**Document Status:** Approved MVP Product Specification.
