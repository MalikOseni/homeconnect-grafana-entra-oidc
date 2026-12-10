# Reuse this OIDC pattern for another application

This lab separates reusable identity-provider tasks from application-specific settings. Do not copy Grafana's callback URI or Grafana role values blindly.

## Reusable integration pattern

1. Identify the application as an OIDC relying party.
2. Determine its exact redirect/callback URI, issuer/authority URL, required scopes and client-authentication method.
3. Register a separate application in the identity provider.
4. Create a client credential or configure a supported keyless/federated method.
5. Define application-specific authorisation roles.
6. Assign users or security groups to those roles.
7. Configure the application with issuer, client ID, credential and callback settings.
8. Test sign-in with users who have different roles.
9. Inspect claims and verify that the application enforces the intended permissions.
10. Document secret rotation, logout, session expiry, account disablement and access reviews.

## What changes for each application?

| Setting | Reusable concept | Application-specific detail |
|---|---|---|
| Identity provider | Tenant / organisation | Issuer and authority endpoints |
| Client ID | OAuth client identifier | New app/client registration |
| Client credential | Confidential client authentication | New secret, certificate or federated credential |
| Redirect URI | Callback concept | Exact callback URL and path |
| Scopes | OIDC identity scopes | Scopes required by the app |
| Claims | `sub`, name, email, roles, etc. | Claim names and formats supported by the app |
| App roles | Authorisation categories | Values expected by the application |
| Group assignments | Group-based delegation | Which groups get which roles |
| Role mapping | Claim-to-permission mapping | App-specific mapping syntax and semantics |
| Logout | End-session concept | Provider and app logout support |

## Generic OIDC checklist

You may need to configure:
- Issuer URL / discovery metadata URL.
- Authorization endpoint.
- Token endpoint.
- JWKS URI / signing-key discovery.
- UserInfo endpoint (optional, depending on implementation).
- Client ID and secret or another supported client credential.
- Redirect URI.
- Scopes: normally `openid` plus the user attributes needed by the app.
- Claim mapping for username, email and display name.
- Role mapping for the `roles` claim or another application-supported claim.
- PKCE and client-authentication method.

Prefer OIDC discovery (`/.well-known/openid-configuration`) when the application supports it, instead of manually hard-coding endpoints. Validate issuer, audience, signature, expiry, nonce and state according to the application's supported flow.

## Moving between identity providers

The same broad architecture can be used with other identity providers, but provider configuration and claim issuance differ. For example, an Okta integration needs its own OIDC application, issuer, callback, client credential and claims/authorisation mapping. Do not assume it will emit an Entra-style `roles` claim by default.

## Reusable test matrix

| Test identity | IdP assignment | Expected permission | Result |
|---|---|---|---|
| Admin test user | Admin group / app role | Application administrator | Pass / Fail |
| Standard test user | Viewer/reader group / app role | Read-only | Pass / Fail |
| Unassigned test user | No application assignment | Denied or deliberate default | Pass / Fail |
| Disabled test user | Account disabled at IdP | Sign-in blocked on next authentication | Pass / Fail |

## Documentation template for the next integration

Record:
- Application name and environment (generic label only in public notes).
- Identity provider and issuer type (do not expose tenant identifiers).
- Client ID only in private operational records; never publish it.
- Exact callback URI only when it is a generic example; redact real hostnames.
- Scopes and claim mapping.
- Role definitions and values.
- Generic group-to-role assignment names.
- Secret storage and expiry/rotation process (never the secret itself).
- Login and least-privilege test evidence (redacted).
- Logout/session behaviour.
- Rollback and break-glass process.
