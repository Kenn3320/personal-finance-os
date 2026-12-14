# Personal Finance OS — API Specification

**Version:** 1.0
**Status:** Approved — Initial API Contract
**Base URL:** `/api/v1/`
**Protocol:** HTTPS
**Format:** JSON
**Authentication:** Session-Based Authentication

---

## 1. API Design Principles

1. All API endpoints use the `/api/v1/` prefix.
2. Request and response bodies use JSON.
3. Financial amounts use integer IDR values.
4. All timestamps use ISO 8601 with timezone information.
5. Authentication is required unless explicitly stated otherwise.
6. User ownership must be validated on every protected resource.
7. Financial operations must be atomic.
8. Transaction creation must support idempotency.
9. Errors must use consistent response structures.
10. API changes must preserve compatibility or increment the API version when necessary.

## 2. Base Response Structure

Successful responses should use consistent JSON structures.

Example:

```json
{
  "data": {
    "id": "uuid",
    "amount": 15000
  },
  "meta": null
}
```

List response:

```json
{
  "data": [],
  "meta": {
    "next_cursor": null,
    "has_more": false
  }
}
```

Error response:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request data",
    "details": []
  }
}
```

The exact schema must be implemented through Pydantic response models.

## 3. Authentication

### 3.1 Login

`POST /api/v1/auth/login`

Request:

```json
{
  "email": "user@example.com",
  "password": "password"
}
```

Response:

```json
{
  "data": {
    "user": {
      "id": "uuid",
      "email": "user@example.com"
    },
    "expires_at": "2026-12-16T00:00:00Z"
  }
}
```

The server issues a secure session cookie.

For Web:
- HttpOnly.
- Secure in production.
- Appropriate SameSite policy.
- CSRF protection for state-changing requests.

For Android:
- Use a secure session credential mechanism.
- Never store credentials in plain text.

The example password above is illustrative only. Never use it as a real credential.

### 3.2 Current User

`GET /api/v1/auth/me`

Returns the authenticated user's profile.

### 3.3 Logout

`POST /api/v1/auth/logout`

Revokes the active session.

### 3.4 Session Refresh

`POST /api/v1/auth/refresh`

Refreshes a valid session according to the configured session policy.

Expired or revoked sessions must be rejected.

## 4. Accounts

### 4.1 List Accounts

`GET /api/v1/accounts`

Returns all active accounts owned by the authenticated user.

Optional query parameters:

- `include_archived`: boolean.

### 4.2 Create Account

`POST /api/v1/accounts`

Request:

```json
{
  "name": "Cash",
  "account_type": "cash",
  "opening_balance": 500000,
  "currency": "IDR"
}
```

### 4.3 Get Account

`GET /api/v1/accounts/{account_id}`

Returns account information and current balance.

### 4.4 Update Account

`PATCH /api/v1/accounts/{account_id}`

Updates editable account metadata.

Opening balance must not be silently changed after financial activity exists.

### 4.5 Archive Account

`POST /api/v1/accounts/{account_id}/archive`

Archives the account without deleting historical financial records.

### 4.6 Account Balance

`GET /api/v1/accounts/{account_id}/balance`

Response:

```json
{
  "data": {
    "account_id": "uuid",
    "opening_balance": 500000,
    "current_balance": 485000,
    "currency": "IDR"
  }
}
```

## 5. Categories

### 5.1 List Categories

`GET /api/v1/categories`

Optional query parameters:

- `type`: income or expense.
- `include_archived`: boolean.

### 5.2 Create Category

`POST /api/v1/categories`

Request:

```json
{
  "name": "Makan",
  "category_type": "expense"
}
```

### 5.3 Update Category

`PATCH /api/v1/categories/{category_id}`

Updates category metadata.

### 5.4 Archive Category

`POST /api/v1/categories/{category_id}/archive`

Historical transactions must retain their category references.

## 6. Transactions

### 6.1 List Transactions

`GET /api/v1/transactions`

Optional query parameters:

- `account_id`
- `category_id`
- `type`
- `status`
- `start_date`
- `end_date`
- `limit`
- `cursor`

The API must return only records belonging to the authenticated user.

### 6.2 Get Transaction

`GET /api/v1/transactions/{transaction_id}`

Returns transaction details and associated ledger entries.

### 6.3 Create Income

`POST /api/v1/transactions`

Request:

```json
{
  "transaction_type": "income",
  "account_id": "uuid",
  "category_id": "uuid",
  "amount": 100000,
  "transaction_date": "2026-12-15T10:00:00+07:00",
  "note": "Allowance",
  "idempotency_key": "uuid"
}
```

### 6.4 Create Expense

`POST /api/v1/transactions`

Request:

```json
{
  "transaction_type": "expense",
  "account_id": "uuid",
  "category_id": "uuid",
  "amount": 15000,
  "transaction_date": "2026-12-15T12:00:00+07:00",
  "note": "Lunch",
  "idempotency_key": "uuid"
}
```

### 6.5 Create Transfer

`POST /api/v1/transactions`

Request:

```json
{
  "transaction_type": "transfer",
  "source_account_id": "uuid",
  "destination_account_id": "uuid",
  "amount": 50000,
  "transaction_date": "2026-12-15T13:00:00+07:00",
  "note": "Cash to GoPay",
  "idempotency_key": "uuid"
}
```

The backend creates two corresponding ledger entries atomically.

### 6.6 Create Balance Adjustment

`POST /api/v1/transactions`

Request:

```json
{
  "transaction_type": "adjustment",
  "account_id": "uuid",
  "amount_delta": -5000,
  "transaction_date": "2026-12-15T14:00:00+07:00",
  "note": "Balance reconciliation",
  "idempotency_key": "uuid"
}
```

The adjustment amount is signed:
- Positive means increase.
- Negative means decrease.

The backend must convert the signed adjustment into a valid transaction header and ledger entry.

### 6.7 Reverse Transaction

`POST /api/v1/transactions/{transaction_id}/reverse`

Request:

```json
{
  "reason": "Incorrect transaction",
  "idempotency_key": "uuid"
}
```

Creates compensating ledger entries.

The original transaction remains auditable.

### 6.8 Revise Transaction

`POST /api/v1/transactions/{transaction_id}/revise`

Request:

```json
{
  "replacement": {
    "transaction_type": "expense",
    "account_id": "uuid",
    "category_id": "uuid",
    "amount": 20000,
    "transaction_date": "2026-12-15T12:00:00+07:00",
    "note": "Corrected lunch amount"
  },
  "reason": "Incorrect amount",
  "idempotency_key": "uuid"
}
```

The backend must atomically:
1. Validate the original transaction.
2. Reverse the original transaction.
3. Create the replacement transaction.
4. Create a revision audit record.

If any operation fails, the entire operation must roll back.

## 7. Quick Add Presets

### 7.1 List Presets

`GET /api/v1/quick-add`

Returns active Quick Add presets.

### 7.2 Create Preset

`POST /api/v1/quick-add`

Request:

```json
{
  "name": "Makan 15K",
  "amount": 15000,
  "category_id": "uuid",
  "default_account_id": "uuid"
}
```

### 7.3 Update Preset

`PATCH /api/v1/quick-add/{preset_id}`

Updates preset configuration.

### 7.4 Execute Preset

`POST /api/v1/quick-add/{preset_id}/execute`

Request:

```json
{
  "account_id": "uuid",
  "transaction_date": "2026-12-15T12:00:00+07:00",
  "idempotency_key": "uuid"
}
```

The backend creates a normal expense transaction using the preset configuration.

If `account_id` is omitted, use the preset's default account.

The transaction must be recorded using the same financial validation and ledger processing as a regular expense.

## 8. Dashboard

### 8.1 Dashboard Summary

`GET /api/v1/dashboard/summary`

Returns:
- Total account balances.
- Total income for the selected period.
- Total expenses for the selected period.
- Net cash movement.
- Account count.

Optional query parameters:

- `start_date`
- `end_date`

### 8.2 Recent Transactions

`GET /api/v1/dashboard/recent-transactions`

Returns recent posted transactions.

### 8.3 Category Breakdown

`GET /api/v1/dashboard/category-breakdown`

Returns expense totals grouped by category.

Optional query parameters:

- `start_date`
- `end_date`

Reversal effects must be reflected correctly in financial reports.

## 9. Reports

### 9.1 Weekly Report

`GET /api/v1/reports/weekly`

Returns:
- Total income.
- Total expenses.
- Net movement.
- Daily breakdown.

### 9.2 Monthly Report

`GET /api/v1/reports/monthly`

Returns:
- Total income.
- Total expenses.
- Net movement.
- Category breakdown.
- Account breakdown.

### 9.3 Category Report

`GET /api/v1/reports/categories`

Returns financial totals grouped by category.

### 9.4 Account Report

`GET /api/v1/reports/accounts`

Returns account-level movements for a selected period.

Report calculations must use posted financial movements and correctly account for reversals.

## 10. Balance Reconciliation

`POST /api/v1/accounts/{account_id}/reconcile`

Request:

```json
{
  "actual_balance": 480000,
  "transaction_date": "2026-12-15T18:00:00+07:00",
  "note": "Manual balance reconciliation",
  "idempotency_key": "uuid"
}
```

The backend:
1. Retrieves the current calculated balance.
2. Compares it with the actual balance.
3. Calculates the difference.
4. Creates an adjustment transaction if required.
5. Returns the updated balance.

If there is no difference, no adjustment transaction is created.

The operation must be atomic.

## 11. Synchronization

### 11.1 Register Device

`POST /api/v1/sync/devices`

Registers an Android or Web synchronization device.

### 11.2 Push Changes

`POST /api/v1/sync/push`

Request:

```json
{
  "device_id": "uuid",
  "changes": [
    {
      "entity_type": "transaction",
      "entity_id": "uuid",
      "idempotency_key": "uuid",
      "payload": {
        "transaction_type": "expense",
        "account_id": "uuid",
        "category_id": "uuid",
        "amount": 15000,
        "transaction_date": "2026-12-15T12:00:00+07:00"
      }
    }
  ]
}
```

Response:

```json
{
  "data": {
    "accepted": [],
    "duplicates": [],
    "rejected": []
  }
}
```

Requirements:

- Each change is processed independently.
- One failed change must not invalidate unrelated valid changes.
- Accepted changes must be committed atomically.
- Duplicate requests must not create duplicate financial records.
- Rejected changes must include a clear error code.
- Failed local operations remain queued on Android.

### 11.3 Pull Changes

`GET /api/v1/sync/pull`

Query parameters:

- `cursor`
- `limit`

Returns incremental server-side changes and a new opaque cursor.

The cursor must only advance after successful local application.

### 11.4 Sync Status

`GET /api/v1/sync/status`

Returns:
- Device registration status.
- Last successful synchronization.
- Pending server-side changes.
- Synchronization health.

## 12. HTTP Status Codes

| Status | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 204 | Successful request without response body |
| 400 | Invalid request |
| 401 | Unauthenticated |
| 403 | Forbidden |
| 404 | Resource not found |
| 409 | Conflict or idempotency mismatch |
| 422 | Validation error |
| 429 | Rate limit exceeded |
| 500 | Internal server error |
| 503 | Service unavailable |

## 13. Error Codes

Standard error codes:

- AUTHENTICATION_REQUIRED
- INVALID_CREDENTIALS
- SESSION_EXPIRED
- RESOURCE_NOT_FOUND
- ACCOUNT_NOT_OWNED
- CATEGORY_NOT_OWNED
- INVALID_TRANSACTION
- INVALID_AMOUNT
- INSUFFICIENT_DATA
- IDEMPOTENCY_CONFLICT
- TRANSACTION_ALREADY_REVERSED
- TRANSACTION_NOT_REVERSIBLE
- SYNC_CONFLICT
- VALIDATION_ERROR
- INTERNAL_ERROR

Error messages must not expose internal stack traces or sensitive information.

## 14. API Security Requirements

- All protected endpoints require authentication.
- Every resource must be scoped to the authenticated user.
- Input validation is mandatory.
- Rate limiting applies to authentication endpoints.
- HTTPS is mandatory in production.
- Secrets must be stored in environment variables or secure secret storage.
- Web cookie authentication must include CSRF protection.
- CORS must allow only explicitly configured origins.
- Sensitive credentials must never appear in logs.
- Financial operations must use database transactions.

## 15. API Testing Requirements

Required automated tests:

1. Successful login and logout.
2. Unauthorized access rejection.
3. Account ownership validation.
4. Income balance calculation.
5. Expense balance calculation.
6. Transfer balance integrity.
7. Balance adjustment.
8. Transaction reversal.
9. Transaction revision atomicity.
10. Duplicate idempotency request.
11. Idempotency key reused with different payload.
12. Quick Add execution.
13. Balance reconciliation.
14. Sync push partial failures.
15. Sync pull cursor behavior.
16. Report calculations after reversals.

---

**Document Status:** Approved Initial API Specification.
