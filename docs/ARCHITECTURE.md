# Personal Finance OS — System Architecture

**Version:** 1.0
**Status:** Approved
**Architecture Pattern:** Modular Monolith
**API Style:** REST
**API Version:** /api/v1/

---

## 1. Architecture Overview

Personal Finance OS uses a centralized backend architecture.

Android and Web clients communicate with one FastAPI backend through HTTPS REST APIs.

Neither client directly accesses the production database.

The backend owns:
- Authentication and authorization.
- Financial business logic.
- Account balance calculations.
- Transaction processing.
- Ledger integrity.
- Data synchronization.
- Reporting.

Android additionally maintains a local database to support offline-first transaction recording.

## 2. High-Level System Architecture

```text
                  ANDROID CLIENT
              Kotlin + Jetpack Compose
                       |
             Room Local Database
                       |
                WorkManager Sync
                       |
                       |
                       v
                 HTTPS REST API
                  /api/v1/
                       |
                       |
              FASTAPI BACKEND
                       |
          +------------+------------+
          |            |            |
       Routers       Services    Repositories
          |            |            |
          +------------+------------+
                       |
                SQLAlchemy 2.0
                       |
                       v
               POSTGRESQL DATABASE


                    WEB CLIENT
                Next.js + TypeScript
                       |
                  HTTPS REST API
                       |
                  FastAPI Backend
```

## 3. Technology Stack

### 3.1 Web Application

Technology:
- Next.js.
- TypeScript.
- Tailwind CSS.

Responsibilities:
- Dashboard.
- Account management.
- Transaction management.
- Quick Add interface.
- Reports.
- Balance reconciliation.
- Authentication interface.

The Web client communicates exclusively through the backend API.

Full offline web functionality is outside the initial MVP.

### 3.2 Android Application

Technology:
- Kotlin.
- Jetpack Compose.
- Room.
- WorkManager.
- Native Android App Widget APIs.

Responsibilities:
- Transaction recording.
- Account management.
- Local financial data persistence.
- Offline transaction capture.
- Background synchronization.
- Home Screen Widget.
- Quick Add functionality.

Room is the local persistence layer.

Transactions must be committed locally before synchronization is scheduled.

### 3.3 Backend

Technology:
- Python.
- FastAPI.
- SQLAlchemy 2.0.
- Alembic.
- Pydantic.

Responsibilities:
- REST API.
- Authentication.
- Authorization.
- Account management.
- Transaction processing.
- Ledger operations.
- Balance calculations.
- Synchronization.
- Reporting.

The backend follows a modular monolith architecture.

### 3.4 Database

Development:
- SQLite where supported.

Production:
- PostgreSQL.

ORM:
- SQLAlchemy 2.0.

Migration:
- Alembic.

Financial amounts use integer IDR values.

Floating-point values are prohibited for financial calculations.

## 4. Backend Internal Architecture

The backend separates responsibilities into distinct layers.

### 4.1 Routers

Location:
`backend/app/routers/`

Responsibilities:
- Define API endpoints.
- Validate request and response schemas.
- Apply authentication and authorization dependencies.
- Call service-layer operations.
- Return standardized responses.

Routers must not contain complex financial business logic.

### 4.2 Services

Location:
`backend/app/services/`

Responsibilities:
- Execute business rules.
- Process financial transactions.
- Calculate balances.
- Validate account ownership.
- Perform atomic financial operations.
- Coordinate repository operations.
- Handle transaction reversals and revisions.

Financial business logic belongs in the service layer.

### 4.3 Repositories

Location:
`backend/app/repositories/`

Responsibilities:
- Database queries.
- Data persistence.
- Entity retrieval.
- Ledger entry retrieval.
- Account and transaction data access.

Repositories separate persistence logic from business logic.

### 4.4 Models

Location:
`backend/app/models/`

Responsibilities:
- SQLAlchemy database models.
- Table relationships.
- Constraints.
- Indexes.
- Data persistence definitions.

### 4.5 Schemas

Location:
`backend/app/schemas/`

Responsibilities:
- Pydantic request schemas.
- Response schemas.
- Input validation.
- API data contracts.

### 4.6 Core

Location:
`backend/app/core/`

Responsibilities:
- Authentication.
- Security configuration.
- Shared dependencies.
- Application-wide settings.
- Error handling.

## 5. Financial Data Architecture

The application uses a ledger-based account balance model.

Account balance is calculated using:

`Opening Balance + Sum of Posted Ledger Entries`

Rules:

1. Posted ledger entries are immutable.
2. Income increases the selected account balance.
3. Expenses decrease the selected account balance.
4. Transfers decrease the source account and increase the destination account.
5. Balance adjustments create explicit financial entries.
6. Reversals create compensating ledger entries.
7. Historical transactions must remain auditable.

All related financial database operations must be atomic.

The MVP uses an account movement ledger, not a complete general-purpose double-entry accounting system.

