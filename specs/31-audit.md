# Audit

This file sets out what is audited, what each audit record holds and how corrections are recorded.

## What is audited

- **Every state change to a business record:** creation, change, soft deletion, restoration and each domain transition. The application team lists the audited actions per entity in [22-domain-logic.md](22-domain-logic.md).
- **Every correction to recorded data** by a person. Its reason code is mandatory, and its reason text is mandatory, optional or not given, as the code's reason text rule says ([Reason codes](#reason-codes)).
- **Every change to rule configuration and reference data**, with the before and after state.
- **Every action by another system or a scheduled job**, with its actor type.

Each audit record is written by the service in the same transaction as the change it records, so a change and its audit record succeed or fail together. The API platform package provides the `audit_records` model and `AuditService`, whose `record` method the services call ([10-architecture.md](10-architecture.md#platform-packages)); the application lists the entity types and actions it audits.

## Audit record fields

| Field | Description | Required |
|---|---|---|
| `id` | Audit record ID | Yes |
| `entity_type` | Type of record changed | Yes |
| `entity_id` | ID of the record changed | Yes |
| `action` | Action performed | Yes |
| `actor_id` | Subject of the actor (the person's subject claim from their issuer, the system's client ID, or the job name) | Yes |
| `actor_type` | `internal`, `external`, `system` or `job`. Version 0.1 of the package records `internal`, `system` and `job` (`external` comes with the standard's work plan item F03.5) | Yes |
| `occurred_at` | When the change was committed (UTC) | Yes |
| `correlation_id` | Correlation ID of the request or job run | Yes |
| `reason_code` | Reason code | For corrections |
| `reason_text` | Free-text reason | For corrections whose reason code needs it |
| `before_state` | Record state before the change (JSON) | For changes and corrections |
| `after_state` | Record state after the change (JSON) | For creations, changes and corrections |
| `metadata` | Other context (JSON) | No |

`before_state` and `after_state` hold business fields only, never tokens or secrets.

## Personal information in audit records

Audit records may hold personal information: the actor's subject identifier, and personal information in `before_state` and `after_state` where the audited record holds it. This is permitted because `audit_records` is in the same database as the records it describes, and so has the same access control, encryption and backups. The same controls apply to any personal information it holds:

- Audit records are read only through the API, by the permissions granted in [21-api.md](21-api.md).
- Audit records are not copied to logs, a BI tool or any other store unless that store has the same controls and the data owner approves.
- When personal information is disposed of under `privacy_disposal`, the application's retention schedule sets how the audit records holding it are handled.

## Reason codes

Reason codes are reference data ([AR-02](23-application-rules.md#ar-02)), held in the `reason_codes` table ([30-data-model.md](30-data-model.md#template-tables)), so the business can add a code without a release. A correction must give a code from the list that has not been withdrawn, or it is refused. Each code's `reason_text_rule` says whether reason text is `mandatory`, `optional` or `not_applicable`. A correction without text for a mandatory code is refused, and so is one with text for a code where it is not applicable, so a reason the code already gives is not recorded a second way, in text that reports cannot group. Text of only spaces counts as none. The business chooses the rule for each code it adds. The service checks the rule and never a particular code.

The starter set below applies to every application, and the application's first migration adds it. The starter codes cannot be withdrawn and their reason text rules cannot be changed, because the rules in this file and in [30-data-model.md](30-data-model.md#data-classification) name them. Codes the business adds can be withdrawn under [AR-23](23-application-rules.md#ar-23), and a withdrawn code can be restored, as it was, with an operation and a permission of its own. A code's value is never reused, so without a way back a code withdrawn by mistake would be lost, and its reason split between two codes. Withdrawing and restoring a code are both recorded. Codes the application adds at the start are listed in [22-domain-logic.md](22-domain-logic.md).

| Code | Use | Reason text |
|---|---|---|
| `data_entry_error` | Correcting a value entered wrongly | Not applicable |
| `duplicate_record` | Removing a record that duplicates another | Not applicable |
| `source_system_correction` | Applying a correction made in the source system | Not applicable |
| `privacy_correction` | Correcting personal information at the request of the person it is about, under the privacy legislation the application team identifies | Not applicable |
| `privacy_disposal` | Removing personal information that is no longer needed, under that law and the retention schedule | Not applicable |
| `other` | Any other reason, explained in the reason text | Mandatory |

## Immutability

**Requirements:** [NFR-AUD-01](02-requirements.md#nfr-aud-01-audit-trail)

Audit records are append-only. The runtime database user can insert and read `audit_records` but cannot update or delete them ([30-data-model.md](30-data-model.md#conventions)).

## Queries

**Requirements:** [NFR-AUD-01](02-requirements.md#nfr-aud-01-audit-trail)

Audit records can be queried by entity type and ID, actor, action, date range and correlation ID. The application team defines the audit endpoints and the permissions that may read them in [21-api.md](21-api.md).

## Retention

Audit records are kept for the period the application's retention schedule sets for the records they describe, recorded in [30-data-model.md](30-data-model.md#data-classification).
