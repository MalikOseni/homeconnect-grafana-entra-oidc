# End-to-end guide: Grafana OSS + Microsoft Entra ID

This guide demonstrates a local integration using Grafana's native Microsoft Entra ID authentication provider, Docker Compose, Entra app roles and security-group assignments. Replace every placeholder with values from your own lab. Do not paste tenant-specific IDs, real usernames or credentials into this repository.

## 1. Understand the components

- **Grafana:** the application / relying party (RP).
- **Microsoft Entra ID:** the OpenID Connect identity provider (IdP).
- **App registration:** defines the OAuth client, redirect URIs and application roles.
- **Enterprise application (service principal):** the tenant-local instance used to assign users/groups to the application and its roles.
- **Application role:** an application-specific authorization value emitted in the `roles` claim.
- **Security group:** a maintainable way to assign the same application role to multiple users.

OIDC provides the authentication layer. The `roles` claim carries application-role information that Grafana uses for authorization.

## 2. Prerequisites

- A Docker-compatible runtime, Docker CLI and Docker Compose.
- A Microsoft Entra tenant where you can register applications and assign users/groups.
- Two test identities: one intended administrator and one intended viewer.
- Permissions appropriate to create app registrations, security groups and enterprise application assignments.

## 3. Start Docker and prepare the project

Start your Docker runtime and confirm that the daemon is reachable:

```bash
docker info
```

Clone this repository or create a working directory containing `compose.yaml`:

```bash
mkdir -p ~/grafana-entra-oidc-lab
cd ~/grafana-entra-oidc-lab
```

Create your local configuration from the template:

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` locally. Never commit it.

## 4. Start Grafana

The supplied Compose file uses a pinned image and binds the service to the loopback interface:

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

The `127.0.0.1` binding makes the service accessible from the same machine only. Do not remove this binding or publish the service externally as a casual troubleshooting step.

Start and inspect the service:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=50 grafana
```

If your installation uses the standalone Compose command, use `docker-compose` instead.

Open `http://localhost:3000` on the same machine. This is a generic local-only endpoint, not a production URL.

## 5. Register Grafana in Microsoft Entra ID

1. Open the Microsoft Entra admin center.
2. Select **Entra ID → App registrations → New registration**.
3. Choose a generic name such as `Grafana-OIDC-Lab`.
4. Select **Accounts in this organizational directory only (Single tenant)** for a single-tenant lab.
5. Under Redirect URI, select **Web**.
6. Add the Grafana callback URI:

   ```text
   http://localhost:3000/login/azuread
   ```

7. Register the application.
8. Record the Application (client) ID and Directory (tenant) ID privately. Do not add them to public documentation or screenshots.

The callback must match Grafana's callback exactly. For another local port, adjust the callback to the same port used in the Compose mapping. A remote deployment requires its own externally reachable HTTPS URL and exact callback registration.

## 6. Create a client credential

1. In the app registration, open **Certificates & secrets**.
2. Create a client secret for the lab.
3. Copy the secret **Value** when it is created. Do not confuse it with the Secret ID.
4. Store the value only in the local `.env` file or an appropriate secret manager.

Never include a real secret in source control, screenshots or documentation. Plan for expiration and rotation. For supported hosting environments, consider a suitable federated/workload identity option rather than a long-lived client secret.

## 7. Configure Grafana's Entra provider

The public `.env.example` contains placeholders. The relevant shape is:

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

Replace the placeholders locally. Use the same tenant ID in both endpoint URLs and `ALLOWED_ORGANIZATIONS`. Restrict access to the intended tenant(s). The `GrafanaAdmin` role is highly privileged; only enable its assignment when you deliberately intend to map a trusted Entra role to server-admin access.

The environment file is passed into the container through `env_file`. Recreate the service after editing configuration:

```bash
docker compose up -d
```

You may verify a non-secret setting without dumping the entire environment:

```bash
docker compose exec grafana printenv GF_AUTH_AZUREAD_ALLOW_ASSIGN_GRAFANA_ADMIN
```

Do not print or share the complete container environment because it contains the client secret.

## 8. Test basic SSO

