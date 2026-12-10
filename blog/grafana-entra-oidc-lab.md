---
title: "Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID"
description: "A practical walkthrough of local Grafana deployment, Microsoft Entra OIDC sign-in and application-role-based authorisation."
tags: ["Microsoft Entra ID", "OIDC", "SSO", "Grafana", "Docker", "IAM", "RBAC", "Home Lab"]
---

# Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID

I wanted a practical way to understand enterprise identity integration beyond reading about OAuth, OpenID Connect and role-based access control. I chose Grafana OSS because it provides a native Microsoft Entra ID authentication provider and supports application-role mapping.

## What the lab demonstrates
- Grafana OSS 13.4.0 in Docker Compose.
- Single-tenant Entra web app registration.
- OIDC sign-in through Entra.
- Application roles assigned to security groups.
- Role synchronisation into Grafana.
- Separation of organisation Admin from server-wide Grafana Admin.

The public version uses generic names and placeholders, excluding tenant-specific identifiers, user principal names, secrets and identifying screenshots.

## Architecture: control plane and runtime plane

![Expanded Grafana and Entra OIDC architecture](../architecture/oidc-architecture.svg)

**Control plane:** an Entra administrator creates the app registration, configures the OIDC client and callback, defines application roles, and uses the enterprise application/service principal to assign security groups to those roles.

**Runtime plane:** a user opens Grafana. Grafana redirects the browser to Entra's authorization endpoint. Entra authenticates the user and evaluates the existing role assignment. The browser returns to Grafana's `/login/azuread` callback, Grafana completes token exchange/validation, reads role information and maps it to Grafana permissions.

The group-to-role assignment is an administrative configuration relationship, not an Entra node sending a request to itself during sign-in.

## Local deployment

The lab uses Grafana OSS 13.4.0 and loopback-only binding:

```yaml
services:
  grafana:
    image: grafana/grafana:13.4.0
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    volumes:
      - grafana_data:/var/lib/grafana
volumes:
  grafana_data:
```

Create `.env` from `.env.example`, replace placeholders locally and start with `docker compose up -d`. The local URL is `http://localhost:3000`; it is not a production endpoint.

## Entra configuration

Register a single-tenant Web app and use the Grafana callback `http://localhost:3000/login/azuread`. Create a client secret and store its Value only in local `.env` or a secret manager. Never commit it.

Define app roles `GrafanaAdmin` (server-wide administrator) and `Viewer` (read-only organisation access). Create security groups and assign them to the matching roles through the Enterprise application **Users and groups** page. Direct group membership was used for this assignment scenario.

## Validation

Two separate identities were tested. The administrator received Grafana server-admin privileges and organisation Admin access. The viewer received no server-admin privileges and the Viewer organisation role. Grafana showed the permission source as synchronised through AzureAD. Real identities and tenant details are excluded from this public version.

## What I learned
- OIDC is the authentication layer; role assignment is an authorisation concern.
- Redirect URIs must match the application's callback exactly.
- Client secrets must remain private.
- Entra app roles provide an application-specific authorisation vocabulary.
- Security groups make role assignment manageable.
- `Admin` and `GrafanaAdmin` are different levels of Grafana privilege.
- Least privilege means tightly controlling server-admin assignments.

## Production considerations

This is a local learning lab, not a production architecture. Remote deployment requires HTTPS, trusted DNS, external `root_url`, secure secret storage/rotation, tenant restrictions, least-privilege assignment, MFA/Conditional Access as appropriate, monitoring and a tested recovery process.

## References
- [Grafana Entra ID authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose](https://docs.docker.com/compose/)
