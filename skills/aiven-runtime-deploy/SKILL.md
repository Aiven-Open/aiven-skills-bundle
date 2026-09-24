---
name: aiven-runtime-deploy
description: >
  Deploy a containerized app from a GitHub repository to Aiven Runtime with the
  avn CLI, or create a minimal app from scratch and deploy it. Use when the user
  wants to deploy, host, or run an app, API, web service, or Dockerfile on
  Aiven, for example "deploy my app to Aiven", "host this repo on Aiven
  Runtime", "create an app on Aiven", or "get started with Aiven Runtime". To
  connect an app to PostgreSQL, Valkey, OpenSearch, or Kafka, use
  aiven-runtime-connect-services.
version: "0.1.0"
license: Apache-2.0
allowed-tools: Bash(avn:*) Bash(jq:*) Bash(git:*) Bash(curl:*) Read Write Edit
---

# Deploy an app to Aiven Runtime

Aiven Runtime builds a container image from the Dockerfile or Containerfile in a
GitHub repository and runs it. It builds the branch as it is **on GitHub**, not
the local files, so local changes must be pushed first.

Pass `--project PROJECT_NAME` to every `avn` command that accepts it, so that
no command acts on another project's service of the same name. Ask the user
right before every `git push`, naming the remote and the branch: pushing
publishes code.

## Prerequisites

1. Check that `avn` has the Aiven Runtime commands:
   `avn service application --help`. If it fails, ask the user to upgrade with
   `python3 -m pip install --upgrade aiven-client`, and wait.
2. Check the login with `avn user info`. If it fails, ask the user to run
   `avn user login EMAIL`, and wait.
3. Check that `jq`, `git`, and `curl` are installed.

## User input

Ask these in one message and offer the defaults:

| Question | Default |
|---|---|
| Aiven project | the `avn` default project (`avn project list`) |
| Existing GitHub repository, or a new app from scratch | the current repository, if it has a GitHub remote |
| Branch | the current branch |
| Application name | the repository name, lowercase |
| Cloud | the project's default cloud (`avn cloud list --project PROJECT_NAME`) |
| Plan | `startup-50-1024` (`avn service plans --project PROJECT_NAME --service-type application --cloud CLOUD_NAME`) |

Show the price of the chosen plan and ask the user to confirm it. Creating the
application starts billing.

## Step-by-step instructions

### Step 1: Prepare the source

For an existing repository, check the Dockerfile or Containerfile: the app
listens on `0.0.0.0` on the port in `EXPOSE`, and `CMD` or `ENTRYPOINT` starts
it. Report any problem and fix it only after the user approves. If the
repository has only a Compose file, tell the user that the CLI cannot deploy
it and offer the Aiven Console instead.

For a new app, write the smallest app that answers HTTP on `/`, with a
Dockerfile that follows the same rules. Ask before creating a GitHub
repository.

**Completion**: the branch with the Dockerfile is pushed to GitHub.

### Step 2: Find the repository

Get the organization ID, then list the connected GitHub accounts:

```bash
avn project details --project PROJECT_NAME --json | jq -r '.[0].organization_id'
avn service application vcs-integration list --organization-id ORG_ID --json \
  | jq -r '.[] | [.vcs_integration_id, .vcs_account_name] | @tsv'
```

Use the account that owns the repository. If there is none, or the repository
is not listed below, read [references/github-connection.md](references/github-connection.md).

```bash
avn service application repository list --organization-id ORG_ID \
  --vcs-integration-id VCS_INTEGRATION_ID --search REPOSITORY_NAME --json \
  | jq -r '.repositories[] | [.remote_repository_id, .source_url] | @tsv'
avn service application branch list --organization-id ORG_ID \
  --vcs-integration-id VCS_INTEGRATION_ID --remote-repository-id REPOSITORY_ID --json \
  | jq -r '.branches[] | select(.name == "BRANCH_NAME") | .commit_sha'
```

