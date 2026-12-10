# Grafana + Microsoft Entra ID OIDC SSO Lab

Local lab integrating Grafana OSS 13.4.0 with Microsoft Entra ID OIDC and mapping Entra app roles to Grafana permissions. This is a local development guide, not a production deployment.

## Architecture

![Expanded control-plane and runtime-plane architecture](architecture/oidc-architecture.svg)

The **control plane** covers the Entra app registration, enterprise application/service principal, app roles, security groups and group-to-role assignments. The **runtime plane** covers browser sign-in, OIDC redirects, callback/token exchange, role-claim mapping and Grafana session creation. [Mermaid source](architecture/oidc-architecture.mmd).

## Quick start

```bash
git clone https://github.com/MalikOseni/homeconnect-grafana-entra-oidc.git
cd homeconnect-grafana-entra-oidc
cp .env.example .env
chmod 600 .env
# Replace placeholders in .env locally. Never commit it.
docker compose up -d
```

Open `http://localhost:3000` on the same machine. Compose binds to `127.0.0.1:3000:3000`.

## Roles

- `Viewer`: read-only organisation access.
- `Admin`: organisation-level administrator.
- `GrafanaAdmin`: Grafana server-wide administrator when enabled.

Two test roles were validated: an administrator received server-admin and organisation Admin access; a viewer received no server-admin privilege and the Viewer organisation role.

## Security and scope

Keep `.env`, secrets, tokens, tenant/client IDs, user principal names, group object IDs and identifying screenshots private. The localhost HTTP callback is a local-development example only. Remote deployment requires HTTPS, trusted DNS, correct external Grafana URL/callback, managed secret storage, least privilege and a recovery plan.

Production reverse-proxy/TLS, automated secret rotation, Conditional Access design and automated provisioning are not claimed as completed tests.

## References

- https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/
- https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps
- https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles
- https://docs.docker.com/compose/

MIT License. See LICENSE.
