# Data model

This file defines the tables, columns, constraints and indexes. The SQLAlchemy models and Alembic migrations must match this file.

## Data classification

> **APPLICATION STUB.** Complete this section before any table holding business data is created.

| Item | Application value |
|---|---|
| Highest classification of data held | {for example Public, Internal, Confidential} |
| Personal information held | {categories, or "none"} |
| Data owner | {business role} |
| Retention and disposal | {period and method, by record type} |

Per table, record the classification and whether the table holds personal information in the table block below.

**Rules, for every application:**

- **Only synthetic data enters the repository.** This includes tests, fixtures, seed scripts, schema migrations, examples, documentation and screenshots. Synthetic data is invented, not derived from, anonymised from or sampled from real records.
- Real data is held only in deployed databases, and copied between environments only as the data owner approves.
- Personal information is collected only where a requirement needs it.
- Personal information is never written to logs ([99-generation-rules.md](99-generation-rules.md#secrets-and-data)). It may be held in audit records, which sit in the same database with the same controls ([31-audit.md](31-audit.md#personal-information-in-audit-records)).
- Corrections and disposal of personal information follow the legislation and policies the application team identifies in [02-requirements.md](02-requirements.md#regulatory-and-compliance-requirements), using the reason codes in [31-audit.md](31-audit.md#reason-codes).

## Conventions

| Concern | Convention |
|---|---|
| Primary keys | `UUID`, default `gen_random_uuid()`. The model also generates the key in Python and marks it as the insert sentinel (`mapped_column(..., default=uuid.uuid4, insert_sentinel=True)`), so rows added together are inserted in batches rather than one statement each. The tests check every model with the API platform's `keys_without_insert_sentinel` (`ai_app_platform.schema_checks`, from 0.10.0) |
| Timestamps | `TIMESTAMPTZ`, stored in UTC. Every table has `created_at` and `updated_at`, both set by the server when the row is created, default `now()`. `updated_at` is set again on every change, so a row never changed has `updated_at` equal to `created_at` ([NFR-DAT-01](02-requirements.md#nfr-dat-01-change-stamps)). |
| Decimal values | `NUMERIC(p, s)`, with the precision and scale of the field's `DecimalString` ([21-api.md](21-api.md#decimal-values)), and `Numeric(p, s, asdecimal=True)` in the model. Never `REAL` or `DOUBLE PRECISION`, which lose digits |
| Calendar dates | `DATE` for a date with no time of day, such as a due date. Never stored as a timestamp at midnight. |
| Soft delete | `deleted_at TIMESTAMPTZ NULL`, the only deletion column. Audited records are not hard-deleted. Who deleted a record and why, its reason code and reason text, are on the deletion's audit record ([31-audit.md](31-audit.md)), never in columns such as `deleted_by` or `deletion_reason`, which would record them twice |
| Documents | `JSONB` only |
| Enumerations | `VARCHAR` with a `CHECK` constraint matching the Python `StrEnum` values, for a set of values the code gives each its own behaviour ([Enumerations](#enumerations)) |
| Foreign keys | Every foreign key column has an index, `ix_{table}_{column}`, unless it is the leading column of another index or unique constraint. PostgreSQL does not create one, and without it every lookup of the rows that refer to a record scans the table. The tests check the migrated database with the API platform's `foreign_keys_without_index` |
| Concurrency | A `version INTEGER` column for optimistic locking where records are edited concurrently. A rule that spans rows also locks the rows it reads ([99-generation-rules.md](99-generation-rules.md#concurrency)) |
| History | Records whose full history is needed also keep a revision table (`{table}_revisions`) holding each prior state |
| Rule configuration | Versioned rows; an outcome column is stored with a reference to the configuration version. A version is never changed or deleted (see Privileges) |
| Naming | Tables plural `snake_case`; columns `snake_case`; constraints `ck_{table}_{rule}`, `uq_{table}_{columns}`, `fk_{table}_{column}`; indexes `ix_{table}_{columns}` |
| Constraints in the models | Every check and unique constraint a migration creates is in the models too, by the same name, with `postgresql_nulls_not_distinct=True` where the migration makes it `NULLS NOT DISTINCT`. Alembic's `compare_metadata` leaves both out, so the tests check the migrated database with the API platform's `constraints_not_matching` (`ai_app_platform.schema_checks`, from 0.15.0) as well |
| Migrations | One Alembic revision per logical change. Shipped migrations are never edited or squashed. The one exception: while nothing has been deployed, the owner may decide to replace the migrations with one baseline that creates the wanted schema, recorded as a decision in the delivery plan with how local data is rebuilt. It is never done without that decision, and Claude asks rather than proposing it as part of other work ([CLAUDE.md](../CLAUDE.md#stop-rules)) |
| Privileges | Migrations run as the migrator user and grant the runtime user `SELECT`, `INSERT`, `UPDATE` and `DELETE` on application tables, and only `INSERT` and `SELECT` on `audit_records`. A table of records that are never changed or deleted is append-only (`SELECT` and `INSERT`), or read-only (`SELECT`) while only migrations write it, so the database refuses a change as well as the service. Configuration versions are the usual case. `grant_runtime`'s `access` argument sets this ([20-api-scaffold.md](20-api-scaffold.md#directory-structure)) |

## Template tables

The template provides two tables, defined by the API platform package. The application's first migration creates them by calling `create_platform_tables(entity_types=[...])` from `ai_app_platform.migrations`, with the entity types it audits, then `add_platform_change_stamps()`, which gives `audit_records` its `updated_at` ([NFR-DAT-01](02-requirements.md#nfr-dat-01-change-stamps)); an audit record is never changed, so the two stay equal. It then calls `add_platform_session_issuer_and_tenant()`, which gives `auth_sessions` its `issuer` and `tenant`. Its models attach the same entity-type check to the platform's model. Their core columns are not changed.

**`audit_records`** holds the audit trail, with the fields in [31-audit.md](31-audit.md#audit-record-fields). Applications extend the permitted `entity_type` and `action` values.

**`auth_sessions`** holds web sign-in sessions ([50-auth.md](50-auth.md#web-sign-in-the-api-as-backend-for-frontend)):

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | UUID | No | Primary key |
| `token_hash` | BYTEA | No | SHA-256 of the cookie value; unique |
| `csrf_token` | VARCHAR(64) | No | Returned by `GET /api/auth/session` |
| `provider` | VARCHAR | No | `internal` or `external`. Version 0.1 of the package permits `internal` only (the standard's work plan item F03.5) |
| `subject` | VARCHAR | No | The claim named by `AUTH_SUBJECT_CLAIM` |
| `actor_type` | VARCHAR | No | `internal` or `external` |
| `display_name` | VARCHAR | Yes | |
| `roles` | JSONB | No | Permissions at sign-in, from the token's `roles` claim |
| `issuer` | VARCHAR | Yes | The ID token's validated issuer. Empty for a session made before API platform 0.13.0 |
| `tenant` | VARCHAR | Yes | The ID token's tenant (`tid`), where it names one |
| `created_at` | TIMESTAMPTZ | No | |
| `updated_at` | TIMESTAMPTZ | No | |
| `last_used_at` | TIMESTAMPTZ | No | |
| `expires_at` | TIMESTAMPTZ | No | Sign-in time plus `SESSION_MAX_HOURS` |

It holds personal information (the subject and display name), under the same controls as the rest of the database. A scheduled job deletes expired rows.

The application also creates **`reason_codes`**, the reference list of reason codes ([31-audit.md](31-audit.md#reason-codes)). Its first migration creates the table and adds the starter codes:

| Column | Type | Null | Notes |
|---|---|---|---|
| `id` | UUID | No | Primary key |
| `code` | VARCHAR(50) | No | Unique. The value written to `audit_records.reason_code` |
| `name` | VARCHAR | No | Shown to the person choosing a reason |
| `use` | TEXT | No | When the code applies |
| `reason_text_rule` | VARCHAR(20) | No | Whether a correction with this code gives reason text: `mandatory`, `optional` or `not_applicable` ([31-audit.md](31-audit.md#reason-codes)). Check constraint `ck_reason_codes_reason_text_rule` |
| `version` | INTEGER | No | Optimistic locking ([AR-21](23-application-rules.md#ar-21)) |
| `created_at` | TIMESTAMPTZ | No | |
| `updated_at` | TIMESTAMPTZ | No | |
| `deleted_at` | TIMESTAMPTZ | Yes | Set when the code is withdrawn (AR-23), and cleared when it is restored |

Constraints: `uq_reason_codes_code`, unique on `code` across all codes, withdrawn ones included, so an audit record's code always names one entry; `ck_reason_codes_code_format`, `code ~ '^[a-z][a-z0-9_]{1,49}$'`; and `ck_reason_codes_reason_text_rule`. A code's value never changes once added. The runtime user reads and writes the table, as people with the permission maintain it through the API ([50-auth.md](50-auth.md#template-permissions)).

## Record access for external users

> **APPLICATION STUB.** If external users can call the API, define which records they can see and how the application decides, and record it as requirements in [02-requirements.md](02-requirements.md). Delete this section if the application has no external users.

Permissions set which operations an external user may call. They do not set which records the user can see, so each application with external users defines that here. The API enforces it in the service layer ([50-auth.md](50-auth.md#authorisation)).

## Tables

> **APPLICATION STUB.** Document every table before it is created.

Document related tables together as a group, and break a group that is still too large to read into sub-groups. Each group or sub-group opens with its own Mermaid entity relationship diagram of its tables, laid out with ELK, followed by a table of its relationships to tables in other groups. There is never one diagram of the whole model, and a diagram shows only documented tables. Entity diagrams belong here rather than in the glossary, where each entry states its relationships in words.

```
### {table_name}

**Requirements:** {requirement IDs}
**Purpose:** {one line}
**Classification:** {classification}; personal information: {yes or no}

| Column | Type | Null | Default | Notes |
|---|---|---|---|---|
| id | UUID | No | gen_random_uuid() | Primary key |
| created_at | TIMESTAMPTZ | No | now() | |
| updated_at | TIMESTAMPTZ | No | now() | |

**Constraints:** {list}
**Indexes:** {list}
**Relationships:** {column} references {table}.{column}
```

## Enumerations

A set of values is reference data unless the code gives each value its own behaviour. A value that is only a label or a classification, which no code branches on, is held in a reference list, even when the list holds one entry, so the business can add one without a release ([AR-02](23-application-rules.md#ar-02)). A value the code branches on is an enumeration, because an entry the business added would have no behaviour, and adding one is a code change. Where both apply, the entries are reference data and each holds an enumerated classification that the code branches on, such as inspection types that each hold a category.

Every `StrEnum` in `apps/api/domain/enums.py` is listed here with its values and why it is an enumeration rather than reference data, such as each value being a state whose transitions the code enforces, or a path the code takes. A set no code branches on has no such reason, and is a reference list instead. A change to the values updates the `CHECK` constraint in the same migration.

| Enumeration | Values | Why it is an enumeration |
|---|---|---|
| `ReasonTextRule` | `mandatory`, `optional`, `not_applicable` | The reason check treats each value its own way |

Every application has `ReasonTextRule`, which each reason code holds, so the codes are reference data holding an enumerated classification. The application adds a row for each of its own enumerations.
