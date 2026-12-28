# IAM-017 — Grafana Integration with Keycloak (OIDC and Brokered SAML Federation)

**BarryTech Enterprise IAM Lab**  
**Date:** December 26, 2026  
**Prerequisites:** Existing Entra–Keycloak SAML federation and working Grafana HTTPS deployment.  
**Outcome:** End-to-end brokered SSO successfully tested.

## 1. Objective

Integrate Grafana with Keycloak using OpenID Connect while delegating user authentication to Microsoft Entra ID through the existing SAML federation. Understand identity brokering, separate trust relationships, client roles and claim-based authorization.

## 2. Architecture

```mermaid
flowchart LR
    U[Employee] --> G[Grafana]
    G <-->|OIDC / OAuth 2.0| K[Keycloak]
    K <-->|SAML 2.0| E[Microsoft Entra ID]
    K --- R[Client roles]
```

| Component | Role |
|---|---|
| Entra ID | Upstream SAML identity provider; authenticates the user |
| Keycloak | SAML service provider toward Entra; OpenID Provider toward Grafana |
| Grafana | Confidential OIDC client; enforces application authorization |

| Existing configuration | Value |
|---|---|
| Grafana | https://grafana.corp.barry-tech.com |
| Keycloak | https://keycloak.corp.barry-tech.com |
| Realm | barrytech |
| Upstream identity provider alias | entra-id |

Docker, Nginx, DNS and internal HTTPS are already working on srv-app01. Retain the existing infrastructure and SAML connection.

## 3. Core IAM concepts

### Identity brokering

Keycloak sits between an application and an upstream identity provider. Grafana trusts Keycloak, while Keycloak trusts Entra. This allows applications to use a consistent identity interface even if the organization has different identity providers or federation protocols.

There are two distinct protocol transactions:

1. Grafana redirects the browser to Keycloak using OIDC.
2. Keycloak redirects the browser to Entra using SAML.
3. Entra authenticates the user and sends a signed SAML response to Keycloak's ACS URL.
4. Keycloak validates the response, resolves or creates a linked local user profile and continues the original OIDC transaction.
5. Grafana receives an authorization code at its callback and exchanges it with Keycloak for tokens.
6. Grafana establishes a session and determines the user's application role.

Keycloak issues **its own** OIDC tokens; it is not simply passing Entra's SAML response to Grafana. Grafana does not need to understand SAML.

### Identity and mappers

| Concept | Meaning in this integration |
|---|---|
| SAML NameID | Identifies the external subject to Keycloak |
| SAML attributes | Additional user information, such as given name or email |
| IdP mapper | Imports upstream attributes into the Keycloak user profile |
| OIDC subject (sub) | Identifies the Keycloak user within the token issuer |
| Protocol mapper | Determines which Keycloak information is emitted as OIDC claims |
| Client scope | Groups protocol mappers and role-scope mappings |
| Client role | Application-specific permission defined for a Keycloak client |
| Realm role | Role defined across a realm rather than for one client |

A federated user does not automatically have a local Keycloak password. Use the Microsoft Entra ID button when authenticating through the broker. Also, a user's direct Entra Grafana app role does **not** automatically become a Keycloak Grafana client role. These are separate authorization models.

### TLS versus token signing

HTTPS certificates protect the connection and establish the identity of the HTTPS server. JWT signing keys allow Grafana to verify that Keycloak issued a token and that it was not altered. The JWKS endpoint publishes the public keys used for signature verification. It is not the same as the lab root CA certificate.

Important token claims include `iss` (issuer), `sub` (subject), `aud` (intended recipient), `exp` (expiration) and application-specific role claims. Signature validation alone is not a substitute for all required token checks.

## 4. Discover the Keycloak OIDC endpoints

In the barrytech realm, open **Realm settings → General → Endpoints → OpenID Endpoint Configuration**.

```text
https://keycloak.corp.barry-tech.com/realms/barrytech/.well-known/openid-configuration
```

The document provides the following authoritative endpoint values:

