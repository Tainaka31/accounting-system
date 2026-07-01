# Table Design

Last updated: 2026-06-30

## Overview

This document describes the current database schema implemented by the SQLAlchemy models under `app/models`.

The system is multi-company by design. Company-scoped tables place `company_code` first in the model definition and use indexes whose leading column is `company_code` where company-scoped processing is expected.

## Entity Relationship Summary

```text
companies.code
  ├─ users.company_code
  └─ transactions.company_code

users.id
  ├─ transactions.created_by
  ├─ transactions.updated_by
  └─ audit_logs.user_id
```

## companies

Company master table.

| No. | Column | Type | Nullable | Key / Index | Default | Description |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | code | VARCHAR(32) | No | PK, index |  | Company code |
| 2 | name | VARCHAR(120) | No |  |  | Company name |
| 3 | created_at | TIMESTAMP WITH TIME ZONE | No |  | now() | Created timestamp |

## users

Login user table. Users belong to exactly one company. Client requests do not specify company code directly; the authenticated user's company code is used by the application.

| No. | Column | Type | Nullable | Key / Index | Default | Description |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | company_code | VARCHAR(32) | No | FK, index, unique pair |  | Company code. FK to `companies.code` |
| 2 | id | INTEGER | No | PK | auto | User ID |
| 3 | email | VARCHAR(255) | No | index, unique pair |  | Login email address |
| 4 | full_name | VARCHAR(120) | No |  |  | User display name |
| 5 | role | VARCHAR(32) | No |  | viewer | Role: `admin`, `accountant`, `viewer` |
| 6 | hashed_password | VARCHAR(255) | No |  |  | Password hash |
| 7 | is_active | BOOLEAN | No |  | true | Active flag |
| 8 | created_at | TIMESTAMP WITH TIME ZONE | No |  | now() | Created timestamp |

### Constraints

| Name | Type | Columns |
| --- | --- | --- |
| users_pkey | Primary key | id |
| uq_users_company_email | Unique | company_code, email |
| users_company_code_fkey | Foreign key | company_code -> companies.code |

### Indexes

| Name | Columns | Purpose |
| --- | --- | --- |
| ix_users_company_code | company_code | Company-scoped user lookup |
| ix_users_email | email | Login lookup |
| uq_users_company_email | company_code, email | Duplicate email prevention within company |

## transactions

Business transaction table. Users enter business purpose instead of debit/credit journal entries.

| No. | Column | Type | Nullable | Key / Index | Default | Description |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | company_code | VARCHAR(32) | No | FK, index |  | Company code. FK to `companies.code` |
| 2 | id | INTEGER | No | PK | auto | Transaction ID |
| 3 | occurred_on | DATE | No | index |  | Transaction date |
| 4 | purpose | VARCHAR(32) | No | index |  | Purpose: `sale`, `purchase`, `payroll`, `expense`, `receipt`, `payment`, `transfer`, `adjustment` |
| 5 | amount | NUMERIC(14, 2) | No |  |  | Transaction amount |
| 6 | tax_rate | NUMERIC(5, 2) | No |  | 0 | Tax rate percentage |
| 7 | counterparty | VARCHAR(160) | Yes |  |  | Counterparty |
| 8 | category | VARCHAR(80) | Yes |  |  | Business category |
| 9 | description | TEXT | Yes |  |  | Description / memo |
| 10 | created_by | INTEGER | Yes | FK |  | Creator user ID. FK to `users.id` |
| 11 | updated_by | INTEGER | Yes | FK |  | Last updater user ID. FK to `users.id` |
| 12 | created_at | TIMESTAMP WITH TIME ZONE | No |  | now() | Created timestamp |
| 13 | updated_at | TIMESTAMP WITH TIME ZONE | No |  | now() | Updated timestamp |

### Constraints

| Name | Type | Columns |
| --- | --- | --- |
| transactions_pkey | Primary key | id |
| transactions_company_code_fkey | Foreign key | company_code -> companies.code |
| transactions_created_by_fkey | Foreign key | created_by -> users.id |
| transactions_updated_by_fkey | Foreign key | updated_by -> users.id |

### Indexes

| Name | Columns | Purpose |
| --- | --- | --- |
| ix_transactions_company_code | company_code | Company-scoped transaction lookup |
| ix_transactions_occurred_on | occurred_on | Date filtering |
| ix_transactions_purpose | purpose | Purpose filtering |
| ix_transactions_company_occurred_on | company_code, occurred_on | Monthly/company-scoped reporting and listing |
| ix_transactions_company_purpose | company_code, purpose | Company-scoped purpose aggregation/filtering |

## audit_logs

Audit log table. Authenticated operations and important business operations are recorded.

| No. | Column | Type | Nullable | Key / Index | Default | Description |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | company_code | VARCHAR(32) | No | index |  | Company code |
| 2 | id | INTEGER | No | PK | auto | Audit log ID |
| 3 | user_id | INTEGER | Yes | FK |  | Acting user ID. FK to `users.id` |
| 4 | action | VARCHAR(32) | No |  |  | Action name, e.g. `login`, `request`, `create`, `update`, `delete` |
| 5 | resource_type | VARCHAR(80) | No |  |  | Target resource type |
| 6 | resource_id | VARCHAR(80) | Yes |  |  | Target resource ID |
| 7 | method | VARCHAR(12) | No |  |  | HTTP method |
| 8 | path | VARCHAR(500) | No |  |  | Request path |
| 9 | status_code | INTEGER | No |  |  | HTTP status code |
| 10 | detail | TEXT | Yes |  |  | Additional detail |
| 11 | created_at | TIMESTAMP WITH TIME ZONE | No |  | now() | Created timestamp |

### Constraints

| Name | Type | Columns |
| --- | --- | --- |
| audit_logs_pkey | Primary key | id |
| audit_logs_user_id_fkey | Foreign key | user_id -> users.id |

### Indexes

| Name | Columns | Purpose |
| --- | --- | --- |
| ix_audit_logs_company_code | company_code | Company-scoped audit lookup |
| ix_audit_logs_company_created_at | company_code, created_at | Company-scoped audit timeline |
| ix_audit_logs_company_user | company_code, user_id | User audit lookup within company |

## Notes For Existing Databases

SQLAlchemy `create_all` does not reorder columns or alter indexes for tables that already exist. If this schema is applied to an existing development PostgreSQL volume, recreate the volume or prepare a migration that rebuilds affected tables and creates the listed indexes.
