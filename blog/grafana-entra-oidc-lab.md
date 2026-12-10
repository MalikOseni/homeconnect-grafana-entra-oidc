---
title: "Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID"
description: "A practical walkthrough of local Grafana deployment, Microsoft Entra OIDC sign-in and application-role-based authorisation."
tags: ["Microsoft Entra ID", "OIDC", "SSO", "Grafana", "Docker", "IAM", "RBAC", "Home Lab"]
---

# Building a Local OIDC SSO Lab: Grafana OSS with Microsoft Entra ID

I wanted a practical way to understand enterprise identity integration beyond reading about OAuth, OpenID Connect and role-based access control. The goal was to build a lab where an application authenticates through Microsoft Entra ID and receives application permissions centrally through assigned roles.

I chose Grafana OSS because it provides a native Microsoft Entra ID authentication provider and supports application-role mapping.

This post documents the lab from container deployment through administrator and viewer tests. The same broad pattern can be adapted for another OIDC-compatible application, although each application has its own callback URI and claim-mapping requirements.

## What the lab demonstrates

- Grafana OSS 13.4.0 running in Docker Compose.
- A single-tenant Entra web app registration.
- OIDC sign-in through Entra ID.
- Application roles assigned to security groups.
- Role synchronisation into Grafana.
- Separation of organisation Admin from server-wide Grafana Admin.

The public version uses generic application and group names and placeholders. It does not disclose tenant-specific identifiers, user principal names, secrets, internal hostnames or account screenshots.

## Architecture: control plane and runtime plane

![Expanded Grafana and Entra OIDC architecture](../architecture/oidc-architecture.svg)

The architecture is deliberately split into two views.

**Control plane:** an Entra administrator creates the app registration, configures the OIDC client and callback, defines the application roles, and uses the enterprise application (service principal) to assign security groups to those roles. This is where access is provisioned.

**Runtime plane:** a user opens Grafana. Grafana redirects the browser to Entra's authorization endpoint. Entra authenticates the user and evaluates the existing role assignment. The browser returns to Grafana's `/login/azuread` callback, Grafana completes the token exchange/validation, reads the role information and maps it to Grafana permissions.

This distinction matters: the group-to-role assignment is an administrative configuration relationship, not an Entra node sending a request to itself during sign-in.

## Running Grafana locally

The lab uses a pinned image and loopback-only port binding:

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

The service is intended to be reached from the same machine at `http://localhost:3000`. It is not a production or remote-access URL.

Create a private `.env` file from `.env.example`, replace placeholders locally and start the service:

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

The URI must match the port mapping and callback path exactly. Record the client ID and tenant ID privately. Create a client secret and store its **Value** only in the local `.env` file or a secret manager.

## Application roles and groups

I defined two generic app roles:

| Display name | Role value | Purpose |
|---|---|---|
| Grafana Server Admin | `GrafanaAdmin` | Server-wide administrator |
| Grafana Viewer | `Viewer` | Read-only organisation access |

Then I created security groups and assigned each group to its corresponding role through the Enterprise application **Users and groups** page. Direct group membership was used for this assignment scenario.

The enterprise pattern separates concerns: groups organise people, app roles define the application's authorisation contract, Entra emits assigned role information in the token's `roles` claim, and Grafana maps that role to its own permission model.

## Validation

I tested two separate identities. The administrator received Grafana server-admin privileges and organisation Admin access. The viewer received no server-admin privileges and the Viewer organisation role. Grafana displayed the permission source as synchronised through AzureAD.

Actual email addresses, tenant IDs, group object IDs and identifying screenshots are intentionally excluded from this public version.

## What I learned

- OIDC is the authentication layer; role assignment is an authorisation concern.
- The redirect URI must match the application's callback exactly.
- Client IDs identify the OAuth client; client secrets authenticate the confidential client and must remain private.
- Entra app roles provide an application-specific authorisation vocabulary.
- Security groups make role assignment manageable.
- `Admin` and `GrafanaAdmin` are different levels of Grafana privilege.
- Least privilege means tightly controlling who can receive server-admin permissions.

## Reusing the pattern

For another OIDC application, register a separate client, use its exact callback URI, define role values the application supports, assign groups, configure claim mapping and test administrator, read-only, unassigned and disabled-user scenarios. Do not copy Grafana's callback path or role values into another application unless that application explicitly requires them.

## Production considerations

This is a local learning lab, not a production architecture. A remote deployment requires HTTPS, a trusted DNS name, an externally configured `root_url`, secure secret storage and rotation, appropriate tenant restrictions, least-privilege role assignment, Conditional Access/MFA as appropriate, monitoring and a tested recovery process.

## References

- [Grafana documentation: Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)
