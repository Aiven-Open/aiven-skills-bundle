---
name: aiven-runtime-connect-services
description: >
  Connect an Aiven Runtime app to Aiven for PostgreSQL, Aiven for Valkey, Aiven
  for OpenSearch, or Aiven for Apache Kafka with the avn CLI. A service
  integration injects the credentials into the app as environment variables,
  so nobody copies a password. Use when the user wants to give a Runtime app a
  database, cache, search, or Kafka, for example "connect my Aiven app to
  Postgres", "add a database to my Runtime app", or "set DATABASE_URL for my
  Aiven app". To deploy the app first, use aiven-runtime-deploy.
version: "0.1.0"
license: Apache-2.0
allowed-tools: Bash(avn:*) Bash(jq:*) Bash(curl:*) Read Write Edit
---

# Connect Aiven services to an Aiven Runtime app

An `application_service_credential` service integration injects a data
service's connection details into the app's container as environment
variables. The integration never passes the credentials through the
repository, a CI system, or this conversation. The app receives them at its
next deployment.

Keep it that way:

- Data service output from `avn service get` and `avn service list` includes
  passwords. Read it only through the `jq` filters below, and never print an
  injected variable.
- Logs can contain the injected values, for example when the app prints its
  environment or a connection string. When you read, filter, or summarize
  them, never repeat, store, or pass on a password, token, key, or
  credential-bearing URI. Quote only the lines you need, with any such value
  replaced by `REDACTED`.
- Pass `--project PROJECT_NAME` to every `avn` command that accepts it, so
  that no command acts on another project's service of the same name.

## Prerequisites

1. Check that `avn` has the Aiven Runtime commands:
   `avn service application --help`. If it fails, ask the user to upgrade with
   `python3 -m pip install --upgrade aiven-client`, and wait.
2. Check the login with `avn user info`. If it fails, ask the user to run
   `avn user login EMAIL`, and wait.
3. The app runs on Aiven Runtime. If not, use the `aiven-runtime-deploy` skill
   first.

## User input

Ask in one message:

| Question | Default |
|---|---|
| Aiven project and application name | the `avn` default project |
| Service type: PostgreSQL, Valkey, OpenSearch, or Kafka | the one the app's code uses |
| Existing data service, or a new one | an existing service in the app's cloud |

For a new service, ask for the plan
(`avn service plans --project PROJECT_NAME --service-type SERVICE_TYPE --cloud CLOUD_NAME`), show its
price, and ask the user to confirm it.

## Step-by-step instructions

### Step 1: Check the application

```bash
avn service application status APP_NAME --project PROJECT_NAME --json | jq -r '.outcome'
avn service get APP_NAME --project PROJECT_NAME --json | jq -r '[.cloud_name, .project_vpc_id] | @tsv'
```

**Completion**: the outcome is `succeeded`, and you have the app's cloud and
project VPC ID (`null` when the app is outside a VPC).

### Step 2: Find the variables the app reads

Read the app's code and find the environment variables it reads for the
connection. Each service type exposes these values:

| Service type | Exposed value | Content |
|---|---|---|
| `pg` | `connection_string` | `postgres://USER:PASSWORD@HOST:PORT/DATABASE?sslmode=require` |
| `valkey` | `connection_string` | `rediss://USER:PASSWORD@HOST:PORT`, or `redis://` when the service has TLS disabled |
| `opensearch` | `connection_string` | `https://USER:PASSWORD@HOST:PORT` |
| `kafka` | `bootstrap_servers`, `security_protocol`, `access_key`, `access_cert`, `ca_cert` | brokers, `SSL`, and PEM strings |

If the app expects separate host, user, and password variables, or file paths
for Kafka certificates, it needs a code change. Explain it and make it only
after the user approves. For client code, see
[references/clients.md](references/clients.md).

**Completion**: the user confirmed one variable name per exposed value.

### Step 3: Choose or create the data service

```bash
avn service list --project PROJECT_NAME -t SERVICE_TYPE --json \
  | jq -r '.[] | [.service_name, .cloud_name, .plan, .state] | @tsv'
```

Prefer a service in the app's cloud: it avoids cross-region latency and egress
costs. To create one:

```bash
avn service create SERVICE_NAME --project PROJECT_NAME -t SERVICE_TYPE \
  --cloud CLOUD_NAME --plan PLAN_NAME --no-project-vpc
avn service tags update SERVICE_NAME --project PROJECT_NAME --add-tag AI-skill-generated=true
avn service wait SERVICE_NAME --project PROJECT_NAME
```

Match the app's VPC choice from Step 1. If the app is in a project VPC, replace
`--no-project-vpc` with `--project-vpc-id VPC_ID`.

**Completion**: the service is `RUNNING`.

### Step 4: Create or update the integration

First, list the app's integrations:

```bash
avn service integration-list APP_NAME --project PROJECT_NAME --json \
  | jq -r '.[] | select(.enabled) | [.service_integration_id, .source_service, .integration_type] | @tsv'
```

If an `application_service_credential` integration with this service exists,
update it:

```bash
avn service integration-update INTEGRATION_ID --project PROJECT_NAME \
  --user-config-json '{"service_type": "SERVICE_TYPE", "exposed_values": {"connection_string": {"environment_variable_key": "VARIABLE_NAME"}}}'
```

Otherwise, create it:

```bash
avn service integration-create --project PROJECT_NAME \
  -t application_service_credential -s SERVICE_NAME -d APP_NAME \
  --user-config-json '{"service_type": "SERVICE_TYPE", "exposed_values": {"connection_string": {"environment_variable_key": "VARIABLE_NAME"}}}'
```

This form is for PostgreSQL, Valkey, and OpenSearch, with the variable name from
Step 2. For Kafka, see
[references/clients.md](references/clients.md#apache-kafka).

**Completion**: the integration is listed with the data service as its source.

### Step 5: Redeploy the app

The app receives the variables at its next deployment. A redeploy builds the
latest commit of the configured branch, which may be newer than the running
one; tell the user before you run it.

```bash
avn service application redeploy APP_NAME --project PROJECT_NAME --wait --timeout 1800
```

It exits `0` on success, `1` on failure, and `3` on timeout. On failure, read
the run logs with
`avn service logs APP_NAME --project PROJECT_NAME --log-type application-run -n 200`,
following the rules on logs above. If it says a deployment is in progress,
wait for it with `avn service application wait APP_NAME --project PROJECT_NAME`,
then redeploy.

**Completion**: the redeploy exits `0`.

### Step 6: Verify the connection through the app

Call an endpoint of the app that uses the data service, or find a log line that
shows a successful connection after the redeploy, following the rules on logs
above. Do not print the variable.

**Completion**: the app shows that it uses the service. If it offers no way to
check, tell the user the integration exists but the connection is not
verified.

## Teardown

Do not run teardown. Tell the user how to clean up when they are ready:

- To disconnect the service:
  `avn service integration-delete INTEGRATION_ID --project PROJECT_NAME`, then
  `avn service application redeploy APP_NAME --project PROJECT_NAME --wait`.
- To delete the data service and **all of its data**:
  `avn service terminate SERVICE_NAME --project PROJECT_NAME`.

## File reference

| File | Purpose |
|---|---|
| [references/clients.md](references/clients.md) | Client code per service type and language, Kafka integration, TLS |