| Metadata property | Purpose |
|---|---|
| issuer | https://keycloak.corp.barry-tech.com/realms/barrytech |
| authorization_endpoint | Receives browser authorization requests |
| token_endpoint | Exchanges authorization codes for tokens |
| userinfo_endpoint | Returns user claims using an access token |
| jwks_uri | Publishes public token-signing keys |

For this realm, the last four endpoint URLs are the issuer plus `/protocol/openid-connect/` followed by `auth`, `token`, `userinfo` and `certs` respectively.

### One necessary server-side trust fix

Grafana's container initially could not validate Keycloak's privately issued HTTPS certificate (curl error 60). The Windows browser already trusted the lab CA, but the container had its own trust store.

On srv-app01, combine the public trust bundle with the BarryTech public root CA certificate:

```bash
cd ~/iam-lab/grafana
mkdir -p certs
cat /etc/ssl/certs/ca-certificates.crt ~/iam-lab/pki/barrytech-root-ca.crt > certs/ca-certificates.crt
chmod 644 certs/ca-certificates.crt
```

Append the following entry under the existing Grafana service's `volumes:` list (preserve its data volume):

```yaml
- ./certs/ca-certificates.crt:/etc/ssl/certs/ca-certificates.crt:ro
```

```bash
sudo docker compose up -d
sudo docker exec grafana curl -fsS https://keycloak.corp.barry-tech.com/realms/barrytech/.well-known/openid-configuration
```

This fixed the observed trust error. Keep the mount for future authentication rebuilds. Never disable TLS verification or copy the root CA private key into Grafana. A combined bundle also preserves trust for public HTTPS services such as Entra.

## 5. Register Grafana as a Keycloak OIDC client

In Keycloak, select the **barrytech** realm → **Clients → Create client**.

| Setting | Value |
|---|---|
| Client type | OpenID Connect |
| Client ID | grafana-oauth |
| Client authentication | On (confidential client) |
| Standard flow | On |
| PKCE | S256 |
| Direct access grants, implicit flow, service accounts | Off |
| Root/Home URL | https://grafana.corp.barry-tech.com |
| Valid redirect URIs | https://grafana.corp.barry-tech.com/login/generic_oauth |
| Web origins | https://grafana.corp.barry-tech.com |

Save and obtain the client secret from **Credentials**. The callback differs from the direct Entra integration because Grafana's Generic OAuth provider uses `/login/generic_oauth`.

## 6. Configure Keycloak authorization

Open **Clients → grafana-oauth → Roles → Create role**.

| Keycloak client role | Intended Grafana role |
|---|---|
| grafana-admin | Admin |
| grafana-editor | Editor |
| grafana-viewer | Viewer |

Use users with access to the upstream Keycloak enterprise application in Entra. If necessary, sign in to the Keycloak account console once via Microsoft Entra ID to create the linked user:

```text
https://keycloak.corp.barry-tech.com/realms/barrytech/account/
```

In Keycloak, navigate to **Users → select user → Role mapping → Assign role → Filter by clients**. Select the appropriate grafana-oauth role.

### How the roles become claims

Under **Clients → grafana-oauth → Client scopes → Evaluate**, select the test user and inspect the generated access token. Keycloak's built-in roles client scope normally emits client roles in this structure (illustrative):

```json
{
  "resource_access": {
    "grafana-oauth": {
      "roles": ["grafana-admin"]
    }
  }
}
```

Entra native app roles instead normally appear as a top-level `roles` claim. The different structure explains why Grafana's Generic OAuth configuration needs an explicit mapping.

The default roles client scope is sufficient when the intended client role is present in the token; no custom Keycloak outbound mapper is necessary for this exercise. Check the role scope if the claim is missing. Token contents must be verified, not inferred from assignments alone.

## 7. Configure Grafana Generic OAuth

From the local Grafana administrator console, open **Administration → Authentication → Generic OAuth**.

| Setting | Value |
|---|---|
| Enabled | On |
| Display name | BarryTech SSO |
| Client ID | grafana-oauth |
| Client secret | Keycloak client secret |
| Auth style | AutoDetect |
| Scopes | openid profile email (remove default user:email) |
| Auth URL | Keycloak authorization_endpoint |
| Token URL | Keycloak token_endpoint |
| API URL | Keycloak userinfo_endpoint |
| Allow sign up | On |
| Auto login | Off |
| Use PKCE | On |
| Validate ID token | On |
| JWK Set URL | Keycloak jwks_uri |
| Role attribute strict | On |
| Skip org role sync | Off |
| Allow assign Grafana admin | Off |
| TLS skip verify insecure | Off |

