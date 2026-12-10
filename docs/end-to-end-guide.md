# End-to-end guide: Grafana OSS + Microsoft Entra ID OIDC

This guide records the local lab from Docker deployment through Entra application configuration, OIDC sign-in, app-role assignment and Grafana permission verification. It follows the two planes in [the architecture diagram](../architecture/oidc-architecture.svg): the control plane is configured first; the runtime plane is exercised during sign-in.

> Use your own tenant values locally. This public guide intentionally contains only generic names and placeholders.

## 1. Architecture and components

### Control plane

1. An Entra administrator creates an app registration for Grafana.
2. The app registration defines the OIDC client, callback URI and application roles.
3. Entra creates/uses the tenant-local enterprise application (service principal).
4. Security groups are assigned to application roles through the enterprise application.
5. Test identities are placed in the intended groups.

### Runtime plane

1. A user opens the local Grafana URL.
2. Grafana initiates an OIDC authorization request and redirects the browser to Entra.
3. Entra authenticates the user and evaluates their application-role assignment.
4. Entra redirects the browser to Grafana's callback URI.
5. Grafana completes the token exchange/validation and receives role information in the token claims.
6. Grafana maps the app role to Grafana permissions and establishes a session.

### Components

- **Grafana OSS:** OIDC relying party (RP).
- **Microsoft Entra ID:** OIDC identity provider (IdP).
- **App registration:** client metadata, redirect URI and app-role definitions.
- **Enterprise application/service principal:** tenant-local application instance and user/group role assignments.
- **Security groups:** membership-based delegation.
- **Application roles:** application-specific authorization values emitted in the `roles` claim.
- **Local `.env`:** private runtime configuration passed into the Grafana container; it contains the client secret and must not be committed.

## 2. Prerequisites

- Docker-compatible runtime, Docker CLI and Docker Compose.
- Entra tenant permissions to register applications and assign users/groups.
- Two dedicated test identities: one administrator and one viewer.
- A browser with separate profiles/private windows for isolated tests.

## 3. Prepare the local environment

Confirm Docker is running:

```bash
docker info
```

Clone the repository and create a private environment file:

```bash
git clone https://github.com/MalikOseni/homeconnect-grafana-entra-oidc.git
cd homeconnect-grafana-entra-oidc
cp .env.example .env
chmod 600 .env
```

Edit `.env` and replace every placeholder with values from your tenant. Never commit it.

## 4. Deploy Grafana

The Compose service uses a pinned image and loopback-only binding:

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

Start and inspect:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 grafana
```

Open `http://localhost:3000` from the same machine. The loopback binding is intentional.

## 5. Configure the Entra app registration (control plane)

1. Open the Microsoft Entra admin center.
2. Go to **Entra ID → App registrations → New registration**.
3. Use a generic name such as `Grafana-OIDC-Lab`.
4. Select **Accounts in this organizational directory only (Single tenant)** for this single-tenant lab.
5. Under Redirect URI, select **Web**.
6. Add the exact local callback:

   ```text
   http://localhost:3000/login/azuread
   ```

7. Register the application.
8. Record the Application (client) ID and Directory (tenant) ID privately. Do not publish these values.

The redirect URI must match the callback path and port used by Grafana. If the local port changes, update the URI to match. A remote deployment requires a different HTTPS callback.

## 6. Create and protect the client credential

1. In the app registration, open **Certificates & secrets**.
2. Create a client secret for the lab.
3. Copy the secret **Value** at creation time; it is not the Secret ID.
4. Store it only in the local `.env` file or an appropriate secret manager.

Never include the secret in source control, screenshots or logs. Track expiry and rotate it deliberately.

## 7. Configure the Grafana Entra provider

The public `.env.example` shows the configuration shape:

```dotenv
GF_AUTH_AZUREAD_ENABLED=true
GF_AUTH_AZUREAD_NAME=Microsoft Entra ID
GF_AUTH_AZUREAD_ALLOW_SIGN_UP=true
GF_AUTH_AZUREAD_AUTO_LOGIN=false

GF_AUTH_AZUREAD_CLIENT_AUTHENTICATION=client_secret_post
GF_AUTH_AZUREAD_CLIENT_ID=YOUR_APPLICATION_CLIENT_ID
GF_AUTH_AZUREAD_CLIENT_SECRET=YOUR_CLIENT_SECRET_VALUE

GF_AUTH_AZUREAD_AUTH_URL=https://login.microsoftonline.com/YOUR_TENANT_ID/oauth2/v2.0/authorize
GF_AUTH_AZUREAD_TOKEN_URL=https://login.microsoftonline.com/YOUR_TENANT_ID/oauth2/v2.0/token
GF_AUTH_AZUREAD_ALLOWED_ORGANIZATIONS=YOUR_TENANT_ID

GF_AUTH_AZUREAD_SCOPES=openid email profile
GF_AUTH_AZUREAD_USE_PKCE=true
GF_AUTH_AZUREAD_ALLOW_ASSIGN_GRAFANA_ADMIN=true
```

