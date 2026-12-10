# Troubleshooting notes

This file records common issues encountered in a local Grafana + Microsoft Entra OIDC lab. Keep diagnostic output private until reviewed for secrets, identifiers and account information.

## `docker compose up -d` is unavailable

**Possible cause:** Docker Compose v2 plugin is not installed or available as the `docker compose` subcommand.

**Resolution:** Use a compatible standalone `docker-compose` command if installed, or install/enable the Compose plugin for your Docker runtime.

## Docker credential-helper executable is missing

**Possible cause:** Docker's client configuration references a credential helper that is not installed in the current runtime.

**Safe troubleshooting:**
1. Back up the Docker client configuration.
2. Inspect the credential-store/helper setting.
3. Confirm which Docker runtime is active.
4. Remove or replace only the stale helper reference when you understand the impact.
5. Authenticate with `docker login` if required, then retry the image pull.

Do not delete the whole Docker configuration or credential files as a generic fix.

## Compose validation rejects the environment-file key

The key is singular: `env_file`.

```yaml
services:
  grafana:
    env_file:
      - .env
```

## Grafana version command is not found

Container image layouts can differ. Use the version-reporting method documented for the image tag you are running, or inspect the image documentation. Avoid assuming a binary path from another image version.

## Grafana logs contain warnings or 404 responses

Do not diagnose solely from isolated warnings. Confirm:
- The browser returns to Grafana.
- The user session is created.
- The profile shows Entra ID as the identity provider.
- The test user appears in Grafana's Users page.
- The assigned role matches the expected permissions.

Never publish raw logs without checking them for access tokens, correlation IDs, tenant IDs, usernames, IP addresses and other environment details.

## User is Viewer despite expected group assignment

Check each layer independently:
1. Is the user a direct member of the Entra security group?
2. Is the group assigned to the Enterprise application?
3. Does the group have the correct app role?
4. Is the app role enabled and does its value exactly match a role Grafana supports?
5. Has the user signed in again after the assignment changed?

For the native Entra provider, Grafana maps Entra app roles automatically. Do not add custom role mapping unless you intentionally use a different provider or mapping design.

## User has organisation Admin but not Grafana server Admin

`Admin` and `GrafanaAdmin` are different:
- `Admin` is an organisation role.
- `GrafanaAdmin` is the server-wide administrator role.

The `allow_assign_grafana_admin` setting must be intentionally enabled for the Entra `GrafanaAdmin` app role to grant server-admin permissions. Limit that app role to a tightly controlled group.

## Avoid destructive troubleshooting

Do not run `docker system prune --volumes` or remove the Grafana data volume as a generic fix. The volume contains persistent Grafana data. Back it up before any intentional deletion.
