# Delivery pipeline

This file describes how changes move from a pull request to production through the GitHub Actions workflows in `.github/workflows/`. This is where the SDLC gates bind to the tooling (Standard ADR-0007 and ADR-0015).

The work is done by the platform's reusable workflows, released from `ai-app-platform` ([Platform workflows](#platform-workflows)). The application writes only the four workflows that call them.

## Environments and gates

| GitHub Environment | Deploys | Gate |
|---|---|---|
| `dev` | Automatically on every merge to `main` | A pull request with passing checks before merge |
| `test` | The image already running in `dev`, on request | Release approval; deployment from `main` only |
| `prod` | The image already running in `test`, on request | Release approval; deployment from `main` only |

The gate on `prod` holds only while `prod` has an AWS account of its own (Standard configuration default C-05): in a shared account, `dev`'s deploy role could change `prod` without release approval ([12-aws-deployment.md](12-aws-deployment.md#principles)).

### GitHub plans

Each gate uses GitHub's own feature where the repository's plan provides it, and an equivalent control where it does not. On a public repository every plan provides them all. On a private one they depend on the plan (Standard assumption A-02, checked 2026-11-13):

| Gate on a private repository | GitHub Free | GitHub Pro | GitHub Team | GitHub Enterprise |
|---|---|---|---|---|
| Protection of `main` | By agreement: a pull request whose checks fail is not merged | The ruleset in `.github/rulesets/` | The ruleset | The ruleset |
| Release approval for `test` and `prod` | A run started by hand from `main` by someone agreed to approve releases, which records who started it | The same, through GitHub Environments restricted to `main` | The same as Pro | Required reviewers on the GitHub Environments, which are restricted to `main` |
| What the deploy roles trust | The `main` branch; the platform workflows' `github-environment` input is left empty | The GitHub Environment | The GitHub Environment | The GitHub Environment |
| Secret scanning and push protection | The pull request and pre-commit secret scans | The same as Free | GitHub's own, with GitHub Secret Protection; otherwise the same as Free | The same as Team |

The ruleset is kept in `.github/rulesets/` on every plan, so it can be applied unchanged if the plan changes. The pull request and pre-commit secret scans run on every plan. The application records its plan and the controls it uses in an ADR.