Replace placeholders locally. Use the same tenant ID in the endpoint URLs and allowed-organisations setting. The client secret is passed to the container through `env_file`; it is not part of the diagram or public repository values.

After editing configuration, reconcile the service:

```bash
docker compose up -d
```

You can check a non-secret setting without dumping the full environment:

```bash
docker compose exec grafana printenv GF_AUTH_AZUREAD_ALLOW_ASSIGN_GRAFANA_ADMIN
```

Do not print or share the complete container environment.

## 8. Create application roles (control plane)

In **Entra ID → App registrations → your Grafana app → App roles**, define the application roles:

| Display name | Allowed member types | Value | Purpose |
|---|---|---|---|
| Grafana Server Admin | Users/Groups | `GrafanaAdmin` | Server-wide administrator |
| Grafana Viewer | Users/Groups | `Viewer` | Read-only organisation access |

The role **Value** is the claim value Grafana interprets. Do not confuse `Admin` with `GrafanaAdmin`: the former is organisation-level; the latter can grant server-wide administrator privileges when the relevant setting is enabled.

## 9. Create groups and assign roles (control plane)

Create two security groups, for example:

- `SG-Grafana-Administrators`
- `SG-Grafana-Viewers`

Add dedicated test identities as direct members. Then go to **Enterprise applications → your Grafana application → Users and groups** and assign:

| Group | Application role |
|---|---|
| `SG-Grafana-Administrators` | Grafana Server Admin (`GrafanaAdmin`) |
| `SG-Grafana-Viewers` | Grafana Viewer (`Viewer`) |

For this tested assignment pattern, use direct group membership rather than relying on nested groups.

This is the control-plane relationship shown at the top of the diagram. It is configured before the user signs in; it is not a self-directed Entra request during the OIDC redirect.

## 10. Test OIDC sign-in (runtime plane)

1. Open `http://localhost:3000`.
2. Select Microsoft Entra ID sign-in.
3. Authenticate with a dedicated test identity.
4. Confirm the browser returns to Grafana at the registered callback.
5. Confirm the Grafana user session is created and the identity provider is shown as AzureAD / Entra ID.

Authentication success alone does not prove that the correct permissions were assigned.

## 11. Verify role-to-permission mapping

Sign in separately as the administrator and viewer identities. Use separate browser profiles or private windows to avoid reusing sessions.

In Grafana, navigate to **Administration → Users and access → Users** and inspect the users.

Expected results recorded for the lab:

| Test identity | Grafana Admin | Main organisation role | Permission source |
|---|---|---|---|
| Administrator test user | Yes | Admin | Synced via AzureAD |
| Viewer test user | No | Viewer | Synced via AzureAD |

The public documentation intentionally omits actual user principal names and tenant details.

The standard native Entra provider handles the app-role mapping; a custom `role_attribute_path` is not required for this documented configuration. Review strict role handling and the default role against your access policy before using the pattern outside a lab.

## 12. Useful commands

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=60 grafana
docker compose logs -f grafana
docker compose exec grafana printenv GF_AUTH_AZUREAD_ALLOW_ASSIGN_GRAFANA_ADMIN
docker compose down
```

`docker compose down` keeps the named data volume by default. Do not add `-v` unless you intend to delete Grafana's persistent data.

## 13. Security considerations and limitations

This is a local learning lab, not a production-ready deployment. Before exposing Grafana beyond localhost:

- Use HTTPS and a trusted DNS name; configure Grafana's external `root_url`.
- Register the exact HTTPS callback in Entra.
- Store secrets in a managed secret store and rotate them.
- Restrict tenant access and application assignment.
- Review automatic sign-up and default-role behaviour.
- Limit `GrafanaAdmin` to a tightly controlled group.
- Apply MFA and Conditional Access as appropriate.
- Maintain a tested break-glass administrator process.
- Review Grafana and Entra sign-in/audit logs.
- Back up Grafana's persistent data.

Not covered as completed tests: production reverse-proxy/TLS deployment, automated secret rotation, Conditional Access policy design, automated provisioning/deprovisioning or a second live OIDC application.

## References

- [Grafana: Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)
