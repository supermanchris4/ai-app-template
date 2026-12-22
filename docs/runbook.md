# Runbook

> **APPLICATION STUB.** Fill in the values in braces for this application, and record each step's date when it is done. Delete this callout once the first environment is set up.

This runbook sets out the one-off setup steps for each environment of the application. The specifications they implement are named in each section.

## Identity provider registrations

Following [specs/50-auth.md](../specs/50-auth.md#app-registrations), for each environment (`dev`, `test`, `prod`):

| Step | Value | Done |
|---|---|---|
| Create the application's registration in the internal issuer, as a confidential web client | Client ID: {client ID} | |
| Set the redirect URI | `{address}/api/auth/callback` | |
| Expose the `access_as_user` scope and define the permissions in [specs/50-auth.md](../specs/50-auth.md#application-permissions) as app roles | | |
| Set the registration to issue v2.0 access tokens, if the provider is Entra ID (`requestedAccessTokenVersion` set to `2`) | | |
| Create the client certificate, upload its public key to the registration, and store the certificate and private key in Secrets Manager | Secret ARN: {ARN} | |
| Create a group for each role in [specs/50-auth.md](../specs/50-auth.md#application-roles), assign it the role's permissions, and assign consumer systems their permissions | | |
| Repeat for the external issuer, if the application has external users | Client ID: {client ID} | |
| Create a registration for each consumer system and grant it the application's permissions | {consumer}: {client ID} | |

## AWS account bootstrap

Following [specs/12-aws-deployment.md](../specs/12-aws-deployment.md#account-bootstrap), once per account, with your own single sign-on session:

| Step | Value | Done |
|---|---|---|
| Sign in: `aws sso login --profile {profile}` | Account ID: {account ID} | |
| Run the bootstrap in `infra/bootstrap/` | | |
| Record the outputs | Deploy role ARN, plan role ARN, state bucket, OIDC provider ARN, VPC and subnet IDs, rotation function ARN and its security group ID | |
| Request or import the certificates for the load balancer and, if the application has a custom domain, for CloudFront in `us-east-1` | Certificate ARNs | |

## GitHub

Following [specs/13-delivery-pipeline.md](../specs/13-delivery-pipeline.md):

| Step | Value | Done |
|---|---|---|
| Record the repository's GitHub plan and the controls it uses in an ADR ([specs/13-delivery-pipeline.md](../specs/13-delivery-pipeline.md#github-plans)) | Plan: | |
| Where the plan provides them: create the GitHub Environments `dev`, `test` and `prod`, and restrict deployment to `main` on `test` and `prod` | | |
| Where the plan provides them: add a required reviewer on `test` and `prod` | Reviewer: {user} | |
| Add the GitHub variables for each environment as repository variables prefixed with its name, such as `TEST_DEPLOY_ROLE_ARN`: role ARNs, region, network IDs, state bucket, certificate ARNs | | |
| Apply the branch ruleset on `main` from `.github/rulesets/`: pull request required, required checks from `ci.yml`, no force pushes. Where the plan does not enforce it, keep it for when it does | | |
| Turn on secret scanning and push protection, where the plan provides them | | |
