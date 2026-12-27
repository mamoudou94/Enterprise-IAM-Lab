# IAM-017 — Grafana Integration with Keycloak (Brokered OIDC Federation)

**BarryTech Enterprise IAM Lab**  
**Date:** December 26, 2026  
**Prerequisite:** IAM-015A (Keycloak infrastructure), IAM-015B (Entra–Keycloak SAML), IAM-016 (Grafana–Entra OIDC)  
**Status:** End-to-end brokered authentication passed. Strict role enforcement, ID token signature validation settings and negative authorization tests still require confirmation.

## 1. Objective

I integrated Grafana with Keycloak using Generic OAuth and OpenID Connect while retaining Keycloak's existing SAML federation with Microsoft Entra ID. This demonstrates identity brokering across two protocols, TLS trust across containers, application-specific role definitions and configurable authorization mapping.

The direct Entra provider and local Grafana admin are retained as separate paths. The exercise does not require recreating Ubuntu, Docker, Grafana, Keycloak, PostgreSQL, DNS, Nginx or the existing private CA.

## 2. Architecture

```mermaid
flowchart LR
    U["User / browser"] --> G["Grafana<br/>OIDC relying party"]
    G <-->|"OIDC authorization code"| K["Keycloak barrytech<br/>Identity broker / OP / SAML SP"]
    K <-->|"SAML 2.0"| E["Microsoft Entra ID<br/>Upstream IdP"]
    G --- R["Grafana role mapping and local RBAC"]
    K --- C["Keycloak client roles"]
```

Keycloak acts as a SAML service provider to Entra and an OpenID Provider to Grafana. It validates the upstream assertion, links/maps the user's local federated profile, and issues its own downstream tokens. Grafana does not consume the Entra assertion directly in this integration. Existing Entra app roles on the separate direct Grafana registration do not automatically propagate into Keycloak.

| Item | Value |
|---|---|
| Host | srv-app01 (192.168.1.150) |
| Keycloak | 26.8.4; https://keycloak.corp.barry-tech.com |
| Realm | barrytech |
| Upstream IdP alias | entra-id |
| Grafana | 13.4.1; https://grafana.corp.barry-tech.com |
| OIDC client ID | grafana-oauth |
| Grafana provider | Generic OAuth, display BarryTech SSO |
| Callback | https://grafana.corp.barry-tech.com/login/generic_oauth |
| Client type / flow | Confidential, authorization code flow with PKCE S256 |
| Role mapping | Built-in Keycloak resource_access claim (no custom protocol mapper) |

## 3. Main IAM concepts

### 3.1 Brokered authentication flow

1. Browser starts at Grafana and selects BarryTech SSO.
2. Grafana sends an OIDC authorization request to Keycloak via the browser.
3. Keycloak displays its authentication choices. Select Microsoft Entra ID; Keycloak creates a SAML AuthnRequest to Entra.
4. Entra authenticates the user and applies applicable access controls.
5. Browser POSTs the SAMLResponse to Keycloak's ACS. Keycloak verifies it and resolves the local federated user.
6. Keycloak returns an authorization code to Grafana's Generic OAuth callback.
7. Grafana exchanges the code with Keycloak server-to-server, using its client credential and PKCE verifier.
8. Grafana receives tokens from Keycloak, resolves the identity, maps roles and creates its own local application session.

**Source of identity:** Entra authenticates the human. **Token issuer:** Keycloak issues the OIDC tokens. **Authorization enforcement:** Grafana grants permissions based on the role mapping. Authentication is not authorization.

### 3.2 Client roles, scopes and mappers

| Concept | Responsibility |
|---|---|
| Realm role | Role with realm-wide meaning, e.g. Employee |
| Client role | Application-specific entitlement, e.g. grafana-editor |
| Role assignment | Connects an identity/group to a role |
| Role scope mapping | Limits which assigned roles may appear in tokens for a client |
| Client scope | Reusable/dedicated configuration of protocol mappers and role scope mappings |
| Identity provider mapper | Inbound mapping from Entra SAML to Keycloak profile or role |
| Protocol mapper | Outbound transformation from Keycloak into OIDC token claims |
| Grafana role attribute path | Translates Keycloak claims into Grafana roles |