**Completion**: you have `VCS_INTEGRATION_ID`, `REPOSITORY_ID`, the
repository URL, and the commit SHA of the branch.

### Step 3: Scan the Dockerfile

List the manifest files at that commit, then scan the Dockerfile to get the
application configuration:

```bash
avn service application manifest list --organization-id ORG_ID \
  --vcs-integration-id VCS_INTEGRATION_ID --remote-repository-id REPOSITORY_ID \
  --commit-sha COMMIT_SHA --json | jq -r '.[] | [.file_path, .container_manifest_type] | @tsv'
avn service application scan --organization-id ORG_ID \
  --vcs-integration-id VCS_INTEGRATION_ID --remote-repository-id REPOSITORY_ID \
  --commit-sha COMMIT_SHA --branch BRANCH_NAME --repository-url REPOSITORY_URL \
  --file-path DOCKERFILE_PATH --json \
  | jq '[.service_suggestions[] | select(.service_type == "application")][0].user_config
        | del(.application.environment_variables)' > app.json
```

Show the user `app.json`. If `application.ports` is empty, the Dockerfile has
no `EXPOSE`: add the port as `{"name": "http", "port": PORT, "protocol": "HTTP"}`.

**Completion**: the user approved `app.json`, and it has at least one port.

### Step 4: Create the application and wait

```bash
avn service create APP_NAME --project PROJECT_NAME -t application \
  --cloud CLOUD_NAME --plan PLAN_NAME --no-project-vpc --user-config-json @app.json
avn service tags update APP_NAME --project PROJECT_NAME --add-tag AI-skill-generated=true
avn service application wait APP_NAME --project PROJECT_NAME --timeout 1800
```

`--no-project-vpc` deploys the app outside any project VPC. Without it, `avn`
stops with an error when the project has a VPC in that cloud. To deploy into
the VPC, ask the user and pass `--project-vpc-id VPC_ID` instead.

`wait` exits `0` when the app runs, `1` when the build or deployment failed,
and `3` on timeout. Do not use `avn service wait` for applications.

If it fails, read the build logs, then the run logs:

```bash
avn service logs APP_NAME --project PROJECT_NAME --log-type application-build -n 200
avn service logs APP_NAME --project PROJECT_NAME --log-type application-run -n 200
```

Logs can contain secrets, for example when the app prints its environment or a
connection string. When you read, filter, or summarize them, never repeat,
store, or pass on a password, token, key, or credential-bearing URI. Quote only
the lines that explain the failure, with any such value replaced by
`REDACTED`.

Propose a fix. After the user approves it, commit it, ask before pushing it,
then rebuild:
`avn service application redeploy APP_NAME --project PROJECT_NAME --wait`.
For common failures, see [references/troubleshooting.md](references/troubleshooting.md).

**Completion**: `wait` or `redeploy --wait` exits `0`.

### Step 5: Check the app

```bash
avn service get APP_NAME --project PROJECT_NAME --json \
  | jq -r '.components[] | select(.route == "public") | .path'
curl -sS -o /dev/null -w '%{http_code}\n' APP_URL
```

**Completion**: the app answers, and you gave the user its URL.

Tell the user that Aiven Runtime does not deploy new commits by itself. After a
push, they run
`avn service application redeploy APP_NAME --project PROJECT_NAME --wait`. To add a
database, cache, search, or Kafka service, use the
`aiven-runtime-connect-services` skill.

## Teardown

Do not run teardown. Tell the user how to clean up when they are ready:

- To stop the app and its billing but keep its configuration:
  `avn service update APP_NAME --project PROJECT_NAME --power-off`.
- To delete the app: `avn service terminate APP_NAME --project PROJECT_NAME`.

## File reference

| File | Purpose |
|---|---|
| [references/github-connection.md](references/github-connection.md) | Connect a GitHub account, grant repository access, or deploy a public repository without a connection |
| [references/troubleshooting.md](references/troubleshooting.md) | Status fields and common build and deployment failures |
