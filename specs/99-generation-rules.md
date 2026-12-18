# Generation rules

These are the rules Claude must follow when generating code in this repository. They override any other guidance. Claude refuses work that would break them and says which rule applies.

## Working rules

### Must

- Read the relevant specifications before generating code.
- Follow the recognised practice of each technology used, as its own documentation sets it out: Python's PEP 8, the FastAPI, Pydantic and SQLAlchemy documentation, PostgreSQL's documentation, React's and TypeScript's documentation, Terraform's style conventions, and the OWASP Application Security Verification Standard. These rules add to that practice and never replace it. A departure from it is stated and justified in the change.
- Review each change against the [review checklist](#review-checklist) before reporting it done, and say in the report what the review found.
- Raise a gap or fix that would apply to every application built from the template in `ai-app-template`, as a platform fix is raised in `ai-app-platform`.
- Implement only the change asked for. Do not regenerate unaffected code or refactor unrelated areas.
- Update the specification that describes any behaviour changed, in the same change. If a change reveals a gap in a specification, raise it rather than filling it silently.
- Flag unknowns. If a specification is missing or ambiguous, ask rather than assume.
- List and justify any new library before adding it. Pin it in the lockfile.
- Add every new setting to the settings declaration ([20-api-scaffold.md](20-api-scaffold.md#settings)) and, if it is used locally, to `infra/local/.env.example`.

### Must not

- Generate domain code where the relevant specification is still a **APPLICATION STUB**. Ask for the specification to be written first.
- Resolve a decision the specifications leave open, or depart from a template specification, without an ADR in [adrs/](../adrs/).
- Create generic "update arbitrary fields" endpoints. Every change is an explicit operation.
- Add infrastructure the baseline does not include (caches, message brokers, tracing stacks, extra databases, reverse proxies) without an ADR.
- Write, copy or change code the platform packages provide ([10-architecture.md](10-architecture.md#platform-packages)). A fix or a missing feature is raised in `ai-app-platform` and reaches the application as a new version.

## Review checklist

These are the practices most often missed in this stack. A change is checked against every item that applies to it, as well as against the practice named in the [working rules](#must), which this list does not replace.

| Area | Check |
|---|---|
| Queries | Filtering, joins, counts, existence checks, ordering and row limits are done in the query ([Layers](#layers)). |
| Queries | No query runs once per row of another query's result (the N+1 pattern). Related rows are loaded by a join or in one query. |
| Queries | Every result a person or system can make large is paged, and every filter a list offers has an index that serves it. |
| Queries | Every value is a bound parameter ([AR-30](23-application-rules.md#ar-30)), and a rule that picks one record orders with a tie-break ([AR-24](23-application-rules.md#ar-24)). |
| Transactions | One change is one transaction, and the route owns it ([AR-20](23-application-rules.md#ar-20)). A check made before a write that a concurrent change could defeat is backed by a constraint or a lock ([AR-18](23-application-rules.md#ar-18)). |
| Errors | Every breach a request has is reported together ([AR-32](23-application-rules.md#ar-32)), and no failure is reported as a pass ([AR-45](23-application-rules.md#ar-45)). |
| Code | No dead code, no duplicated rule, and no rule outside the service that owns it. |
| Tests | Each rule's inputs are partitioned before its tests are written, by equivalence partitioning and boundary value analysis: valid and invalid values, each side of every boundary, missing or unknown values, and soft-deleted or inactive records where the rule can meet them. Each partition has a test. |
| Tests | Each test's values make the rule's effect show, so the test cannot pass by coincidence. A bound value that a later step such as rounding would produce anyway does not test the bound. |
| Tests | Before a change is reported done, each rule is removed or broken in turn and its tests are seen to fail ([how to run it locally](11-local-development.md#checking-that-tests-catch-a-removed-rule)). Every loop in a test is bounded, such as one that follows paging cursors, so a removed rule fails the test rather than hanging it. A refusal's test checks that nothing changed. |

The pull request checks catch some of these: the API platform package's Semgrep rule `filter-in-the-database` reports rows filtered, counted or picked in Python ([13-delivery-pipeline.md](13-delivery-pipeline.md#pull-request-checks)). It cannot see a list a repository method returned, so the rest are found only by reviewing the change.

## Business rules and validation

- **The application rules apply.** Generated code follows every rule in [23-application-rules.md](23-application-rules.md), as well as the application's own rules in [22-domain-logic.md](22-domain-logic.md).
- **All business logic is in the API.** Rules, calculations, state changes and outcomes are worked out by the API services. The web interface and other clients only collect input and show results.
- **Outcomes are calculated and stored by the API.** When a rule produces a result (a status, a score, a compliance outcome, a flag), the API calculates it and stores it with the record, together with the version of the rule configuration used. Clients never calculate it themselves, and reports read the stored value.
- **Thresholds are configuration, not code.** Numeric limits, time windows and other rule parameters are held in versioned configuration (a configuration table or file under version control), never as literals in code. Changing a threshold creates a new version and leaves earlier outcomes traceable to the version that produced them.
- **Every request is validated, including value ranges.** Request schemas declare types, required fields, lengths, formats and the permitted minimum and maximum for every numeric and date value. Cross-field and cross-record rules are checked in the service layer and raise domain exceptions.
- **The web interface may repeat validation for usability, never instead of the API.**
- **Times are UTC inside the application.** The API, database, logs and audit records hold timestamps in UTC, and only the web interface converts them for display. A rule that depends on the local day, such as "by the end of the day", uses `APP_BUSINESS_TIME_ZONE`, never the server's or the browser's time zone.
- **External users reach only the records the application allows them.** Every operation an external user may call applies the rule in [30-data-model.md](30-data-model.md#record-access-for-external-users) in the service layer, and returns 404 for any other record.
- **Features are API operations first.** A screen for external users is only a client of operations other consumers can also call.

## Secrets and data

- Secrets are never written to `.env` files, source code, specifications, Terraform code or variables, test fixtures, logs or pipeline variables. They are held in AWS Secrets Manager and read at run time ([12-aws-deployment.md](12-aws-deployment.md#secrets)).
- `.env.example` holds only non-secret settings and throwaway values for local containers.
- Logs never include personal information, including names, email addresses and subject identifiers, or tokens, passwords or connection strings. A log line is tied to a request by its correlation and request IDs, and who acted is found through the audit trail.
- Error responses never include personal information other than what the caller submitted, or internal detail.
- Personal information may be held in audit records, because they sit in the same database as the records they describe, under the same access control, encryption and retention. It is never copied from there to logs, metrics, exports or any other store without the same controls.
- Only synthetic data enters the repository, including tests, fixtures, seed scripts, examples and screenshots. Synthetic data must not be derived from real records. See [30-data-model.md](30-data-model.md#data-classification).
- If a credential or real data is found in the repository, stop and report the file path and the type of finding, never the value.

## Python (API)

### Code style

| Rule | Value |
|---|---|
| Formatter and linter | Ruff, configured in `pyproject.toml` |
| Type checker | Pyright in strict mode, configured in `pyproject.toml` (Standard ADR-0002) |
| Indentation | 4 spaces |
| Encoding and line endings | UTF-8, LF |
| Type hints | Required on every function signature |
| Docstrings | Required on modules (except `__init__.py`) and public functions, in Google style |
| SQL text | `sqlalchemy.text()` and Alembic's `op.execute()` take a literal string, never one built with an f-string or by joining strings, even when every part is a constant; each statement is written out. Values go in as bound parameters ([AR-30](23-application-rules.md#ar-30)). The code scan's Semgrep rules refuse a built statement ([11-local-development.md](11-local-development.md#commands)) |

### Structure

| Rule | Description |
|---|---|
| Import order | Standard library, third-party, local, separated by blank lines |
| Constants | After imports, before definitions, in `UPPER_SNAKE_CASE` |
| Executable code | Guarded with `if __name__ == "__main__":` |
| Circular imports | Prohibited. Restructure, or use `TYPE_CHECKING` imports |
| Star imports | Prohibited except in `__init__.py` to expose a public API |
| Function length | Prefer under 50 lines; refactor beyond 100 |

### Naming

| Component | Convention | Example |
|---|---|---|
| Classes | `PascalCase` | `InspectionService` |
| Functions and methods | `snake_case` | `get_by_id` |
| Private members | Leading underscore | `_validate_window` |
| Service file | `{name}_service.py` | `inspection_service.py` |
| Repository file | `{entity}_repository.py` | `inspection_repository.py` |
| Route and schema files | `{resource}.py` | `inspections.py` |
| Domain enums and exceptions | `domain/enums.py`, `domain/exceptions.py` | |

### Layers

| Layer | Rules |
|---|---|
| Routes | Handle HTTP, check permissions with `require_permission`, own the transaction (commit on success, roll back on exception) |
| Services | Classes created for the request, job or task they serve, with the database session, their repositories and the services they call given through the constructor; their methods do not take the session. One module builds each service for a session, and routes receive them as FastAPI dependencies. None is created once for a module, so no state is shared between requests. Hold business logic. Do not import FastAPI, Pydantic or anything HTTP-specific. Raise domain exceptions. Record audit events for every auditable operation. Never commit. |
| Repositories | One per aggregate root. Session injected through the constructor. Hold all query logic and return ORM models. Never commit. |
| Queries | Filtering, joins, existence checks, counts, ordering and row limits are done by the database, in the query's `WHERE`, `JOIN`, `ORDER BY` and `LIMIT`. Code never loads rows only to discard, count or pick among them. Where a rule cannot be expressed in SQL, a comment says why. |
| Domain | Plain Python classes, dataclasses, enums and exceptions. No FastAPI, Pydantic or HTTP concepts. Exceptions inherit from one base domain exception. |
| Schemas | Pydantic request and response models, including value-range validation |

### Concurrency

The database runs at read committed, PostgreSQL's default. Two mechanisms serve different cases, and an operation may need both:

| Case | Mechanism |
|---|---|
| A person changes a record from a copy loaded in an earlier request | The record's `version` column ([AR-21](23-application-rules.md#ar-21)), checked in the `UPDATE` itself through SQLAlchemy's `version_id_col`, so the change takes no explicit lock. A version compared only after reading the record leaves a gap in which another change can commit. The `StaleDataError` from a stale save is raised as `ConflictError`, answering 409 `CONFLICT`. The platform's error handlers answer 409 `CONFLICT` for one the application does not raise, so a missed save is never a 500 |
| A rule spans rows within one request, such as a parent and the records beneath it, a reference list entry a record refers to, or a count of a record's dependants before it is deleted | The operation locks the rows its check reads before checking them, and holds the locks until it commits: `FOR SHARE` on each record the operation refers to and relies on being active, such as a parent it writes beneath or a reference list entry it records, and `FOR UPDATE` on a record before counting what refers to it. A repository method takes the lock (`with_for_update`). A version check alone does not cover this case, because another request can change the other rows between the check and the commit |

A locking read returns only the rows its statement first matched. At read committed, a `SELECT ... FOR UPDATE` that waits for a lock checks the rows it matched again once it gets them. It does not return a row another transaction inserted and committed while it waited ([PostgreSQL manual, 13.2.1](https://www.postgresql.org/docs/current/transaction-iso.html#XACT-READ-COMMITTED)). An operation that relies on a whole set of rows, such as giving a new record the rank after the last or naming every member of a set once, locks the parent the set belongs to `FOR UPDATE` before it reads the set. A `FOR SHARE` lock would not do, because two of them do not conflict. Where it has no parent to lock, it reads the set again in a new statement once its locks are held. Where it has no parent and holds no lock, such as creating a record whose scope column is null, a unique constraint holds the rule instead: `NULLS NOT DISTINCT` where the scope can be null, because a unique constraint otherwise treats every null as different. The second of two such inserts waits for the first and then fails, and the repository raises the constraint's violation as `RetryError`, answering 409 `RETRY`. Made again, the request sees the first record. The test for such an operation has a second transaction add a member and commit while the operation waits for its lock or for the first insert.

An operation that rewrites a set of records from a client's copy, such as a reorder, takes each member's version and is refused with 409 `CONFLICT` if any of them is out of date ([AR-21](23-application-rules.md#ar-21)). Locking the set stops two such writes interleaving. Only the versions stop a write made from a copy loaded before another change was saved.

Locks are taken in an order that cannot deadlock ([PostgreSQL manual, 13.3.4](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-DEADLOCKS)):

- From a record up to its parent, never down.
- In the strongest mode the operation needs, the first time. A row locked `FOR SHARE` is never then locked `FOR UPDATE`.
- A set of rows in key order, with `ORDER BY` on the key in the locking query.
- An operation that locks a parent as well as its own record locks its own record first, `FOR UPDATE`, even where the change alone would need no lock.

A wait for a lock is limited to `DATABASE_LOCK_TIMEOUT_SECONDS`, 5 seconds by default ([20-api-scaffold.md](20-api-scaffold.md#database-access)). An expired wait, a deadlock or a serialisation failure answers 409 `RETRY`, and the web interface offers to try again ([21-api.md](21-api.md#error-response)). The platform's error handlers make that response, so a service does not catch these errors.

Each lock has a test in which a second transaction makes the competing change and leaves it uncommitted, such as adding a record beneath the parent. The operation must then wait and answer `RETRY` rather than break its rule. A test that only holds the row the operation itself changes does not test the lock, because the operation's own `UPDATE` waits on that row anyway.

A lock kept only for the ordering rule, such as the record lock an operation takes before locking a parent, has no rule of its own to break, so no test catches its removal. The review records it as an expected survivor and names the ordering rule. Any other lock whose removal survives either lacks its test or protects nothing, and a lock that protects nothing is removed.

### Tests

| Aspect | Rule |
|---|---|
| Framework | pytest, with FastAPI `TestClient` for API tests |
| Location | `apps/api/tests/unit/` and `apps/api/tests/integration/` |
| Database | PostgreSQL (never SQLite), each test in a transaction rolled back afterwards |
| Authentication | Tokens signed by the test issuer, validated by the same code as production |
| Fixtures | pytest fixtures and factory functions producing synthetic data |
| Coverage | At least 80% for services and 70% overall, enforced in CI |
| Naming | `test_{module}.py`, with one test function per behaviour |
| Requirements | Each test's docstring starts with the requirements it verifies, such as `"""Verifies FR-INSP-01. ..."""`. A test that verifies no requirement, such as one for a helper, says `Verifies no requirement.` |

## TypeScript (web interface)

| Rule | Value |
|---|---|
| Compiler | TypeScript in strict mode |
| Formatter and linter | Prettier and ESLint |
| API access | Only through the API module, using the client generated from the OpenAPI document. No direct `fetch` to the API elsewhere. |
| Sign-in | Through the API's `/api/auth/` endpoints only. No sign-in library, and no token handling or storage, in the browser. |
| Components | Extend the kit in `components/ui/`. Do not add a component library that duplicates it. |
| Permission checks | Decide only what is shown. The API enforces access. |
| Tests | Vitest for components, Playwright for end-to-end journeys, automated accessibility checks on every page. Playwright's `webServer` command is `npm run build && npm run preview`, so every run tests the current source rather than an earlier build. Each test's title starts with the requirements it verifies, such as `FR-INSP-01: records an inspection`, or with `No requirement: ` for a test that verifies none |

## Terraform

| Rule | Value |
|---|---|
| Layout | One file per concern in `infra/aws/` (for example `network.tf`, `cloudfront.tf`, `ecs.tf`, `rds.tf`) |
| Inputs | Every variable has a description, a type and validation. Network inputs have no defaults. |
| Tags | Applied through the provider's `default_tags`, with the tags in [12-aws-deployment.md](12-aws-deployment.md#principles) |
| Secrets | No secret value is generated by Terraform or held in its state |
| Checks | `terraform fmt` and `terraform validate` pass before commit |

## Documentation

| Rule | Value |
|---|---|
| Sentences | Every sentence has a subject and a verb, including a file's opening line and a section's first line: "This file defines the tables, columns, constraints and indexes" rather than "The tables, columns, constraints and indexes". Bullet items, table cells, labelled fields such as `**Rationale:**`, glossary definitions and lead-ins ending in a colon may be phrases |
