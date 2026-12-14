# Personal Finance OS — Database Schema

**Version:** 1.0
**Status:** Approved — Initial Database Design
**ORM:** SQLAlchemy 2.0
**Production Database:** PostgreSQL
**Development Database:** SQLite
**Migration Tool:** Alembic

---

## 1. Database Design Principles

The database is designed around financial accuracy, auditability, and reliable synchronization.

Core principles:

1. Financial amounts use BIGINT in IDR.
2. Floating-point values are prohibited for financial calculations.
3. Posted ledger entries are immutable.
4. Every financial operation must be atomic.
5. Account balances are derived from opening balances and ledger entries.
6. Historical financial records must remain auditable.
7. Foreign keys protect relational integrity.
8. UUIDs identify records across devices.
9. All timestamps use timezone-aware UTC values.
10. Database schema changes must use Alembic migrations.

## 2. Entity Relationship Overview

```text
users
 |
 +---- accounts
 |       |
 |       +---- transaction_entries
 |                    |
 |                transactions
 |                    |
 |                    +---- transaction_revisions
 |
 +---- categories
 |        |
 |        +---- transactions
 |        +---- quick_add_presets
 |
 +---- auth_sessions
 |
 +---- sync_devices
 |        |
 |        +---- sync_events
 |
 +---- transactions
 |
 +---- quick_add_presets
```

## 3. Database Tables

### 3.1 users

Stores the application owner.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| email | VARCHAR(255) | Unique, Not Null |
| password_hash | VARCHAR(255) | Not Null |
| is_active | BOOLEAN | Default True |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

Although the MVP is single-user, a users table provides a clean ownership model.

### 3.2 accounts

Stores financial accounts and their opening balances.

Examples:
- Cash.
- GoPay.
- Bank.
- Other E-Wallets.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| name | VARCHAR(100) | Not Null |
| account_type | VARCHAR(30) | Not Null |
| opening_balance | BIGINT | Not Null |
| currency | VARCHAR(3) | Default IDR |
| is_archived | BOOLEAN | Default False |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

Rules:

- Opening balance represents the account's initial recorded balance.
- Opening balance must not be silently changed after financial activity exists.
- Subsequent corrections must use balance adjustment transactions.
- Archived accounts retain their historical transactions.
- Account archival does not delete financial data.
- MVP currency is IDR.

### 3.3 categories

Stores income and expense categories.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| name | VARCHAR(100) | Not Null |
| category_type | VARCHAR(20) | Not Null |
| is_archived | BOOLEAN | Default False |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

Allowed category types:

- income
- expense

Rules:

- Category ownership must be validated.
- Income transactions must use income categories.
- Expense transactions must use expense categories.
- Transfers do not require a category.
- Historical categories must remain available for existing transactions.

### 3.4 transactions

Stores financial transaction headers.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| transaction_type | VARCHAR(20) | Not Null |
| category_id | UUID | Foreign Key, Nullable |
| amount | BIGINT | Not Null |
| transaction_date | TIMESTAMPTZ | Not Null |
| note | TEXT | Nullable |
| status | VARCHAR(20) | Not Null |
| idempotency_key | UUID | Not Null |
| reversal_of_transaction_id | UUID | Self Foreign Key, Nullable |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

Allowed transaction types:

- income
- expense
- transfer
- adjustment
- reversal

Allowed statuses:

- posted
- cancelled

Rules:

1. Amount must be greater than zero.
2. Posted transactions must have corresponding ledger entries.
3. Cancelled transactions must not have posted ledger entries.
4. A posted transaction cannot be silently deleted.
5. Every idempotency key must be unique per user.
6. A reversal must reference an existing posted transaction.
7. A transaction can only be reversed once.
8. Reversal transactions must themselves be posted.
9. Original posted transactions remain in the ledger after reversal.
10. Reversal records must never be counted as ordinary expenses or income in reports.

The transaction header amount represents the transaction's nominal amount.

For transfers and reversals, the service layer must validate that ledger entries correctly represent the financial movement.

### 3.5 transaction_entries

Stores the actual account balance movements.

This is the source of truth for calculating account balances.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| transaction_id | UUID | Foreign Key, Not Null |
| account_id | UUID | Foreign Key, Not Null |
| amount_delta | BIGINT | Not Null |
| created_at | TIMESTAMPTZ | Not Null |

