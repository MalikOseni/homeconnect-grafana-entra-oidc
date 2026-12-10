# Reuse this OIDC pattern for another application

Do not copy Grafana's callback URI or role values blindly.

1. Identify the application as an OIDC relying party.
2. Determine exact callback URI, issuer/authority, scopes and client-authentication method.
3. Register a separate application in the identity provider.
4. Create a client credential or supported federated method.
5. Define application-specific roles and assign users/groups.
6. Configure issuer, client ID, credential and callback.
7. Test users with different roles and verify claim-to-permission mapping.
8. Document logout, session expiry, account disablement, secret rotation and access reviews.

| Setting | Reusable concept | Application-specific detail |
|---|---|---|
| Identity provider | Tenant / organisation | Issuer and authority endpoints |
| Client ID | OAuth client identifier | New app registration |
| Credential | Confidential-client authentication | Secret, certificate or federated credential |
| Redirect URI | Callback concept | Exact callback URL/path |
| Scopes | OIDC identity scopes | Scopes required by the app |
| Claims | Subject, name, email, roles | Claim names and formats |
| App roles | Authorisation categories | Values expected by the app |
| Group assignments | Group-based delegation | Which groups get which roles |
| Role mapping | Claim-to-permission mapping | App-specific mapping syntax |

Checklist: issuer/discovery URL, authorization/token endpoints, JWKS, client ID/credential, callback, scopes, user claims, role mapping, PKCE and client-authentication method. Prefer OIDC discovery (`/.well-known/openid-configuration`) when supported. Validate issuer, audience, signature, expiry, nonce and state according to the implementation.

Test admin, read-only, unassigned and disabled identities. Record only generic labels and redacted evidence; never publish credentials or tenant-specific identifiers.