## 6. Transaction Processing Architecture

A financial transaction consists of:

- Transaction header.
- Transaction entries.
- Revision history.
- Synchronization metadata.

The transaction service validates:
- Account ownership.
- Transaction type.
- Amount.
- Category compatibility.
- Source and destination accounts.
- Idempotency key.

Transfers must create two corresponding account movements.

Corrections must use reversal and replacement operations.

Posted financial records must never be silently overwritten.

## 7. Android Offline-First Architecture

Android uses Room as its local database.

Local transaction flow:

```text
User Records Transaction
          |
          v
Validate Local Input
          |
          v
Save Transaction in Room
          |
          v
Add to Local Sync Queue
          |
          v
Schedule WorkManager
          |
          v
Check Network Availability
          |
     +----+----+
     |         |
  Offline    Online
     |         |
  Keep Queue   v
            Send API
               |
         Backend Validates
               |
         Database Commit
               |
         Sync Confirmation
               |
         Update Local State
```

Requirements:

- Local persistence happens before network synchronization.
- Failed sync operations remain queued.
- Retry operations must be idempotent.
- Synchronization must not duplicate financial records.
- Local and server records use stable UUID identifiers.

## 8. Synchronization Architecture

The synchronization system uses push and pull operations.

### 8.1 Push

Android sends locally queued changes to the backend.

The backend:
- Validates each item.
- Checks idempotency keys.
- Processes valid items independently.
- Returns accepted, duplicate, or rejected results.

Rejected or failed items remain available for retry or conflict resolution.

### 8.2 Pull

Android requests server-side changes using an opaque synchronization cursor.

The backend returns incremental updates.

The client applies changes locally and advances its cursor only after successful processing.

### 8.3 Idempotency

Each transaction uses a unique UUID and idempotency key.

Repeated requests must not create duplicate financial entries.

Reusing an idempotency key with a different payload must produce a conflict response.

### 8.4 Multi-Device Conflicts

Versioned updates are used to detect conflicting modifications.

Conflicts must be explicitly reported.

The system must not silently overwrite newer server-side data.

## 9. Authentication and Security Architecture

Authentication uses secure session-based authentication.

Backend requirements:
- Session-based login.
- Hashed session token storage.
- Secure logout.
- Authorization checks.
- Protected API routes.
- HTTPS in production.

Web requirements:
- Secure cookie handling.
- CSRF protection.
- Restricted CORS configuration.

Android requirements:
- Secure credential storage.
- Protected local application data.
- No credentials stored in source code.

Sensitive information such as PINs, OTPs, and passwords must never be collected through notification integration.

## 10. API Architecture

API base path:

`/api/v1/`

Main API modules:

- Authentication.
- Accounts.
- Categories.
- Transactions.
- Quick Add.
- Dashboard.
- Reports.
- Synchronization.

All clients communicate with the backend through REST APIs.

## 11. Deployment Architecture

Production components:

- Web application: Next.js hosting.
- Backend: FastAPI hosting.
- Database: Managed PostgreSQL.
- Communication: HTTPS REST API.

Deployment requirements:
- Persistent database storage.
- Environment-based configuration.
- Secure secret management.
- Database backups.
- Migration verification.
- Application health checks.

Development and production environments must remain separated.

## 12. Repository Structure

```text
personal-finance-os/
|
|-- android/
|   |-- app/
|   |-- README.md
|
|-- backend/
|   |-- app/
|   |   |-- core/
|   |   |-- models/
|   |   |-- schemas/
|   |   |-- routers/
|   |   |-- services/
|   |   |-- repositories/
|   |   |-- utils/
|   |   |-- config.py
|   |   |-- database.py
|   |   |-- main.py
|   |
|   |-- migrations/
|   |-- tests/
|   |-- requirements.txt
|
|-- web/
|   |-- app/
|   |-- components/
|   |-- hooks/
|   |-- lib/
|   |-- types/
|   |-- package.json
|
|-- docs/
|   |-- PRD.md
|   |-- ARCHITECTURE.md
|   |-- DATABASE_SCHEMA.md
|   |-- API_SPEC.md
|   |-- DEVELOPMENT_ROADMAP.md
|
|-- scripts/
|
|-- README.md
|-- PROGRESS.md
|-- DECISIONS.md
|-- KNOWN_ISSUES.md
|-- .gitignore
```

## 13. Architecture Principles

1. Financial correctness takes priority over convenience.
2. Backend is the authoritative source when online.
3. Android must support reliable offline transaction capture.
4. Financial operations must be atomic.
5. Posted ledger entries are immutable.
6. All financial values use integer IDR representation.
7. Synchronization must be idempotent.
8. Business logic must remain separate from API routing.
9. Database changes must use Alembic migrations.
10. Critical business logic requires automated tests.

---

**Document Status:** Approved System Architecture.