Rules:

- Positive amount_delta increases an account balance.
- Negative amount_delta decreases an account balance.
- Zero-value entries are prohibited.
- Entries belonging to posted transactions are immutable.
- Every entry must reference an account owned by the transaction owner.
- A posted transaction and all its entries must be committed atomically.

Examples:

**Expense — Rp15.000**

| Account | Amount Delta |
|---|---:|
| Cash | -15.000 |

**Income — Rp100.000**

| Account | Amount Delta |
|---|---:|
| Bank | +100.000 |

**Transfer — Rp50.000**

| Account | Amount Delta |
|---|---:|
| Cash | -50.000 |
| GoPay | +50.000 |

**Reversal of an expense — Rp15.000**

| Account | Amount Delta |
|---|---:|
| Cash | +15.000 |

### 3.6 transaction_revisions

Maintains an audit trail for transaction corrections.

Corrections use reversal and replacement rather than silently overwriting posted financial records.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| original_transaction_id | UUID | Foreign Key, Not Null |
| reversal_transaction_id | UUID | Foreign Key, Not Null |
| replacement_transaction_id | UUID | Foreign Key, Nullable |
| reason | TEXT | Nullable |
| created_at | TIMESTAMPTZ | Not Null |

Rules:

- Original transaction remains auditable.
- Reversal compensates for the original ledger movement.
- Replacement is a separate posted transaction.
- Reversal and replacement must execute atomically when performed together.
- The revision record links the original, reversal, and replacement.

### 3.7 quick_add_presets

Stores configurable Quick Add buttons.

Initial presets:

| Name | Amount | Default Category |
|---|---:|---|
| Makan 15K | 15.000 | Makan |
| Makan 20K | 20.000 | Makan |
| Grab 7K | 7.000 | Transport |
| Grab 8K | 8.000 | Transport |
| Grab 9K | 9.000 | Transport |
| Grab 10K | 10.000 | Transport |

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| name | VARCHAR(100) | Not Null |
| amount | BIGINT | Not Null |
| category_id | UUID | Foreign Key, Nullable |
| default_account_id | UUID | Foreign Key, Nullable |
| is_active | BOOLEAN | Default True |
| sort_order | INTEGER | Default 0 |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

Rules:

- Presets can be edited, reordered, activated, or deactivated.
- Initial default account is Cash.
- User may change the default account.
- Preset execution creates a normal posted transaction.
- Preset execution must use idempotency protection.

### 3.8 auth_sessions

Stores active authentication sessions.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| token_hash | VARCHAR(255) | Unique, Not Null |
| expires_at | TIMESTAMPTZ | Not Null |
| created_at | TIMESTAMPTZ | Not Null |
| revoked_at | TIMESTAMPTZ | Nullable |

Rules:

- Raw session tokens must never be stored.
- Store only secure token hashes.
- Expired and revoked sessions must be rejected.
- Logout revokes the corresponding session.

### 3.9 sync_devices

Registers devices participating in synchronization.

| Column | Type | Constraints |
|---|---|---|
| id | UUID | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| device_name | VARCHAR(100) | Not Null |
| platform | VARCHAR(30) | Not Null |
| last_sync_at | TIMESTAMPTZ | Nullable |
| is_active | BOOLEAN | Default True |
| created_at | TIMESTAMPTZ | Not Null |

Rules:

- Each device receives a stable UUID.
- Device ownership must be validated.
- Deactivated devices cannot submit new sync operations.
- Device registration must not expose authentication secrets.

### 3.10 sync_events

Stores server-side changes that clients can retrieve incrementally.

| Column | Type | Constraints |
|---|---|---|
| id | BIGINT | Primary Key |
| user_id | UUID | Foreign Key, Not Null |
| device_id | UUID | Foreign Key, Nullable |
| entity_type | VARCHAR(50) | Not Null |
| entity_id | UUID | Not Null |
| operation | VARCHAR(20) | Not Null |
| created_at | TIMESTAMPTZ | Not Null |

Rules:

- Events are generated after successful database commits.
- Events support incremental synchronization.
- Cursor values must be stable and ordered.
- Failed financial operations must not generate successful sync events.

## 4. Account Balance Calculation

Account balance is derived using:

