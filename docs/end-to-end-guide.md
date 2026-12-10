# End-to-end guide: Grafana OSS + Microsoft Entra ID OIDC

This follows the two planes in the architecture: configure Entra access in the control plane, then test sign-in and permission mapping in the runtime plane. Replace placeholders locally; do not publish tenant identifiers or credentials.

## 1. Control-plane setup

1. In Microsoft Entra admin center, go to **Entra ID → App registrations → New registration**.
2. Use a generic name such as `Grafana-OIDC-Lab`.
3. Select **Accounts in this organizational directory only (Single tenant)** for this lab.
4. Add a **Web** redirect URI: `http://localhost:3000/login/azuread`.
5. Register the application and record the Application (client) ID and Directory (tenant) ID privately.
6. Under **Certificates & secrets**, create a client secret. Copy its **Value**, not Secret ID, and store it only in local `.env` or a secret manager.

The callback must match Grafana's callback path and port. A remote deployment requires a different HTTPS callback.

## 2. Deploy Grafana

Requirements: Docker Engine/Compose and an Entra tenant with permission to register apps and assign groups.

```bash
git clone https://github.com/MalikOseni/homeconnect-grafana-entra-oidc.git
cd homeconnect-grafana-entra-oidc
cp .env.example .env
chmod 600 .env
```

Edit `.env` and replace placeholders. Never commit it.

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

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 grafana
```

Open `http://localhost:3000` from the same machine. The loopback binding is intentional.

## 3. Configure the Entra provider

The `.env.example` contains placeholders and the following configuration shape:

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

Use the same tenant ID in both endpoints and the allowed-organisations setting. `.env` is passed to the container; do not dump the full container environment because it includes the secret.

## 4. Define app roles and groups

In **App registrations → your Grafana app → App roles**, create:

| Display name | Allowed member types | Value | Purpose |
|---|---|---|---|
| Grafana Server Admin | Users/Groups | `GrafanaAdmin` | Server-wide administrator |
| Grafana Viewer | Users/Groups | `Viewer` | Read-only organisation access |

`Admin` and `GrafanaAdmin` are different: `Admin` is organisation-level; `GrafanaAdmin` can grant server-wide administrator privileges when enabled.

Create security groups `SG-Grafana-Administrators` and `SG-Grafana-Viewers`, add dedicated test identities as direct members, then go to **Enterprise applications → your Grafana application → Users and groups** and assign each group to its matching role. Use direct group membership for this tested pattern rather than relying on nested groups.

This is the control-plane relationship in the diagram; it is configured before the user signs in.

## 5. Runtime sign-in and validation

1. Open `http://localhost:3000`.
2. Select Microsoft Entra ID sign-in and authenticate with a test identity.
3. Confirm the browser returns to `/login/azuread` and Grafana creates a session.
4. Use separate browser profiles/private windows to test the administrator and viewer.
5. In Grafana, open **Administration → Users and access → Users**.

Expected results recorded for the lab:

| Test identity | Grafana Admin | Main organisation role | Permission source |
|---|---|---|---|
| Administrator test user | Yes | Admin | Synced via AzureAD |
| Viewer test user | No | Viewer | Synced via AzureAD |

Authentication success alone does not prove correct authorization. Check the role and permission source. The native Entra provider handles the app-role mapping documented here; a custom `role_attribute_path` is not required for this configuration.

## 6. Useful commands

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=60 grafana
docker compose logs -f grafana
docker compose down
```

`docker compose down` keeps the named data volume by default. Do not add `-v` unless you intend to delete persistent Grafana data.

## 7. Security and limitations

This is a local learning lab, not production-ready. Before exposing Grafana beyond localhost, use HTTPS and trusted DNS, configure external `root_url`, register the exact HTTPS callback, store/rotate secrets securely, restrict tenant access, limit `GrafanaAdmin`, review automatic sign-up/default-role behaviour, apply MFA/Conditional Access as appropriate, maintain break-glass access and review logs.

Production reverse-proxy/TLS, automated secret rotation, Conditional Access policy design, automated provisioning/deprovisioning and a second live OIDC app are not claimed as completed tests.

## References
- [Grafana Entra ID authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: App roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose](https://docs.docker.com/compose/)