### Explicit role mapping (JMESPath)

Set **Role attribute path** to the following expression:

```text
contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-admin') && 'Admin' || contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-editor') && 'Editor' || contains(resource_access."grafana-oauth".roles || `[]`, 'grafana-viewer') && 'Viewer' || ''
```

JMESPath is a language for querying JSON. Grafana examines the Keycloak client roles and returns a role name it recognizes. Admin takes precedence, followed by Editor and Viewer. An empty result with strict role mapping prevents an unmapped user receiving a default role. Grafana evaluates the ID token, UserInfo and then the access token as needed.

The advanced fields were not visible in the initial UI screenshot. If missing, follow the [Generic OAuth configuration reference](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/generic-oauth/) for the `[auth.generic_oauth]` settings `role_attribute_path`, `role_attribute_strict`, `validate_id_token` and `jwk_set_url`. Use a single configuration source for this provider; a saved UI configuration can override file/environment settings. Do not assume login proves these settings are active.

## 8. Validate federation

1. Open Grafana in an incognito browser window.
2. Select **Sign in with BarryTech SSO**.
3. At Keycloak, select **Sign in with Microsoft Entra ID** rather than entering Entra credentials into the local Keycloak form.
4. Authenticate with Entra and return to the Grafana dashboard.

**Observed result:** Successful login through the complete Entra → Keycloak → Grafana federation chain. The initial local-password error was resolved by selecting the upstream Entra provider.

During the rebuild, inspect the user's effective Grafana role and confirm it matches the Keycloak client role. The original login was confirmed, but the exact advanced role-mapping and JWT-validation settings were not independently captured.

## 9. Direct vs brokered integration

| Feature | IAM-016: Direct Entra | IAM-017: Keycloak broker |
|---|---|---|
| User authentication | Entra | Entra via Keycloak |
| Token issuer for Grafana | Entra | Keycloak |
| Grafana provider | Native Entra ID | Generic OAuth |
| Redirect URI path | /login/azuread | /login/generic_oauth |
| Application role source | Entra app roles | Keycloak client roles |
| Role mapping | Native built-in values | Explicit JMESPath mapping |
| Trust boundaries | Grafana ↔ Entra | Grafana ↔ Keycloak ↔ Entra |

A broker adds flexibility and a centralized place to transform identity information, but also introduces another trust relationship to maintain.

## 10. Reset both Grafana integrations for practice

The following reset is limited to the IAM configurations, not the infrastructure.

1. Verify local Grafana administrator access, back up Grafana data and privately record existing settings.
2. In Grafana Administration → Authentication, disable/reset the Entra ID and Generic OAuth providers. Remove provider-specific file/environment overrides if you added them; retain all server settings.
3. In Entra App registrations, delete only the **Grafana** lab registration (its home-tenant enterprise application is also removed). Do not delete the Keycloak SAML enterprise application.
4. In the Keycloak barrytech realm, delete only the **grafana-oauth** client and its application-specific roles.
5. Rebuild IAM-016 first, then IAM-017. A new registration/client secret and fresh role assignments are required.

Keep the realm, upstream Entra SAML provider, federated users, root CA, HTTPS sites, Docker containers and data volumes. Do not run `docker compose down -v`. Grafana user records may persist after SSO reset; use separate disposable test identities for the two providers to avoid collisions. Do not enable insecure email-based account matching.

## 11. References

- [Grafana Keycloak OAuth integration](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/keycloak/)
- [Grafana Generic OAuth and role mapping](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/generic-oauth/)
- [Keycloak OpenID Connect endpoints](https://www.keycloak.org/securing-apps/oidc-layers)
- [Keycloak server administration](https://www.keycloak.org/docs/latest/server_admin/)
- [Grafana runtime configuration precedence](https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/settings-updates-at-runtime/)

Never commit secrets, private keys, raw tokens or session cookies to GitHub.
