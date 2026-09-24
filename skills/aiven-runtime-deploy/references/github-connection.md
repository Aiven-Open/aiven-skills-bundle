# GitHub connection

## Connect a GitHub account

Only the user can do this, in a browser. It needs the Aiven organization admin
role and, for a GitHub organization, the GitHub organization owner role.

1. In the [Aiven Console](https://console.aiven.io), open the project and click
   **Runtime**.
1. Click **Deploy application**.
1. Click **Connect GitHub account**, or **Connect another account** if one is
   connected, and click **GitHub**.
1. Select the GitHub account.
1. Select **All repositories** or choose specific repositories.
1. Click **Install & Authorize**, then **Connect**.

Wait for the user to confirm, then list the connected accounts again.

## Grant access to a repository

If the account is connected but the repository is not listed, the Aiven
Platform app on GitHub has access to selected repositories only. The user adds
the repository in the app's settings on GitHub, under **Repository access**.

## Deploy a public repository without a connection

Aiven Runtime can build a public GitHub repository without a connection. The
manifest list and scan commands need a connection, so write `app.json` by hand
from the Dockerfile:

```json
{
  "application": {
    "source": {
      "repository_url": "https://github.com/OWNER/REPOSITORY",
      "branch": "main",
      "build_path": "./",
      "containerfile_path": "./Dockerfile"
    },
    "ports": [
      {"name": "http", "port": 8080, "protocol": "HTTP"}
    ]
  }
}
```

- `build_path` is the build context. `containerfile_path` is relative to the
  repository root.
- `HTTP` is the only port protocol. Aiven serves the port over HTTPS on its
  own hostname.

Then continue with Step 4 of the skill. A private repository always needs the
connection.