Each merge to `main` produces one build: one API image, identified by its digest, and one web build. The same build is deployed to `dev`, then `test`, then `prod`, with only the configuration differing ([10-architecture.md](10-architecture.md#environments)). Nothing is rebuilt for `test` or `prod`.

## Workflows

| Workflow | Trigger | What it does | Platform workflows it calls |
|---|---|---|---|
| `ci.yml` | Every pull request, and pushes to `main` | The checks below. Required to pass before merge. | `python-checks`, `web-checks`, `contract-check`, `terraform-checks`, `image-checks`, `security-checks`, `workflow-checks`, `traceability-check` |
| `infra-plan.yml` | Pull requests that change `infra/` | `terraform plan` for each environment with the read-only role, posted to the pull request | `terraform-plan`, once per environment |
| `infra-apply.yml` | Merge to `main` changing `infra/`, or on request | `terraform apply` for `dev`, then `test` and `prod` through their approved environments, each showing its plan in the run's summary before its approval | `terraform-apply`, once per environment |
| `deploy.yml` | Merge to `main`, or on request with an environment | On merge, builds once and deploys to `dev`. On request, deploys an existing build to the chosen environment | `build-application`, then `deploy-application` per environment |
| `bootstrap.yml` | Not used | The bootstrap runs from an operator's machine with their own credentials ([12-aws-deployment.md](12-aws-deployment.md#account-bootstrap)) | |

## Platform workflows

Each calling job names the platform workflow at the commit its release tag names, with the tag in a comment, as for every action, and every call uses the same release:

```yaml
jobs:
  api:
    name: API
    permissions:
      contents: read
    uses: {platform-owner}/ai-app-platform/.github/workflows/python-checks.yml@{commit SHA} # workflows-v{version}
    with:
      working-directory: apps/api
```

The commit is taken only from the release's notes or from the tag in `ai-app-platform`, never from a link, a pull request or a fork, since a public repository's address also serves commits pushed to its forks. The calling workflow holds the trigger, the GitHub Environment, the inputs and the permissions: a reusable workflow's jobs have no more permission than the calling job grants, so each calling job grants what the workflow's README lists, and no more. The README in `ai-app-platform`'s `.github/workflows` lists each workflow's inputs, and the Terraform outputs the build and deployment read ([12-aws-deployment.md](12-aws-deployment.md#outputs)). The workflows are upgraded on purpose: change the commit and comment in every call, read the changelog, and run the pipelines.

## Pull request checks

**Requirements:** [NFR-ACC-01](02-requirements.md#nfr-acc-01-accessibility)

| Area | Checks |
|---|---|
| API | Ruff lint and format check, Pyright in strict mode, unit tests, integration tests against a PostgreSQL service container, coverage thresholds |
| Web interface | ESLint, Prettier check, TypeScript type check, Vitest, build, Playwright and accessibility checks against the built app |
| Contract | The OpenAPI document generated from the API matches the committed one used to generate the web client |
| Infrastructure | `terraform fmt -check`, `terraform validate`, `terraform test`, infrastructure security scanning |
| Images | Build the API image; scan it for vulnerabilities |
| Traceability | Every requirement ID that a specification, a test or a register cites exists in the requirements, every test names the requirements it verifies, and the generated requirements trace report is current. The platform's `traceability-check` workflow runs it (API package 0.2.0 or later); `python -m ai_app_platform.traceability --write` regenerates the report |
| Security | Code scanning, dependency review and secret scanning (GitHub's own features where the plan provides them, otherwise open-source equivalents such as gitleaks). Code scanning also runs the API platform package's Semgrep rules, such as `filter-in-the-database` for the [Queries](99-generation-rules.md#layers) rule: `ci.yml` gives `security-checks` the input `api-directory: apps/api` |
| Workflows | actionlint, with shellcheck, over `.github/workflows` |

## Application deployment

On merge to `main`:

1. Build the API image once, tagged with the commit SHA, and push it to ECR in `dev`. Record its digest.
2. Build the web interface once, in a job of its own that cannot assume the deploy role, and keep it as a workflow artefact. The bundle holds no environment-specific values; the environment name is supplied at deployment in a generated `config.json`.
3. Deploy to `dev` as below.

Any run in the repository can upload an artefact, so a build from an earlier run (`build-run-id`) is deployed only if that run succeeded, was started by a push or by hand, and is of a commit on `main`. `deploy-application` checks this before it has any AWS credentials, and then that the build's image is in ECR and named by its digest. A build whose deployment to `dev` failed is therefore not promoted until that run's failed jobs pass.

To deploy to an environment:

1. If the environment is in a different AWS account from `dev`, copy the image unchanged into that account's ECR repository. The digest stays the same, which shows it is the same build.
2. Run the migration task once, with the migration user's credentials, and stop if it fails.
3. Register a new task definition revision with the image digest and the environment's API settings (from GitHub variables), and update the API's ECS service and any worker service, which `deploy-application`'s `further-services` names, to the same release. Wait for each to become stable, and fail unless every rollout completes; the circuit breaker rolls back a failed deployment.
4. Upload the web build to the environment's bucket (hashed assets first, then `index.html` and `config.json`) and invalidate the CloudFront cache for HTML and `config.json`.
5. Call `/api/health` through CloudFront and fail the deployment if it does not return 200.

## Authentication to AWS

- Workflows authenticate through OIDC. No AWS access keys are stored in GitHub.
- Deploy roles trust only the repository's immutable ID, so a renamed or transferred repository cannot assume them, and either the named GitHub Environment or the `main` branch, as the plan provides ([GitHub plans](#github-plans)). With an environment, the calling workflow names it in the platform workflow's `github-environment` input.
- Plans use a read-only role, on pull requests and before each apply. `infra-apply.yml` gives it to `terraform-apply` as `plan-role-arn`, so whoever approves an environment has read the plan, and the apply stops if its own plan reads differently.

## Variables and secrets

- Role ARNs, the region, network IDs, the state bucket and other identifiers are **GitHub variables**, not secrets. They are repository variables, prefixed with the environment's name where they differ by environment, such as `DEV_DEPLOY_ROLE_ARN`, `TEST_DEPLOY_ROLE_ARN` and `PROD_DEPLOY_ROLE_ARN`: a calling workflow passes them to the platform workflows as inputs, and a job that calls a reusable workflow cannot read an environment's variables.
- Any sensitive value a workflow needs is read from Secrets Manager at run time through OIDC. Where a GitHub secret is unavoidable, it is scoped to an environment behind required reviewers. On a plan without required reviewers, no GitHub secret is used.
- Push protection and secret scanning are on for the repository where the GitHub plan provides them, the pull request checks run a secret scan, and developers run the pre-commit secret scan (`.pre-commit-config.yaml`).

## Workflow hardening

- The ruleset protecting `main` is kept in `.github/rulesets/main.json`, so a change to it is reviewed like any other, and an administrator applies it once merged.
- Every third-party action and reusable workflow is pinned to a full commit SHA, with the version in a comment. Dependabot proposes updates to actions; the platform workflows are upgraded on purpose ([Platform workflows](#platform-workflows)).
- The repository requires actions to be pinned to a full commit SHA (Settings → Actions → General), and its default workflow token is read-only.
- A public repository requires approval before workflows run on pull requests from all external contributors.
- `permissions: {}` at the top of each workflow; each job is granted only the permissions it needs (for example `id-token: write` and `contents: read` for a deploy job).
- Jobs run on GitHub-hosted runners.
- `pull_request_target` is not used.
