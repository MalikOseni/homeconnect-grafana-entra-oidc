# Troubleshooting notes

Keep diagnostic output private until reviewed for secrets and identifiers.

## `docker compose up -d` unavailable
The Compose v2 plugin may be missing. Use compatible `docker-compose` if installed, or enable the Compose plugin for the Docker runtime.

## Docker credential-helper executable missing
The Docker client configuration may reference a helper not installed in the active runtime. Back up the configuration, inspect the helper setting, confirm the active runtime and change only the stale reference when understood. Do not delete the whole Docker configuration as a generic fix.

## Compose rejects environment-file key
The key is singular: `env_file`.

```yaml
services:
  grafana:
    env_file:
      - .env
```

## User is Viewer despite expected group assignment
Check: direct group membership; group assignment to the Enterprise application; correct app role; enabled role and exact role value; fresh sign-in after assignment changes. For the native Entra provider, Grafana maps Entra app roles automatically. Do not add custom role mapping unless deliberately using another design.

## Organisation Admin but not Grafana server Admin
`Admin` is an organisation role; `GrafanaAdmin` is server-wide. `allow_assign_grafana_admin` must be intentionally enabled for the Entra `GrafanaAdmin` app role to grant server-admin permissions. Limit that role to a tightly controlled group.

## Logs contain warnings or 404s
Do not diagnose from isolated warnings. Confirm browser return, session creation, identity provider, user presence and expected permissions. Redact tokens, correlation IDs, tenant IDs, usernames and IP addresses before sharing logs.

## Avoid destructive troubleshooting
Do not run `docker system prune --volumes` or remove the Grafana data volume as a generic fix. Back up persistent data before intentional deletion.
