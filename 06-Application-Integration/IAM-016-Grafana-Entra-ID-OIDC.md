# IAM-016 — Grafana Integration with Microsoft Entra ID (OAuth 2.0 / OIDC)

**BarryTech Enterprise IAM Lab**  
**Date:** December 26, 2026  
**Prerequisite:** IAM-015A (Keycloak Infrastructure), IAM-015B (SAML Federation)  
**Status:** Grafana HTTPS, direct Entra SSO, Admin and Viewer tests passed.

## 1. Objective

I deployed Grafana as a server-side web application and integrated it directly with Microsoft Entra ID using OpenID Connect and the OAuth 2.0 authorization code flow. I configured application-level authorization through Entra app roles and verified that users assigned Admin and Viewer received the corresponding Grafana access.

This lesson documents the infrastructure and identity configuration. The Ubuntu VM, Docker installation, DNS infrastructure and BarryTech root CA were already established during IAM-015A and are reused rather than recreated. IAM-017 documents the subsequent brokered integration using Keycloak.

## 2. Architecture

```mermaid
flowchart LR
    U["Employee / browser"] --> G["Grafana — HTTPS"]
    G <-->|"OIDC + OAuth 2.0"| E["Microsoft Entra ID"]
    E --- A["Entra application roles and assignments"]
    G --- DB["Grafana local SQLite database"]
```

| Component | Responsibility |
|---|---|
| Microsoft Entra ID | OpenID Provider and OAuth authorization server; authenticates identities and issues tokens |
| Grafana | Confidential OIDC client / relying party; authenticates external identity and enforces local RBAC |
| Entra app registration | Defines the OAuth client, callback URLs, credentials and app roles |
| Enterprise application | Local service principal for tenant-specific access, assignments, consent and sign-in logs |
| Nginx | Terminates HTTPS and proxies requests to the Grafana container |
| BarryTech Lab Root CA | Trust anchor for internally issued HTTPS certificates |
| Docker named volume | Persists Grafana users, dashboards, database and UI-based SSO configuration |

### 2.1 Environment

| Item | Configuration |
|---|---|
| Application host | srv-app01 — 192.168.1.150 |
| Internal domain | corp.barry-tech.com |
| Internal DNS | DC01 192.168.1.110; DC02 192.168.1.111 |
| Public application URL (internal DNS / LAN only) | https://grafana.corp.barry-tech.com |
| Grafana image | grafana/grafana:13.4.1-ubuntu |
| Container name | grafana |
| Published port | 127.0.0.1:3000:3000 |
| Compose directory | ~/iam-lab/grafana |
| Database / persistent storage | SQLite; grafana_data:/var/lib/grafana |
| Reverse proxy | Ubuntu Nginx |
| Entra tenant | barry-tech.com (single tenant) |
| Direct integration callback | https://grafana.corp.barry-tech.com/login/azuread |

## 3. Main IAM concepts

### 3.1 OAuth 2.0 vs OpenID Connect

OAuth 2.0 is an authorization framework: a client receives limited access to a protected resource. It supports access on behalf of a user (delegated) and app-only access (client credentials). OIDC adds a standardized authentication layer to OAuth, including the ID token. Grafana uses OIDC to establish the user's identity and uses claims to determine local authorization.

| Artifact | Purpose |
|---|---|
| Authorization code | Short-lived, one-time intermediate value exchanged at the token endpoint |
| ID token | Identity evidence intended for the OIDC client |
| Access token | Access to the intended protected API/resource |
| Refresh token | Obtain fresh tokens without interactive login when allowed |
| Session cookie | Maintains the application's browser session; separate from the tokens |

### 3.2 Confidential client and credential handling

Grafana can protect a server-side client credential, making it a confidential client. A client ID identifies an app; a client secret authenticates the application, not the human user. Public clients (SPA/native apps) cannot safely protect shared secrets. PKCE binds an authorization code to the initiating transaction using a random verifier and S256 challenge. A confidential client can use both a secret and PKCE.

Never publish secrets, tokens, session cookies, raw authorization codes, private keys or personal identifiers. Store secrets privately, rotate them before expiration and document only placeholders.

### 3.3 Authorization code flow

