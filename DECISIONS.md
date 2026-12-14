# Personal Finance OS — Architecture Decision Log

This document records important technical and product decisions.

## ADR-001: Modular Monolith

**Status:** Accepted

Use a modular monolith for the backend.

Reason:
- Easier development.
- Lower infrastructure complexity.
- Simpler debugging.
- Suitable for a single-user MVP.

## ADR-002: Unified Backend

**Status:** Accepted

Android and Web communicate with one FastAPI backend.

Neither client directly accesses the production database.

## ADR-003: PostgreSQL Production Database

**Status:** Accepted

PostgreSQL is the production database.

SQLite may be used for local backend development and isolated tests.

## ADR-004: Offline-First Android

**Status:** Accepted

Android uses Room as its local database.

WorkManager handles background synchronization.

## ADR-005: Ledger-Based Accounting

**Status:** Accepted

Account balances are calculated from opening balances and ledger entries.

Posted ledger entries are immutable.

## ADR-006: Integer Monetary Values

**Status:** Accepted

All IDR amounts use integer representation.

Floating-point calculations are prohibited for financial values.

## ADR-007: Idempotent Synchronization

**Status:** Accepted

Every transaction has a unique UUID and idempotency key.

Repeated synchronization must not create duplicate financial entries.

## ADR-008: Transaction Reversal

**Status:** Accepted

Posted transactions are corrected through reversal and replacement operations.

Financial history must remain auditable.

## ADR-009: Single-User MVP

**Status:** Accepted

The initial application is designed for one authorized user.

Database ownership and authorization checks must still be implemented.

## ADR-010: Native Android Widget

**Status:** Accepted

The Home Screen Widget is implemented natively using Android technology.

A web-based widget is not an acceptable replacement.

## ADR-011: GoPay Automation Deferred

**Status:** Accepted

GoPay Notification Listener is excluded from initial MVP.

Manual transaction recording is implemented first.

## ADR-012: Development Checkpoints

**Status:** Accepted

Every development session must update:
- PROGRESS.md
- DECISIONS.md when decisions change
- KNOWN_ISSUES.md when issues are discovered

Every completed milestone must have a Git checkpoint.

## Decision Change Policy

Any major architecture change must include:
1. Previous decision.
2. New decision.
3. Reason for change.
4. Impact on existing components.
5. Required migration or implementation work.