Default client scopes apply without being explicitly requested; optional scopes can be requested by the client if permitted. Dedicated client scopes are specific to one client.

We **skipped** the optional custom User Client Role mapper and custom grafana_roles claim. Grafana supports extracting nested JSON from Keycloak's built-in resource_access claim. Design principle: do not introduce custom claim transformation when the consumer can already interpret the existing representation.

### 3.3 TLS trust vs token trust

- TLS verifies the HTTPS server and protects traffic. Grafana's container must trust the BarryTech Lab Root CA for Keycloak's HTTPS connection.
- JWKS exposes the public token-signing keys for verifying JWT signatures when the client is configured to do so. Keycloak retains its private signing key.
- Issuer, audience, validity and protocol checks are separate from signing-key trust. Signature validation alone is not a complete security audit.

## 4. Register Grafana as a Keycloak OIDC client

Open https://keycloak.corp.barry-tech.com/admin/ and select the barrytech realm (not master).

Clients → Create client:

| General setting | Value |
|---|---|
| Client type | OpenID Connect |
| Client ID | grafana-oauth |
| Name | Grafana |
| Description | Grafana OIDC integration through Keycloak |

Capability config (recommended baseline, verify after saving):

| Setting | Value | Reason |
|---|---|---|
| Client authentication | ON | Confidential server-side client |
| Authorization | OFF | Keycloak Authorization Services not needed; Grafana enforces its RBAC |
| Standard flow | ON | Authorization Code Flow |
| Direct access grants | OFF | Do not use legacy password grant |
| Implicit flow | OFF | Use code flow |
| Service accounts roles | OFF | No app-only token requirement |
| Standard token exchange | OFF, if shown | Not needed |
| OAuth 2.0 Device Authorization Grant | OFF | Not a device-limited client |
| OIDC CIBA Grant | OFF | No backchannel-initiated authentication |
| PKCE method | S256 | Require SHA-256 PKCE challenge; enable corresponding Grafana option |
| Require DPoP bound tokens | OFF | Not used in this integration |

Login settings:

| Setting | Value |
|---|---|
| Root URL | https://grafana.corp.barry-tech.com |
| Home URL | https://grafana.corp.barry-tech.com |
| Valid redirect URIs | https://grafana.corp.barry-tech.com/login/generic_oauth |
| Valid post logout redirect URIs | https://grafana.corp.barry-tech.com/login |
| Web origins | https://grafana.corp.barry-tech.com |

Save. If PKCE control is under the client's advanced settings instead, configure S256 there. The root URL resolves relative paths; home URL is the application landing page; redirect URI is the permitted authorization callback; post-logout redirect is a separate approved destination and does not itself implement logout; web origins controls browser CORS.

Go to Credentials → Client Authenticator = Client ID and Secret. Copy the generated secret securely. The secret authenticates the Grafana application to Keycloak at the token endpoint, not the human. It is not the Entra client secret from IAM-016. Never commit either secret.

## 5. Discover and validate OIDC endpoints

Keycloak publishes an OIDC discovery document automatically per realm. In Realm settings → General → Endpoints, use OpenID Endpoint Configuration. The user explicitly confirmed the URLs.

```text
https://keycloak.corp.barry-tech.com/realms/barrytech/.well-known/openid-configuration
```

| Discovery field | Expected lab value |
|---|---|
| issuer | https://keycloak.corp.barry-tech.com/realms/barrytech |
| authorization_endpoint | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/auth |
| token_endpoint | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/token |
| userinfo_endpoint | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/userinfo |
| jwks_uri | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/certs |

Discovery also advertises supported scopes, grants, algorithms and client authentication methods. The document is public provider metadata, not a client-secret document. It is comparable to SAML federation metadata but uses JSON instead of XML.