1. Browser opens Grafana and selects Microsoft sign-in.
2. Grafana constructs an authorization request: client ID, redirect URI, response_type=code, scopes, state, PKCE challenge and nonce when applicable.
3. Entra authenticates the user and evaluates assignment, applicable Conditional Access and consent.
4. Browser returns to /login/azuread with an authorization code and state.
5. Grafana validates the callback context and exchanges the code using its client authentication and PKCE verifier.
6. Entra returns tokens to Grafana's backend.
7. Grafana resolves identity and role, creates/updates its local user and establishes a session.

The authorization code is delivered through the browser; the backend token exchange generally is not visible in browser DevTools. A redirect URI is the application's receiving endpoint, not the provider's authorization endpoint.

### 3.4 App registration vs enterprise application

| App registration | Enterprise application |
|---|---|
| Application object: app definition in its home tenant | Service principal: local security identity in a tenant |
| Client ID, redirect URIs, credentials and app role definitions | User/group assignments, consent grants, app access properties and sign-in logs |
| One definition can serve multiple tenants | Typical multi-tenant app has a service principal per consuming tenant |

Registering an app in the Entra portal normally creates its home-tenant service principal. The two objects have separate object IDs, but reference the same Application (client) ID.

### 3.5 Assignment, consent and authorization

- Assignment controls who may sign into an application when assignment is required.
- Consent governs requested API permissions; admin consent may be required by tenant policy. It is not an app-role assignment.
- Conditional Access governs conditions of authentication, such as MFA, device and risk policy.
- App roles describe application-specific privileges. Grafana interprets their values and enforces the actual permissions.
- OIDC scopes (openid, profile, email) request identity information; they are not the same thing as Grafana roles. Delegated API permissions are represented by scopes for that resource; app-only API permissions frequently use a roles claim.

## 4. Deploy Grafana using existing Docker infrastructure

Skip this section when rebuilding only authentication. The existing Grafana container, named volume, Nginx, certificates and DNS should be preserved.

On srv-app01:

```bash
mkdir -p ~/iam-lab/grafana
cd ~/iam-lab/grafana
umask 077
nano .env
```

Example .env (replace placeholders privately before starting):

```dotenv
GRAFANA_ADMIN_USER=LOCAL_ADMIN_USERNAME
GRAFANA_ADMIN_PASSWORD=REPLACE_WITH_STRONG_PASSWORD
```

```bash
chmod 600 .env
nano compose.yaml
```

Base Compose configuration from the lab (before the IAM-017 CA bind mount):

```yaml
services:
  grafana:
    image: grafana/grafana:13.4.1-ubuntu
    container_name: grafana
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_SERVER_DOMAIN: grafana.corp.barry-tech.com
      GF_SERVER_ROOT_URL: https://grafana.corp.barry-tech.com/
      GF_SERVER_PROTOCOL: http
      GF_SECURITY_COOKIE_SECURE: "true"
      GF_USERS_ALLOW_SIGN_UP: "false"
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana_data:/var/lib/grafana
volumes:
  grafana_data:
```

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker compose ps
curl -fsS http://127.0.0.1:3000/api/health
```

Observed result: database ok, version 13.4.1. The loopback binding ensures raw Grafana HTTP is not exposed directly to the LAN. The root URL tells Grafana its externally used HTTPS URL even though Nginx connects to the container over local HTTP. The bootstrap admin environment variables apply to initial database setup; changing them is not a password-reset mechanism for an existing database.

## 5. Internal DNS and HTTPS

### 5.1 DNS

In the AD DNS zone corp.barry-tech.com, create an A record grafana → 192.168.1.150. Test from both DNS servers:

```powershell
Resolve-DnsName grafana.corp.barry-tech.com -Server 192.168.1.110
Resolve-DnsName grafana.corp.barry-tech.com -Server 192.168.1.111
```

The Windows host must be able to resolve the internal zone (reuse previously configured NRPT or internal DNS). No public DNS record or inbound Internet exposure is required.

### 5.2 Issue a Grafana HTTPS certificate using the existing CA

The following is a reproducible example consistent with the lab certificate deployment; do not rerun on a functioning installation or overwrite current keys. Never copy the CA private key into Grafana.

```bash
cd ~/iam-lab/pki
umask 077
openssl genrsa -out grafana.key 2048
openssl req -new -key grafana.key -out grafana.csr \
  -subj "/O=BarryTech/CN=grafana.corp.barry-tech.com"