1. Open the local Grafana page.
2. Select Microsoft Entra ID sign-in.
3. Authenticate with a dedicated test identity.
4. Confirm the browser returns to Grafana.
5. Inspect the user's profile and verify the identity provider is shown as AzureAD / Entra ID.

Authentication success does not by itself prove correct authorization. Continue with role assignment and permission testing.

## 9. Create application roles

In **Entra ID → App registrations → your Grafana app → App roles**, create roles with values supported by Grafana's native Entra provider.

| Display name | Allowed member types | Value | Purpose |
|---|---|---|---|
| Grafana Server Admin | Users/Groups | `GrafanaAdmin` | Server-wide administrator |
| Grafana Viewer | Users/Groups | `Viewer` | Read-only organisation access |

The `Value` is important: it is emitted in the token's `roles` claim and interpreted by Grafana. `Admin` and `GrafanaAdmin` are different: `Admin` is organisation-level access, while `GrafanaAdmin` can grant server-wide administrator privileges when the relevant setting is enabled.

## 10. Create groups and assign roles

Create two security groups with generic names, for example:

- `SG-Grafana-Administrators`
- `SG-Grafana-Viewers`

Add dedicated test identities as direct members. Then navigate to:

**Enterprise applications → your Grafana application → Users and groups**

Assign:

| Group | Application role |
|---|---|
| `SG-Grafana-Administrators` | Grafana Server Admin (`GrafanaAdmin`) |
| `SG-Grafana-Viewers` | Grafana Viewer (`Viewer`) |

For this assignment scenario, users should be direct members of the assigned groups; nested group membership is not supported as expected by the Entra-to-Grafana assignment flow.

The separation is useful in enterprise environments:
- App roles define the authorisation vocabulary understood by the application.
- Groups provide a manageable way to assign those roles to multiple users.
- Entra emits assigned application roles in the `roles` claim.
- Grafana's native Entra provider maps the roles to Grafana permissions.

## 11. Verify role synchronisation

Sign in separately as each test identity. Use separate browser profiles or a private window to avoid session overlap.

In Grafana, navigate to **Administration → Users and access → Users**, then inspect each test user's permissions.

Expected results:

| Test identity | Grafana Admin | Main organisation role | Permission source |
|---|---|---|---|
| Administrator test user | Yes | Admin | Synced via AzureAD |
| Viewer test user | No | Viewer | Synced via AzureAD |

The public guide intentionally omits real user principal names and tenant details. The **Synced via AzureAD** label is useful evidence that Grafana is synchronising permissions from the identity provider.

For this standard native-provider flow, the app-role mapping is handled by Grafana; a custom `role_attribute_path` is not required. Review strict role handling and the default role in accordance with your access policy before using this pattern beyond a lab.

## 12. Useful commands

```bash
# Start / reconcile
docker compose up -d

# Status
docker compose ps

# Recent logs
docker compose logs --tail=60 grafana

# Follow logs
docker compose logs -f grafana

# Verify one non-secret setting
docker compose exec grafana printenv GF_AUTH_AZUREAD_ALLOW_ASSIGN_GRAFANA_ADMIN

# Stop without deleting persistent data
docker compose down
```

`docker compose down` keeps the named data volume by default. Do not add `-v` unless you deliberately intend to delete Grafana's persistent data.

## 13. Security considerations

This is a local learning lab, not a production-ready deployment. Before exposing Grafana beyond localhost:

- Use HTTPS with a trusted certificate and set Grafana's external `root_url`.
- Register the exact HTTPS callback URI in Entra.
- Store secrets in a managed secret store and define a rotation process.
- Restrict tenant access and application assignment.
- Review whether automatic sign-up is appropriate.
- Consider strict role mapping and a deliberate default-role strategy.
- Apply MFA and Conditional Access as appropriate.
- Keep a tested break-glass administrator process.
- Review Grafana and Entra sign-in/audit logs.
- Avoid assigning `GrafanaAdmin` to broad groups.

## References

- [Grafana: Configure Microsoft Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Learn: Add app roles to an application and receive them in a token](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft Learn: Configure token claims, groups and app roles](https://learn.microsoft.com/en-us/security/zero-trust/develop/configure-tokens-group-claims-app-roles)
- [Docker Compose documentation](https://docs.docker.com/compose/)