### 5.1 Actual issue: Grafana container could not trust Keycloak

Test from Grafana's container (not merely the browser or Ubuntu host):

```bash
cd ~/iam-lab/grafana
sudo docker exec grafana curl -fsS \
  https://keycloak.corp.barry-tech.com/realms/barrytech/.well-known/openid-configuration
```

Observed: curl (60) SSL certificate problem: unable to get local issuer certificate.

Root cause: the container's CA trust bundle did not include the private BarryTech CA. Windows browser trust is separate from container trust, even when Grafana and Keycloak share a host.

### 5.2 Fix: preserve public roots and add the internal CA

```bash
cd ~/iam-lab/grafana
mkdir -p certs
cat /etc/ssl/certs/ca-certificates.crt \
    ~/iam-lab/pki/barrytech-root-ca.crt \
    > certs/ca-certificates.crt
chmod 644 certs/ca-certificates.crt
sudo openssl verify \
  -CAfile certs/ca-certificates.crt \
  /etc/nginx/ssl/keycloak.crt
```

The first openssl attempt without sudo failed with Permission denied accessing the Nginx certificate directory. This is a file permission error, not a failed chain validation; sudo was used for read-only verification. Do not loosen permissions on private keys or directories.

Back up compose.yaml and add the read-only bind mount to the existing Grafana service volumes. Retain all other settings from IAM-016.

```bash
cp compose.yaml compose.yaml.bak
nano compose.yaml
```

```yaml
    volumes:
      - grafana_data:/var/lib/grafana
      - ./certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro

volumes:
  grafana_data:
```

The first volumes stanza is inside services.grafana; the second declares the named volume. Do not add the bind mount to the top-level volume declaration.

```bash
sudo docker compose config --quiet
sudo docker compose up -d
sudo docker exec grafana curl -fsS \
  https://keycloak.corp.barry-tech.com/realms/barrytech/.well-known/openid-configuration
```

**Result: PASS.** User reported the discovery request succeeded after the mount. Container recreation preserved the persistent volume. Retest both native Entra and brokered sign-in after future CA bundle updates. Regenerate the combined bundle when roots change and recreate Grafana. Never use curl -k or disable certificate verification to bypass a trust failure. Only the public root certificate belongs in the trust bundle.

## 6. Define and assign Grafana client roles

Keycloak → Clients → grafana-oauth → Roles → Create role:

| Role name | Intended permissions |
|---|---|
| grafana-admin | Grafana organization Admin |
| grafana-editor | Grafana Editor |
| grafana-viewer | Grafana Viewer |

The user confirmed the client roles were created. Use intentionally different role values to practice explicit mapping.

Use disposable test accounts that can sign in to the existing Keycloak enterprise app in Entra, but have not already signed in to Grafana using the native Entra provider. For a new federated profile, sign in once via Keycloak's account console:

```text
https://keycloak.corp.barry-tech.com/realms/barrytech/account/
```

Select Microsoft Entra ID. Keycloak creates a local linked profile through first broker login. Then in barrytech → Users → select user → Role mapping → Assign role → Filter by clients → search grafana-oauth → select role → Assign.

For the negative test, the user must be able to authenticate through Entra to Keycloak, but have no effective Grafana client role. Otherwise the test only verifies upstream assignment, not downstream Grafana authorization.

| User | Client role |
|---|---|
| Test admin | grafana-admin |
| Test editor | grafana-editor |
| Test viewer | grafana-viewer |
| Test unauthorized | None |

Direct assignments were the planned lab exercise. Group-to-role inheritance is more scalable; mapping Entra groups to Keycloak roles is a later exercise, not completed here.

### 6.1 Inspect token structure without exposing live tokens

Clients → grafana-oauth → Client scopes → Evaluate → select test user → Generated access token. Verify the built-in roles client scope is assigned and the intended role appears. Example only:

```json
{
  "resource_access": {
    "grafana-oauth": {
      "roles": ["grafana-admin"]
    }
  }
}
```

