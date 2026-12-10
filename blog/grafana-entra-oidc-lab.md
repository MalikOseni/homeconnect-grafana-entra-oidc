---
title: "Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID"
description: "A practical walkthrough of local Grafana deployment, Microsoft Entra OIDC sign-in and application-role-based authorisation."
tags: ["Microsoft Entra ID", "OIDC", "SSO", "Grafana", "Docker", "IAM", "RBAC", "Home Lab"]
---

# Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID

I wanted a practical way to understand enterprise identity integration beyond reading about OAuth, OpenID Connect and role-based access control. The goal was to build a small lab where an application could authenticate through Microsoft Entra ID and receive application permissions centrally through assigned roles.

For the application, I chose Grafana OSS. It provides a native Microsoft Entra ID authentication provider and supports application-role mapping.

This post documents the lab from container deployment through administrator and viewer tests. The same pattern can be adapted for another OIDC-compatible application, although each application has its own callback URI and claim-mapping requirements.

## What the lab demonstrates

- Grafana OSS running in Docker Compose.
- A single-tenant Entra web app registration.
- OIDC sign-in through Entra ID.
- Application roles assigned to security groups.
- Role synchronisation into Grafana.
- Separation of organisation Admin from server-wide Grafana Admin.

The public version intentionally uses generic account, group and application names. It does not disclose tenant-specific identifiers, user principal names, secrets, internal hostnames or screenshots of account details.

## Architecture

![OIDC architecture](../architecture/oidc-architecture.svg)

The browser opens Grafana. Grafana redirects the user to Entra ID. Entra authenticates the user and evaluates their application-role assignment, then returns the authorization response and tokens. Grafana validates the response and maps the role claim to an application permission.

## Running Grafana locally

The lab uses a pinned Grafana image and a local-only port binding:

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

The loopback binding means the service is intended to be reached from the same machine. The local example address is `http://localhost:3000`; it is not a production URL or a remotely accessible endpoint.

Create a private `.env` file from `.env.example`, replace placeholders locally, then start the service:

```bash
cp .env.example .env
chmod 600 .env
docker compose up -d
docker compose ps
```

## Registering the application in Entra ID

Create a single-tenant Web app registration for the Grafana lab. Use the callback URI expected by Grafana's native Entra provider:

```text
http://localhost:3000/login/azuread
```

The URI must match the port mapping and the Grafana callback path exactly. Record the client ID and tenant ID privately; do not publish them. Create a client secret and store its **Value** only in the local `.env` file or a secret manager. Never commit it.

## Configuring Grafana OIDC

The environment variables in `.env.example` show the required configuration shape. Replace the client ID, secret and tenant placeholders locally. The configuration enables Grafana's native Entra provider, uses the authorization and token endpoints for the selected tenant, requests OIDC identity scopes, enables PKCE and allows deliberate mapping of the `GrafanaAdmin` app role.

Do not dump the full container environment or logs into public issue trackers: the environment contains a client secret and operational logs may contain identifying information.

## Application roles and groups

I defined two generic app roles:

| Display name | Role value | Purpose |
|---|---|---|
| Grafana Server Admin | `GrafanaAdmin` | Server-wide administrator |
| Grafana Viewer | `Viewer` | Read-only organisation access |

Then I created security groups and assigned each group to its corresponding role through the Enterprise application **Users and groups** page. Direct group membership is required for this assignment scenario; nested group membership does not work as expected.

The useful enterprise pattern is the separation of concerns: groups organise people, app roles define the application-specific authorisation contract, and Grafana maps the resulting role claim into its own permission model.

## Validation

I tested two separate identities. The administrator received Grafana server-admin privileges and organisation Admin access. The viewer received no server-admin privileges and the Viewer organisation role. Grafana displayed the permission source as synchronised through AzureAD.

The public documentation deliberately does not include actual email addresses, tenant IDs, group object IDs or screenshots containing account information.

## What I learned

- OIDC is the authentication layer; role assignment is an authorisation concern.
- The redirect URI must match the application's callback exactly.
- Client IDs identify the OAuth client; client secrets authenticate the confidential client and must remain private.
- Entra app roles provide an application-specific authorisation vocabulary.
- Security groups make role assignment manageable.
- `Admin` and `GrafanaAdmin` are different levels of Grafana privilege.
- Least privilege means tightly controlling who can receive server-admin permissions.

## Reusing the pattern

For another OIDC application, register a separate client, use its exact callback URI, define role values that the application supports, assign groups, configure claim mapping and test administrator, read-only, unassigned and disabled-user scenarios. Do not copy Grafana's callback path or role values into another application unless that application explicitly requires them.

## Production considerations

This is a local learning lab, not a production architecture. A remote deployment requires HTTPS, a trusted DNS name, an externally configured `root_url`, secure secret storage and rotation, appropriate tenant restrictions, least-privilege role assignment, Conditional Access/MFA as appropriate, monitoring and a tested recovery process.

## References

- [Grafana documentation: Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)
