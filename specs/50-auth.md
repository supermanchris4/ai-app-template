# Authentication and authorisation

This file describes how internal users, external users and other systems sign in and what they may do. The implementation is in [20-api-scaffold.md](20-api-scaffold.md#authentication-and-authorisation). The model follows Standard ADR-0003, ADR-0004, ADR-0010 and ADR-0018.

**Requirements:** [NFR-SEC-01](02-requirements.md#nfr-sec-01-authenticated-and-authorised-access)

## Identity providers

The API trusts one or two OpenID Connect issuers, each configured by its discovery URL ([20-api-scaffold.md](20-api-scaffold.md#settings)). Entra ID is the default internal issuer and Entra External ID the default external issuer (Standard ADR-0004). An application with no external users configures only the internal issuer.

| Who | Issuer | How they reach the API |
|---|---|---|
| Internal users | Internal | The web interface, through a session the API holds |
| External users on the application's own screens | External | The web interface, through a session the API holds |
| External users through a consumer | External | The consumer calls the API with the user's own access token |
| Other systems, including consumers for calls not about one user | Internal or external, as the application owner sets up | Bearer access tokens from the client credentials flow |

The API platform package implements this specification for internal users and other systems ([10-architecture.md](10-architecture.md#platform-packages)). External users are not yet in the package: an application that has them writes their sign-in, sessions and tokens until the standard's work plan item F03.5 provides them.

Developers' machines use the local mock identity provider in place of both ([11-local-development.md](11-local-development.md#local-mock-identity-provider)). The API signs in and validates through the same code.

## Web sign-in: the API as backend-for-frontend

**Requirements:** [NFR-SEC-02](02-requirements.md#nfr-sec-02-no-tokens-in-the-browser)

The web interface never handles tokens. The API signs people in and holds the result in a server-side session, and the browser holds only a session cookie that scripts cannot read. This follows the backend-for-frontend pattern that RFC 10017, *OAuth 2.0 for Browser-Based Applications*, ranks most secure.

1. The web interface sends the person to `GET /api/auth/login`, naming the identity provider (`internal` or `external`) and the page to return to.
2. The API redirects to the provider with the authorisation code flow and PKCE, as a confidential client.
3. The provider redirects back to `GET /api/auth/callback`. The API exchanges the code, authenticating with its client certificate, and validates the ID token.
4. The API creates a session row holding the subject, actor type, provider, display name, permissions, issuer and tenant, and sets the session cookie.
5. The web interface calls `GET /api/auth/session` to learn who is signed in and which permissions they hold, then calls the API with the cookie.
6. `POST /api/auth/logout` deletes the session and redirects to the provider's sign-out.

**The session cookie** is named `__Host-session`, and is `HttpOnly`, `Secure`, `SameSite=Lax` and `Path=/`. It holds only a random session ID; the database stores a hash of it. Its `Max-Age` is `SESSION_MAX_HOURS`. With `SESSION_COOKIE_BROWSER_ONLY` set, it has no `Max-Age` or `Expires`, so the browser is asked to keep it only while it is open, as OWASP's session management guidance prefers where a sign-in need not outlast the browser. A browser that restores its last session keeps even that cookie, so the session's own ends below remain the control.

**Session lifetime.** A session ends after `SESSION_IDLE_MINUTES` without use (default 30) or `SESSION_MAX_HOURS` after sign-in (default 10), whichever comes first. They can be set to at most 60 minutes and 24 hours, the recommendations of NIST SP 800-63B-4 for AAL2. Permissions are read at sign-in, so a change to someone's roles or permissions takes effect at their next sign-in. Deleting a session row ends it at once.

**Withdrawing access.** To end someone's access before then ([AR-15](23-application-rules.md#ar-15)), their account is disabled or their roles are removed at the identity provider, and then every session they have is deleted with `ai_app_platform.auth.sessions.delete_sessions_of`. In the other order they could sign in again in between. Each application provides a way for someone authorised to do it.

**Cross-site request forgery.** Every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`) made with the session cookie must carry the `X-CSRF-Token` header with the session's token, returned by `GET /api/auth/session`, and an `Origin` header matching the application's address. The API refuses the request otherwise.

**Tokens.** The API keeps no access or refresh tokens after sign-in, because it calls no downstream API on the person's behalf. If an application later needs to (for example the on-behalf-of flow), it stores the refresh token encrypted in the session row, through an ADR.

## Bearer tokens for systems and consumers

Other systems and consumers call the API with `Authorization: Bearer` access tokens.

- The API accepts only access tokens issued for its own registration by the configured internal or external provider, validated for signature, issuer, audience and expiry on every request. An ID token is refused, though the same issuer signs it for the same audience.
- A token with the `scp` claim is delegated. It must include `access_as_user`. From the internal provider, its actor type is `internal`; from the external provider, `external`.
- A token without `scp` is app-only, from the client credentials flow. It must name its client (`azp`, or `appid` in v1 tokens) and carry at least one permission, and its actor type is `system`.
- A consumer calls the API from its own servers, never from users' browsers. Acting for an external user, it passes that user's own token for anything about them, and its own app-only token only for calls not about one user, such as reference data.

## App registrations

The application owner creates these per environment, following the [runbook](../docs/runbook.md#identity-provider-registrations).

| Registration | Tenant | Purpose |
|---|---|---|
| The application | Internal | Confidential web client with a certificate, redirect URI `{address}/api/auth/callback`. Exposes the `access_as_user` scope and defines the permissions as app roles. Its client ID is the token audience. With Entra ID, it issues v2.0 access tokens (`requestedAccessTokenVersion` set to `2` in the manifest), so their issuer matches the v2.0 discovery document. |
| The application | External, if it has external users | As above, with the external issuer and the external permissions |
| Each consumer | The issuer its users or service belong to | Its own registration, granted the application's scope or permissions |

The client certificate's private key is held in Secrets Manager. The API authenticates to the token endpoint with a client assertion signed by it, whose audience is the token endpoint and whose `typ` is `JWT`, as Entra ID's certificate credentials page asks. `AUTH_CLIENT_ASSERTION_ALGORITHM` chooses its signature: `RS256` (the default), naming the certificate by its SHA-1 and SHA-256 thumbprints, or `PS256`, naming it by the SHA-256 thumbprint alone, as that page now describes. An application moves to `PS256` once a sign-in against its Entra ID registration has shown it works.

## Permissions

A permission allows one action on one area of the application, such as reading inspections. Permissions are defined in the application's registrations as app roles, the identity provider's mechanism for them, so they arrive in the token's `roles` claim at web sign-in or in a bearer token. The API reads no other source of permissions.

A role is a named set of permissions for the people who do the same job, such as inspectors ([AR-11](23-application-rules.md#ar-11)). Each role is a group in the identity provider that is assigned the role's permissions, and a person is given the role by joining the group. A person can hold several roles, and holds every permission of each. A system is assigned its permissions directly. The application owner makes both assignments.

The application team defines the application's permissions and roles in the tables below, following these rules:

- **Internal, external and system permissions are separate.** An internal permission is defined in the internal registration for people (in Entra ID, the `User` member type). An external permission is defined in the external registration. A system permission is assignable to applications only (in Entra ID, the `Application` member type), and its value starts with `system.`.
- **Values follow `{area}.{action}`**, for example `inspection.read`, `account.view` or `system.inspection.write`.
- **The action is a lowercase verb for the act**, hyphenated and followed by its object only where the area leaves the object unclear: `inspection.delete`, `inspection.set-limit`. A noun alone, such as `inspection.limit`, does not say whether it grants viewing or changing.
- **There is no hierarchy.** A permission grants only what it names. Each route lists every permission it accepts, so who can do what is visible on the route.
- **An operation needs a permission for each action it performs.** Returning records needs a permission to read them. A change needs the permission for that action: `write` to create or change, `delete` to delete, or a named action such as `set-limit`. An operation that changes records and returns them needs both, and one that returns nothing, such as a delete answering 204, needs only the change's permission.
- **No permission is assumed from another.** A write permission never stands in for a read permission, so a role that changes an area's records also holds its read permission.
- **A job's permission covers what the job uses and offers.** An operation needs no permission for records it uses without returning them, such as the settings that check a record. A route that lists records a job offers as choices accepts the job's permission as well as the records' read permission, such as `inspection.write` for the inspection types an inspection can take. It is the only case where records are returned without their read permission. It covers only the choices the route names, and returns only the fields a choice needs. Each route still names every permission it accepts ([OWASP ASVS](https://owasp.org/asvs) 8.1.1 and 8.2.1). Choices are read through the standard list endpoints rather than custom methods ([AIP-136](https://google.aip.dev/136)).
- **Every route except `/api/health` and the `/api/auth/` endpoints requires at least one permission.** Signing in is not enough on its own.

### Application permissions

> **APPLICATION STUB.** Replace the example rows with the application's permissions. Keep the rules above.

| Permission | Holder | Grants |
|---|---|---|
| `example.read` | Internal | Read the example records |
| `example.write` | Internal | Create and change the example records |
| `example.delete` | Internal | Delete the example records |
| `account.view` | External | Read their own example records |
| `system.example.read` | System | Read the example records from another system |

### Template permissions

Every application has these permissions as well as its own, for the reason codes every application keeps ([31-audit.md](31-audit.md#reason-codes)). Add them to the application's registration and to the roles that need them.

| Permission | Holder | Grants |
|---|---|---|
| `reason-code.read` | Internal | Read the reason codes, including withdrawn ones |
| `reason-code.write` | Internal | Add reason codes, and change those the rules do not name |
| `reason-code.delete` | Internal | Withdraw a reason code the rules do not name |
| `reason-code.restore` | Internal | Restore a withdrawn reason code |

Listing the reason codes also accepts the permission of each correction that offers them as choices, as a job's permission covers what the job offers (above).

The permission values are declared once in the application's `domain/enums.py` and must match the registrations exactly. Routes check them with the platform's `require_permission`.

### Application roles

> **APPLICATION STUB.** Replace the example rows with the application's roles.

| Role | Group | Permissions |
|---|---|---|
| Example officer | {group name} | `example.read`, `example.write` |
| Example administrator | {group name} | `example.read`, `example.write`, `example.delete` |

## Authorisation

- The API enforces every permission. A route uses one `require_permission(...)` for each permission it needs, listing the permissions that can each meet that need, such as `example.read` and `account.view`.
- **External users reach only the records the application allows them.** Each application defines which records those are in [30-data-model.md](30-data-model.md#record-access-for-external-users). Every operation an external user can call applies that rule in the service layer and raises `EntityNotFoundError` for any other record, so the response does not reveal that the record exists.
- Other checks that depend on the record (for example "only the record's owner may change it") are made in the service layer and raise an authorisation error.
- The web interface uses the permissions returned by `GET /api/auth/session` only to decide what to show. Hiding a button is never the control.

## Directory access

Where an application needs to look people up, it does so only through the API's optional directory endpoint ([20-api-scaffold.md](20-api-scaffold.md#directory-lookup)). The web interface never calls the directory.
