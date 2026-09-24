# Troubleshooting

## Status fields

`avn service application status APP_NAME --project PROJECT_NAME --json` prints:

| Field | Values |
|---|---|
| `outcome` | `succeeded`, `failed`, `powered_off`, `in_progress` |
| `build_status` | `BUILDING`, `SUCCESS`, `FAILURE` |
| `deployment_status` | `IN_PROGRESS`, `COMPLETED`, `FAILED`, `ABORTED` |
| `deployed_commit_sha` | the commit of the latest deployment; `null` without a GitHub connection |

Read `outcome`, not the service `state`. A failed redeploy keeps the previous
version running, so `state` stays `RUNNING`.

## Common failures

| Symptom | Likely cause | Fix |
|---|---|---|
| Create fails with a billing message | No payment method and not enough credits | The user adds a payment method or credits |
| Create fails with `409` | The name is taken | Choose another name, or redeploy the existing app |
| `build_status` is `FAILURE` | The image does not build: wrong `build_path`, missing files, dependency errors | Read the build logs; check `COPY` paths against `build_path` |
| `deployment_status` is `FAILED` | The container exits or does not answer on its port | Read the run logs; check that the app listens on `0.0.0.0` and on the port in `app.json` |
| The URL returns `502` or `503` | The app listens on `localhost` or on another port, or is still starting | Match the listen address and port; wait and retry |
| Create fails with `Cloud ... has a VPC` | The project has a VPC in that cloud | Pass `--no-project-vpc`, or `--project-vpc-id VPC_ID` to deploy into the VPC |
| `redeploy` returns `409` right after create, or says a deployment is in progress | The previous deployment is still running | Wait with `avn service application wait` first, then redeploy |
| New code is not live | Aiven Runtime does not deploy on push | `avn service application redeploy APP_NAME --project PROJECT_NAME --wait` |