cat > grafana.ext <<'EXT'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:grafana.corp.barry-tech.com
EXT
openssl x509 -req -in grafana.csr \
  -CA barrytech-root-ca.crt -CAkey barrytech-root-ca.key \
  -CAcreateserial -out grafana.crt -days 365 -sha256 \
  -extfile grafana.ext
openssl verify -CAfile barrytech-root-ca.crt -purpose sslserver \
  -verify_hostname grafana.corp.barry-tech.com grafana.crt
sudo mkdir -p /etc/nginx/ssl
sudo install -m 644 grafana.crt /etc/nginx/ssl/grafana.crt
sudo install -m 600 grafana.key /etc/nginx/ssl/grafana.key
```

The existing public Root CA certificate is already trusted on the Windows test computer. TLS certificates protect transport; they are distinct from Entra JWT signing keys.

### 5.3 Nginx reverse proxy

Create /etc/nginx/sites-available/grafana. The following is a reproducible equivalent of the lab design (not a byte-for-byte capture of the original site file).

```nginx
server {
    listen 192.168.1.150:443 ssl;
    server_name grafana.corp.barry-tech.com;

    ssl_certificate /etc/nginx/ssl/grafana.crt;
    ssl_certificate_key /etc/nginx/ssl/grafana.key;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
    location /api/live/ {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/grafana /etc/nginx/sites-enabled/grafana
sudo nginx -t
sudo systemctl reload nginx
curl --cacert ~/iam-lab/pki/barrytech-root-ca.crt \
  https://grafana.corp.barry-tech.com/api/health
```

If the symlink already exists, do not recreate it. Keep the Keycloak Nginx site enabled. Verify Grafana in the browser and sign in using the local admin account before configuring external authentication.

## 6. Register the Grafana application in Entra ID

Entra admin center → App registrations → New registration.

| Setting | Value |
|---|---|
| Name | Grafana |
| Supported account types | Accounts in this organizational directory only |
| Redirect URI platform | Web |
| Redirect URI | https://grafana.corp.barry-tech.com/login/azuread |

Under Authentication, verify the exact callback and add the application root URL https://grafana.corp.barry-tech.com if following the official Grafana guide. Keep implicit grants and public client flows disabled for this server-side web application.

Record the Application (client) ID and Directory (tenant) ID privately. Under Certificates & secrets → New client secret, generate a short-lived secret according to policy, retain the **Value**, not the secret ID, securely and note the expiry. The actual IDs and expiry are intentionally omitted from this runbook.

Under Endpoints find the OAuth 2.0 v2 authorization and token endpoints. The discovery document provides authoritative endpoint and issuer information:

```text
https://login.microsoftonline.com/TENANT_ID/v2.0/.well-known/openid-configuration
https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize
https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token
```

Replace TENANT_ID with the real tenant ID. The callback path /login/azuread is defined by Grafana's native provider, not by Entra or the OIDC standard.

## 7. Configure application authorization

App registrations → Grafana → App roles → Create app role.

| Display name | Allowed member types | Value | Purpose |
|---|---|---|---|
| Grafana Viewer | Users/Groups | Viewer | View authorized dashboards |
| Grafana Editor | Users/Groups | Editor | Create/edit authorized dashboards |
| Grafana Admin | Users/Groups | Admin | Organization administration |

Enable each role. Display names and descriptions are administrative labels; the **Value** is the string sent in the roles claim. Admin is an organization administrator, not the Grafana server administrator (GrafanaAdmin). Do not use GrafanaAdmin for routine users.

Recommended group design (exact final group names were not captured):

| Security group | Assigned app role |
|---|---|
| SG-APP-Grafana-Viewers | Viewer |
| SG-APP-Grafana-Editors | Editor |
| SG-APP-Grafana-Admins | Admin |

Create or reuse dedicated test security groups, add appropriate test users, then navigate to Enterprise applications → Grafana → Users and groups → Add user/group. Select the group or user and the explicit corresponding app role. Under Properties set Assignment required to Yes. Avoid assigning broad tenant-wide admin roles. Verify the assignments and role values after saving.

### How Grafana knows the roles

Entra emits assigned app-role values in an ID token for user sign-in, e.g.:

```json
{
  "aud": "GRAFANA_CLIENT_ID",
  "roles": ["Admin"]
}
```

Grafana's native Entra provider recognizes Admin, Editor and Viewer and maps the most privileged applicable role. It does not need a Keycloak-style custom mapper for these values. A display name Administrator is fine when Value is Admin; Value Administrator is not the built-in role. Strict role mapping prevents fallback to a default role when no valid mapping exists.

## 8. Configure Grafana's native Microsoft Entra ID provider

Using the local Grafana server admin, navigate to Administration → Authentication → Entra ID. Configure manually through the UI, as in the lab. Exact final advanced settings were not independently captured; the following is the recommended reproduction baseline.

| Setting | Value |
|---|---|
| Enabled | ON (after all settings reviewed) |
| Display name | Microsoft Entra ID |
| Client ID | Application (client) ID from Entra |
| Client secret | Actual secret Value |
| Client authentication | Client secret (use supported POST method if prompted) |
| Scopes | openid profile email |
| Authorization URL | https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize |
| Token URL | https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token |
| Allowed organizations | TENANT_ID |
| Allow sign up | ON (OAuth JIT only; keep local sign-up disabled) |
| Auto login | OFF |
| Use PKCE | ON |
| Role attribute strict | ON |
| Skip org role sync | OFF |
| Allow assign Grafana admin | OFF |
| Org mapping | Blank for single organization |

Save. Test in an incognito window; keep a working local administrator session open. If advanced fields are not present, consult official provider documentation and use a consistent alternative configuration source rather than assuming a setting is enabled. UI SSO records can override settings stored in Compose/config files.

### Admin consent

During the first attempt, Entra displayed an admin-consent request page. After addressing it, sign-in succeeded. The exact permission grant/approval method was not captured. Review the actual requested scopes and tenant consent policy using a privileged admin; approve only necessary permissions. Do not disable consent controls to bypass the request and do not grant broad Graph permissions unnecessarily. Group-overage/Graph retrieval is a separate requirement if using group claims.

## 9. Validation and troubleshooting

| Test | Result in original lab |
|---|---|
| Container health / database | PASS (13.4.1, database ok) |
| Grafana HTTPS via Nginx | PASS |
| Local Grafana admin | PASS |
| Entra OIDC sign-in following consent workflow | PASS |
| Admin app-role test | PASS (user confirmed) |
| Viewer app-role test | PASS (user confirmed) |

**Validation boundary:** Editor, negative-access and session-revocation outcomes were not established. Use separate test identities for direct and brokered sign-ins; shared email addresses alone are not proof of identity equivalence.

| Symptom | Check |
|---|---|
| Browser cannot resolve Grafana | AD DNS / NRPT / hostname / network |
| Redirect URI mismatch | Root URL and exact /login/azuread web callback |
| Admin consent prompt | Requested permissions, assignment and consent policy |
| Token exchange fails | Client ID, secret Value/expiry, tenant, endpoints, PKCE |
| Wrong role | Role Value, assignment, roles claim, role sync/strict mapping |
| User already exists | Existing authentication identity, duplicate email/username; do not enable insecure email matching |

Review Entra enterprise app sign-in logs and Grafana logs:

```bash
cd ~/iam-lab/grafana
sudo docker compose logs --tail=100 grafana
```

Avoid sharing raw tokens, authorization codes, secrets, cookies or personally identifying log fields.

## 10. Comparison with SAML

| Concept | SAML federation | OIDC |
|---|---|---|
| Identity provider | SAML IdP | OpenID Provider |
| Application | Service provider (SP) | Relying party / OAuth client |
| Identity evidence | Signed XML assertion | ID token (JWT) |
| Identity identifier | NameID | sub (subject), scoped to the issuer |
| Identity details | Assertion attributes | Claims in tokens or UserInfo |
| Application receiving endpoint | ACS URL | Redirect URI |
| Trust configuration | Entity IDs, metadata, signing certificates | Client registration, issuer, discovery, JWKS |
| Authorization | Attributes/roles interpreted by application | Claims/roles interpreted by application |

An assertion is the SAML structure that contains statements about a user; claims are the individual pieces of information. An OIDC token likewise carries claims. OAuth access tokens serve a different purpose from SAML authentication assertions and OIDC ID tokens.

## 11. References

- [Grafana native Entra ID OAuth authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Grafana authentication and identity matching](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/)
- [Microsoft Entra app objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
- [Microsoft Entra application roles and tokens](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [OAuth 2.0 security best current practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

**Evidence note:** The deployment commands and integration settings are a reproducible baseline reconstructed from the session, screenshots and official docs. Only the tests explicitly confirmed above are marked passed.