Entra native app roles typically use a top-level roles array, whereas Keycloak's built-in access-token mapper places client roles under resource_access.<client-id>.roles. These are claims within a token, not separate tokens. The generated claim was discussed but the actual Evaluate output was not supplied.

Do not add a redundant custom mapper for this integration. Future least-privilege hardening: restrict Full Scope Allowed / role scope mappings to only roles required by this client, then re-evaluate the token and retest. This is not claimed as performed.

## 7. Configure Grafana Generic OAuth

Log in using the local Grafana server admin and open Administration → Authentication → Generic OAuth. Use the following baseline, verify all settings before enabling.

| Setting | Value |
|---|---|
| Display name | BarryTech SSO |
| Client ID | grafana-oauth |
| Client secret | Keycloak generated secret |
| Auth style | AutoDetect |
| Scopes | openid profile email (remove any default user:email) |
| Auth URL | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/auth |
| Token URL | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/token |
| Token exchange timeout | 15 seconds (default) |
| API URL | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/userinfo |
| Allow sign up | ON (OAuth JIT, distinct from local sign-up) |
| Auto login | OFF |
| Use PKCE | ON |
| Use refresh token | OFF initially |
| Validate ID token | ON (recommended) |
| JWK Set URL | https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/certs |
| Role attribute strict | ON |
| Skip organization role sync | OFF |
| Allow assign Grafana admin | OFF |
| Organization mapping | Blank |
| TLS skip verify insecure | OFF |

The UI screenshot showed the endpoints, masked secret, AutoDetect and a default user:email scope; the correction to standard OIDC scopes was recommended. The user could not initially find JWK Set URL and Role Attribute Path. Login subsequently succeeded, but the exact saved advanced fields were not confirmed. Do not interpret successful login as proof of strict authorization or signature validation.

### 7.1 Explicit Grafana role mapping (JMESPath)

In Role attribute path, enter the expression on one line:

```text
contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-admin') && 'Admin' || contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-editor') && 'Editor' || contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-viewer') && 'Viewer' || ''
```

The final empty-string fallback is an explicit refinement to return no role, not Viewer, when none matches. It must be validated in the rebuild. The quoted client name is required because the identifier contains a hyphen. The empty array fallback avoids passing null to contains() when the claim is absent. Evaluation order gives Admin precedence over Editor, then Viewer. Grafana Generic OAuth looks for the role in ID token, then UserInfo, then access token if earlier sources do not yield a role. With strict mapping and no other organization mapping, an unrecognized role denies login. Do not use a default Viewer fallback.

### 7.2 If advanced settings are unavailable in the UI

Grafana's documentation supports these settings through the configuration file or environment variables. UI configuration records can override environment settings. For reproducibility use a single configuration source for Generic OAuth. If all fields exist in the UI, use the UI. Otherwise, after backing up and ensuring local admin access, reset the Generic OAuth UI record and configure the full provider in Compose rather than mixing sources. Keep the direct Entra UI record unchanged.

Add a private variable KEYCLOAK_GRAFANA_CLIENT_SECRET to the existing .env file (chmod 600). Under the existing Grafana service environment section add:

```yaml
      GF_AUTH_GENERIC_OAUTH_ENABLED: "true"
      GF_AUTH_GENERIC_OAUTH_NAME: BarryTech SSO
      GF_AUTH_GENERIC_OAUTH_CLIENT_ID: grafana-oauth
      GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET: ${KEYCLOAK_GRAFANA_CLIENT_SECRET}
      GF_AUTH_GENERIC_OAUTH_AUTH_STYLE: AutoDetect
      GF_AUTH_GENERIC_OAUTH_SCOPES: "openid profile email"
      GF_AUTH_GENERIC_OAUTH_AUTH_URL: https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/auth
      GF_AUTH_GENERIC_OAUTH_TOKEN_URL: https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/token
      GF_AUTH_GENERIC_OAUTH_API_URL: https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/userinfo
      GF_AUTH_GENERIC_OAUTH_ALLOW_SIGN_UP: "true"
      GF_AUTH_GENERIC_OAUTH_AUTO_LOGIN: "false"
      GF_AUTH_GENERIC_OAUTH_USE_PKCE: "true"
      GF_AUTH_GENERIC_OAUTH_USE_REFRESH_TOKEN: "false"
      GF_AUTH_GENERIC_OAUTH_VALIDATE_ID_TOKEN: "true"
      GF_AUTH_GENERIC_OAUTH_JWK_SET_URL: https://keycloak.corp.barry-tech.com/realms/barrytech/protocol/openid-connect/certs
      GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_PATH: >-
        contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-admin') && 'Admin' ||
        contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-editor') && 'Editor' ||
        contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-viewer') && 'Viewer' || ''
      GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_STRICT: "true"
      GF_AUTH_GENERIC_OAUTH_SKIP_ORG_ROLE_SYNC: "false"
      GF_AUTH_GENERIC_OAUTH_ALLOW_ASSIGN_GRAFANA_ADMIN: "false"
      GF_AUTH_GENERIC_OAUTH_TLS_SKIP_VERIFY_INSECURE: "false"
```

YAML >- folds the expression lines into a single string. Keep the existing CA mount and named data volume. Apply with sudo docker compose config --quiet and sudo docker compose up -d. Avoid displaying full Compose config (interpolated secrets may be exposed). Verify effective configuration and perform all authorization tests. This configuration alternative was not executed in the original lab.

## 8. Test the federation and troubleshoot

Use a private browser window. Keep a separate working local server-admin session.

1. Open https://grafana.corp.barry-tech.com/login.
2. Click Sign in with BarryTech SSO (not direct Microsoft).
3. At Keycloak, click Sign in with Microsoft Entra ID.
4. Authenticate at Entra using the selected test account.
5. Upon returning to Grafana, verify account identity and organization role.

The original attempt entered Entra credentials in Keycloak's local login form and returned Invalid username or password. Correcting the choice to Sign in with Microsoft Entra ID resolved it. A federated profile does not automatically contain the Entra password. The Grafana dashboard screenshot then confirmed end-to-end login success.

| Validation | Original result |
|---|---|
| Discovery URL verified | PASS |
| TLS failure resolved by CA mount | PASS |
| Grafana shows both Microsoft and BarryTech SSO options | PASS (screenshot) |
| Grafana redirects to barrytech realm | PASS |
| Entra authentication through Keycloak | PASS |
| Keycloak OIDC callback/token exchange and Grafana session | PASS |
| Keycloak role assignment for every pilot user | Not independently observed |
| Admin / Editor / Viewer role enforcement through broker | Pending |
| No-role user denied by Grafana strict mapping | Pending |
| Multiple roles precedence | Pending |
| ID token signature validation enabled / advanced settings | Pending confirmation |
| Independent rebuild | Pending |

### 8.1 Required authorization tests

From a local server-admin session inspect Administration → Users and access → Users and organization role. Use fresh browser sessions for each user, avoiding cross-provider identity collisions.

| Test | Expected |
|---|---|
| grafana-admin | Organization Admin only |
| grafana-editor | Editor |
| grafana-viewer | Viewer |
| No effective Grafana client role (but Entra allows Keycloak) | Denied |
| grafana-admin and grafana-viewer | Admin |
| Remove role, end session and sign in again | New login denied if no valid role remains |

A role change may not instantly affect an existing Grafana or Keycloak session. Removing access requires session/token revocation and downstream lifecycle controls where applicable. Do not claim that role removal deletes a user.

### 8.2 Common errors