```sql
SELECT
    a.id,
    a.opening_balance +
    COALESCE(SUM(te.amount_delta), 0) AS current_balance
FROM accounts a
LEFT JOIN transaction_entries te
    ON te.account_id = a.id
LEFT JOIN transactions t
    ON t.id = te.transaction_id
    AND t.status = 'posted'
WHERE a.id = :account_id
GROUP BY a.id, a.opening_balance;
```

Important:

- Only entries belonging to posted transactions count.
- Reversal entries count because reversal transactions are posted.
- Original entries remain included.
- Reversal entries compensate for the original movement.
- The sum must not exclude original transactions merely because they have been reversed.

The implementation must also validate user ownership and use consistent filtering across dashboard, account, and report queries.

## 5. Transaction Lifecycle

### 5.1 Create

```text
Validate Request
      |
      v
Validate Ownership
      |
      v
Validate Transaction Rules
      |
      v
Create Transaction Header
      |
      v
Create Ledger Entries
      |
      v
Commit Atomic Transaction
```

### 5.2 Reverse

```text
Find Original Transaction
          |
          v
Validate Reversal Eligibility
          |
          v
Create Reversal Header
          |
          v
Create Opposite Ledger Entries
          |
          v
Commit Atomically
```

The original transaction remains posted and auditable.

### 5.3 Revise

A revision consists of:

1. Validate the original transaction.
2. Create a reversal.
3. Create the replacement transaction.
4. Create a revision audit record.
5. Commit all operations atomically.

If any step fails, the entire database operation must roll back.

## 6. Constraints and Indexes

Required database protections:

- Primary keys on all entities.
- Foreign keys on relational references.
- Unique email per user.
- Unique session token hash.
- Unique idempotency key per user.
- Unique reversal reference.
- Positive nominal transaction amounts.
- Non-zero ledger entries.
- Valid transaction and category types.
- Valid ownership relationships.

Recommended indexes:

| Table | Index |
|---|---|
| accounts | user_id |
| categories | user_id, category_type |
| transactions | user_id, transaction_date |
| transactions | user_id, idempotency_key UNIQUE |
| transaction_entries | transaction_id |
| transaction_entries | account_id |
| transaction_revisions | original_transaction_id |
| quick_add_presets | user_id, sort_order |
| auth_sessions | token_hash UNIQUE |
| auth_sessions | user_id, expires_at |
| sync_devices | user_id |
| sync_events | user_id, id |

## 7. Data Integrity Rules

1. Financial transactions must use database transactions.
2. Ledger entries must never be independently modified after posting.
3. Transfers must create balanced account movements.
4. Reversals must create compensating movements.
5. Account ownership must be checked before every financial operation.
6. Category ownership and category type must be validated.
7. Account archival must preserve historical records.
8. Opening balance changes after activity require adjustment entries.
9. Idempotency must prevent duplicate financial operations.
10. Failed operations must not leave partial ledger records.

## 8. SQLite and PostgreSQL Compatibility

The application uses SQLite during local development where supported and PostgreSQL in production.

Compatibility requirements:

- Use SQLAlchemy UUID abstractions.
- Use SQLAlchemy timezone-aware datetime types.
- Use portable JSON types where required.
- Use BIGINT for financial amounts.
- Avoid database-specific SQL unless explicitly documented.
- Test constraints and transaction behavior against both databases.

PostgreSQL remains the production authority.

## 9. Migration Strategy

Alembic manages schema migrations.

Rules:

1. Every schema change requires a migration.
2. Migrations must be reviewed before production deployment.
3. Existing financial data must be preserved.
4. Destructive migrations require explicit approval and backup.
5. Migration rollback must be considered.
6. Production migrations must be tested before deployment.

## 10. Implementation Notes

The schema defines the initial logical database design.

Before implementation, the following must be enforced in service logic and database constraints where possible:

- A transfer must have exactly two ledger entries.
- Transfer entries must have equal absolute values and opposite signs.
- Income and expense must have valid account movements.
- A reversal must compensate for every original ledger entry.
- A transaction can only have one reversal.
- Reversal and replacement must be atomic.
- Transaction ownership must match every referenced account and category.
- Idempotency keys must be scoped to the authenticated user.

SQLite may not enforce every PostgreSQL constraint identically. Critical financial invariants therefore require automated tests.

---

**Document Status:** Approved Initial Database Design.
