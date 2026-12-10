# Grafana + Microsoft Entra ID: OIDC SSO Lab

A reproducible local lab showing how to integrate Grafana OSS with Microsoft Entra ID using OpenID Connect (OIDC), then map Entra application roles to Grafana permissions.

> **Scope:** This repository documents a local development lab. It uses generic names, placeholder identity-provider values and a loopback-only port binding. It is not a production deployment guide.

## What the lab demonstrates

- Running Grafana OSS in Docker Compose.
- Registering Grafana as a Web application in Microsoft Entra ID.
- Configuring Grafana's native Entra ID authentication provider.
- Assigning Entra application roles to security groups.
- Mapping the `roles` claim to Grafana permissions.
- Distinguishing an organisation `Admin` role from Grafana server-admin privileges.
- Testing administrator and read-only access with separate test identities.

## Architecture

![OIDC authentication and role assignment architecture](architecture/oidc-architecture.svg)

The diagram is also available as [Mermaid source](architecture/oidc-architecture.mmd).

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

### Prerequisites

- Docker Engine and Docker Compose (either `docker compose` or a compatible `docker-compose` command).
- A Microsoft Entra tenant where you can register applications and assign users/groups to enterprise applications.
- Two test identities are recommended: one administrator and one viewer.

### 1. Start Docker

Start your Docker-compatible runtime. Confirm that the CLI can reach the daemon:

```bash
docker info
```

### 2. Create the local configuration

Clone this repository, then create a private environment file from the template:

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` and replace every placeholder with values from your own app registration. **Never commit `.env`.**

### 3. Start Grafana

```bash
docker compose up -d
docker compose ps
```

Open `http://localhost:3000` on the same machine. The Compose file binds the service to `127.0.0.1`, so it is not published on all network interfaces. Change the mapping only when you intentionally need a different local port or deployment topology.

On a fresh data volume, Grafana commonly prompts you to change the initial local administrator password. Use the credentials configured for your own instance; do not rely on defaults after first setup.

### 4. Configure Entra ID

Follow the [end-to-end guide](docs/end-to-end-guide.md) for app registration, callback URI, client credential handling, application roles, group assignment and verification.

## Security and privacy notes

- `.env.example` contains placeholders only. Keep `.env` private and excluded from Git.
- Never publish client secrets, tokens, tenant IDs, app/client IDs, user principal names, group object IDs, screenshots with account details, sign-in logs, or internal hostnames.
- The callback and `localhost` endpoint shown here are generic local-development examples, not production endpoints.
- The sample port binding is loopback-only. Do not remove `127.0.0.1` or expose Grafana externally without a deliberate secure deployment design.
- Use HTTPS, a trusted DNS name, secure secret storage, least-privilege assignments and an operational access/recovery plan for remote environments.

## Test outcome

The lab was validated with two distinct test roles: an administrator received Grafana server-admin privileges and organisation Admin access; a read-only test identity received Viewer access. User identities and tenant-specific configuration have intentionally been omitted from this public documentation.

## Not covered

Production reverse-proxy/TLS deployment, automated secret rotation, Conditional Access policy design, token capture/inspection, automated provisioning/deprovisioning and integration with a second application are follow-up exercises, not claims of completed testing.

## References

- [Grafana: Configure Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: Add app roles to an application and receive them in a token](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Configure token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)

## License

MIT. See [LICENSE](LICENSE).