| Symptom | Check |
|---|---|
| Invalid redirect URI | Exact /login/generic_oauth callback; root URL |
| Keycloak local Invalid username or password | Select upstream Microsoft Entra ID |
| x509 unknown authority | CA bundle mounted into Grafana, hostname and cert chain |
| Failed to exchange code | Keycloak secret, flow, PKCE, endpoint and callback |
| JWT signature error | JWKS URI, CA trust, key rotation and issuer |
| Successful login but incorrect role | Keycloak client role, built-in roles scope, token preview and JMESPath |
| No role yet allowed | Strict mapping OFF, fallback role or organization mapping; correct before further use |
| User already exists | Identity already linked to direct Entra or other provider; use fresh test identity, do not enable insecure email lookup |

```bash
cd ~/iam-lab/grafana
sudo docker compose logs --tail=100 grafana
```

Inspect Keycloak events and Entra sign-in logs when needed. Redact live tokens, SAML responses, codes, credentials and personal identity fields.

## 9. Direct vs brokered federation

| Question | IAM-016 direct | IAM-017 brokered |
|---|---|---|
| Who authenticates user? | Entra | Entra via Keycloak |
| Who issues token trusted by Grafana? | Entra | Keycloak |
| Grafana provider | Native Entra ID | Generic OAuth |
| Redirect path | /login/azuread | /login/generic_oauth |
| Role source | Entra app roles | Keycloak client roles |
| Role mapping | Native app-role values | Explicit JMESPath mapping |
| Trust relationships | Grafana to Entra | Grafana to Keycloak; Keycloak to Entra |
| Operational tradeoff | Simpler, fewer components | Centralized brokering, transformations and integration with multiple upstream providers; additional infrastructure and trust boundaries |

Automatic upstream redirect, group-to-role mappings, SCIM, certificate rotation and session revocation are follow-on exercises. They were not required or implemented for this baseline.

## 10. Safe reset of both Grafana integrations and independent rebuild

This is a proposed procedure for the user's planned independent rebuild. **It has not been executed by the assistant.** The scope is application authentication and role configuration only, not infrastructure destruction.

### 10.1 Preserve these components

- Ubuntu srv-app01, Docker, both running application projects, Nginx sites, AD DNS records and private PKI.
- The Grafana named data volume, local break-glass administrator, dashboards, CA bundle and mount.
- Existing Keycloak realm barrytech, PostgreSQL data, Entra SAML identity provider entra-id and its inbound mappers.
- **Entra enterprise application Keycloak** and its SAML settings, signing certificate, assignments, existing federated users.
- AD/Entra user accounts and groups used elsewhere.

Do not run docker compose down -v, delete any named volumes, delete the BarryTech realm, reset the root CA, or delete the Entra Keycloak SAML enterprise app.

### 10.2 Backup before deleting integration objects

Sign in to Grafana with the local server admin in a separate session. Verify you can sign in again before disabling external providers. Record non-secret settings and client/app object identifiers privately; capture role assignments and test evidence if desired. Record secret expiry but do not include secret values in documentation. Export/record Keycloak client and assignments privately if needed; restrict access to any exported secret data.

For SQLite consistency, stop only Grafana briefly while copying its data directory:

```bash
cd ~/iam-lab/grafana
umask 077
backup="$HOME/iam-lab/private-backups/grafana-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup"
chmod 700 "$backup"
cp compose.yaml "$backup/"
cp .env "$backup/"
chmod 600 "$backup/.env"
sudo docker compose stop grafana
sudo docker cp grafana:/var/lib/grafana "$backup/"
sudo docker compose start grafana
```

Confirm Grafana health and that the backup contains its database. If the copy fails, start Grafana again and resolve before deleting anything. Protect the backup; it contains secrets and potentially user/session data. It is not for GitHub. This backup is Grafana data only; separate Keycloak/PostgreSQL and Entra recovery planning is required for a full environment restore.

### 10.3 Disable/reset Grafana authentication providers first

