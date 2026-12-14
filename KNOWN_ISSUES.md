# Personal Finance OS — Known Issues & Technical Risks

**Current Status:** Initial planning

## 1. Database Design Risks

### DB-001: Ledger Integrity

Risk:
Incorrect ledger entries could produce inaccurate account balances.

Mitigation:
- Atomic database transactions.
- Database constraints.
- Ledger consistency tests.
- Immutable posted entries.

Status: Requires implementation and testing.

### DB-002: Transaction Revision

Risk:
Editing or reversing transactions could create inconsistent financial history.

Mitigation:
- Reversal entries.
- Revision history.
- Atomic correction operations.

Status: Requires implementation and testing.

### DB-003: Opening Balance Changes

Risk:
Changing opening balances after transactions exist could corrupt historical calculations.

Mitigation:
Use explicit balance adjustment transactions instead of silently changing opening balances.

Status: Design decision established.

## 2. Synchronization Risks

### SYNC-001: Duplicate Transactions

Risk:
Network retries could create duplicate transactions.

Mitigation:
UUID and idempotency enforcement.

Status: Requires implementation and testing.

### SYNC-002: Multi-Device Conflicts

Risk:
Two devices could modify the same transaction before synchronizing.

Mitigation:
Versioned updates and explicit conflict reporting.

Status: Requires implementation and testing.

### SYNC-003: Offline Account Changes

Risk:
Account changes made offline could conflict with server-side changes.

Mitigation:
Queue local changes and validate them during synchronization.

Status: Requires implementation and testing.

## 3. Android Risks

### AND-001: Widget Lifecycle

Risk:
Android may restrict widget updates and background execution.

Mitigation:
Use native App Widget APIs and WorkManager where appropriate.

Status: Requires device testing.

### AND-002: Local Data Persistence

Risk:
Application termination could interrupt synchronization.

Mitigation:
Persist transactions and sync state in Room before scheduling synchronization.

Status: Requires implementation and testing.

## 4. Security Risks

### SEC-001: Session Protection

Risk:
Unauthorized access to financial records.

Mitigation:
Secure sessions, authorization, HTTPS, and credential protection.

Status: Requires implementation and security testing.

### SEC-002: Sensitive Notification Data

Risk:
Future notification integration could expose sensitive information.

Mitigation:
Never collect PINs, OTPs, passwords, or unrelated notification content.

Status: Deferred feature.

## 5. Deployment Risks

### DEP-001: Database Persistence

Risk:
Temporary or incorrectly configured hosting storage could cause data loss.

Mitigation:
Use managed PostgreSQL with verified persistence and backups.

Status: Requires deployment verification.

### DEP-002: Database Migration

Risk:
Production schema updates could damage existing records.

Mitigation:
Alembic migrations, backups, and migration testing.

Status: Requires implementation and testing.

## 6. Current Blockers

No implementation blockers yet.

The project has not entered the coding phase.

## 7. Issue Management Rules

Every discovered issue must include:
- Unique issue ID.
- Description.
- Severity.
- Reproduction steps.
- Expected behavior.
- Actual behavior.
- Proposed resolution.
- Current status.

Critical financial integrity issues block release.
