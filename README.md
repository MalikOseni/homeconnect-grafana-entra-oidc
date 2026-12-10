# Grafana + Microsoft Entra ID: OIDC SSO Lab

A reproducible local lab showing how Grafana OSS integrates with Microsoft Entra ID using OpenID Connect (OIDC), and how Entra application roles map to Grafana permissions.

> **Scope:** This is a local development lab, not a production deployment guide. Public examples use generic names and placeholders. The Compose service is bound to loopback only.

## Architecture

![Expanded Grafana and Entra OIDC architecture](architecture/oidc-architecture.svg)

The architecture separates two related flows:

- **Control plane:** an Entra administrator configures the app registration, enterprise application/service principal, app roles, security groups and group-to-role assignments.
- **Runtime plane:** a user opens Grafana; Grafana redirects to Entra; Entra authenticates the user and returns an authorization response/token containing assigned role information; Grafana maps the role to permissions and establishes a session.

The diagram is also available as [Mermaid source](architecture/oidc-architecture.mmd).

## What the lab demonstrates

- Grafana OSS 13.4.0 running in Docker Compose.
- A single-tenant Microsoft Entra web app registration.
- Grafana's native Entra ID authentication provider.
- The Grafana callback path: `/login/azuread`.
- Entra application roles: `GrafanaAdmin` and `Viewer`.
- Security-group assignment to those application roles.
- Mapping of the Entra `roles` claim to Grafana permissions.
- Separate verification of server-admin and read-only access.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── compose.yaml
├── architecture/
│   ├── oidc-architecture.mmd
│   └── oidc-architecture.svg
├── blog/
│   └── grafana-entra-oidc-lab.md
└── docs/
    ├── end-to-end-guide.md
    ├── repeat-for-another-oidc-app.md
    └── troubleshooting.md
```

## Quick start

Requirements: Docker Engine and Compose, plus an Entra tenant where you can register applications and assign users/groups.

```bash
git clone https://github.com/MalikOseni/homeconnect-grafana-entra-oidc.git
cd homeconnect-grafana-entra-oidc
cp .env.example .env
chmod 600 .env
```

Edit `.env` locally and replace all placeholders. Never commit it.

```bash
docker compose up -d
docker compose ps
```

Open `http://localhost:3000` on the same machine. The Compose file binds to `127.0.0.1`, not all network interfaces.

Follow the [end-to-end guide](docs/end-to-end-guide.md) for Entra configuration, role assignment and validation.

## Important role distinction

- `Viewer`: read-only organisation access.
- `Admin`: organisation-level administrator.
- `GrafanaAdmin`: Grafana server-wide administrator, when the relevant setting is enabled.

Do not assign `GrafanaAdmin` broadly.

## Security and privacy

- `.env.example` contains placeholders only. Keep the real `.env` private.
- Never publish client secrets, access/ID tokens, tenant IDs, client IDs, user principal names, group object IDs, raw sign-in logs or identifying screenshots.
- `http://localhost:3000/login/azuread` is a local-development callback example only.
- Do not expose Grafana externally by removing the loopback binding.
- A remote deployment needs HTTPS, a trusted hostname, the correct external Grafana URL/callback, managed secret storage, least privilege and a recovery plan.

## Test outcome documented

Two separate test roles were validated: an administrator received Grafana server-admin and organisation Admin access; a viewer received no server-admin privilege and the Viewer organisation role. Public documentation omits the original identities and tenant-specific configuration.

## Not covered

Production reverse proxy/TLS, automated secret rotation, Conditional Access policy design, automated provisioning/deprovisioning and a second live OIDC application are not claimed as completed lab tests.

## References

- [Grafana: Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)

## License

MIT. See [LICENSE](LICENSE).