1. In Grafana local admin → Administration → Authentication → Entra ID, disable and save (or reset to default after checking no Compose/config override reenables it).
2. Do the same for Generic OAuth.
3. For a fresh provider rebuild, use Reset for each UI provider, returning to its configuration-file/default settings. Remove any provider-specific Compose settings if you had added them; recreate the Grafana container only if Compose was changed. Keep server settings and the CA mount.
4. Verify from a clean browser that the external buttons are absent and local admin still works. Inspect and revoke outstanding test sessions as appropriate; removing a provider is not a guaranteed immediate session revocation.

### 10.4 Remove the direct Grafana Entra registration

In Entra → App registrations, locate the **Grafana** app by its recorded Application (client) ID, verify it is the correct single-tenant lab app, and delete it if a complete registration rebuild is desired. Deleting the app registration deletes its associated service principal in the home tenant. Check Enterprise applications to confirm only Grafana's service principal was removed; do not delete unrelated or similarly named apps.

If merely repeating assignment/consent rather than registration, preserve the app and remove only the dedicated test assignments or revoke its secret as appropriate. For a full rebuild, do not permanently purge the deleted app; the ordinary delete is sufficient. When recreating Grafana, expect a new application/client ID, secret and new role IDs; reassign test groups/users and review consent. Keep shared security groups and users. Delete a dedicated group only if confirmed unused elsewhere and intentionally part of the exercise.

### 10.5 Delete the Keycloak Grafana client only

In Keycloak → barrytech → Clients, select grafana-oauth. Confirm its client ID and realm. Delete that client if you intend to recreate the client, credentials and roles. This deletes its application-specific roles and associated mappings; it does not require deleting the realm, Entra identity provider or linked users. Do not touch the master admin or built-in clients.

### 10.6 Handle test users safely

Grafana local user accounts and data may remain after resetting SSO. A new registration may produce a different external identifier. Prefer **fresh, different test identities for the two providers** to avoid collisions and false-positive role results. If you need to reuse disposable lab identities, review their Grafana records, ownership/data and sessions before removing only explicitly identified disposable Grafana user records via the server admin interface. Do not delete permanent administrators or shared accounts. Do not enable oauth_allow_insecure_email_lookup to work around a collision.

Keep federated Keycloak users and the existing upstream Entra accounts. You may reassign client roles to these users after the Grafana client is recreated.

### 10.7 Rebuild in this order

1. Verify local Grafana admin, container health, DNS/HTTPS and Keycloak existing SAML sign-in.
2. Reproduce IAM-016: new Entra registration, exact Web callback, client credential, app roles, assignments, consent review and native Grafana provider.
3. Test Admin, Editor, Viewer, unassigned user and inspect actual roles.
4. Reproduce IAM-017: create Keycloak OIDC client, verify capabilities and discovery, retain the CA bundle, create/assign client roles, preview token claim, configure Generic OAuth with strict role mapping and JWT signature validation.
5. Use fresh broker test users; test all roles and the no-role negative case.
6. Record effective settings, successful and failed cases, and the Entra/Keycloak/Grafana log evidence with sensitive data redacted. Verify direct Entra and local-admin sign-in still work.

## 11. References

- [Grafana Keycloak OAuth integration](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/keycloak/)
- [Grafana Generic OAuth configuration, role mapping and JWT validation](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/generic-oauth/)
- [Grafana authentication and unique identity matching](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/)
- [Grafana runtime settings precedence](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/settings-updates-at-runtime/)
- [Grafana backup](https://grafana.com/docs/grafana/latest/administration/back-up-grafana/)
- [Keycloak OpenID Connect endpoints](https://www.keycloak.org/securing-apps/oidc-layers)
- [Keycloak server administration (clients, role mappings, scopes)](https://www.keycloak.org/docs/latest/server_admin/)
- [Microsoft Entra removal of an app registration](https://learn.microsoft.com/en-us/entra/identity-platform/howto-remove-app)
- [OAuth security best practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700)

**Evidence note:** This is a GitHub-ready reproduction guide. Successful brokered login was observed and confirmed; advanced role enforcement and signature validation must still be verified, and the fallback Compose OAuth configuration is a documented alternative rather than an observed implementation.
