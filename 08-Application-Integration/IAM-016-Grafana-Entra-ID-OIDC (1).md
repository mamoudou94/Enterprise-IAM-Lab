# IAM-016 — Grafana Integration with Microsoft Entra ID (OAuth 2.0 / OIDC)

**BarryTech Enterprise IAM Lab**  
**Date:** December 26, 2026  
**Outcome:** Direct Entra SSO and Admin/Viewer authorization successfully tested.

## 1. Objective

Integrate Grafana directly with Microsoft Entra ID using OpenID Connect, the OAuth 2.0 authorization code flow and Entra application roles. Understand how identity is established and how an authenticated user receives application permissions.

## 2. Architecture and prerequisites

```mermaid
flowchart LR
    U[Employee] --> G[Grafana]
    G <-->|OIDC / OAuth 2.0| E[Microsoft Entra ID]
    E --- R[App roles and assignments]
```

| Component | Responsibility |
|---|---|
| Microsoft Entra ID | Identity provider, OpenID Provider and OAuth authorization server |
| Grafana | Confidential client; establishes user sessions and enforces application RBAC |
| Entra app registration | Defines the client and its application roles |
| Enterprise application | Controls tenant-specific assignments and consent |

Grafana 13.4.1 is already running on srv-app01 using Docker and Nginx. Its internal HTTPS URL is https://grafana.corp.barry-tech.com. DNS, the trusted BarryTech CA certificate and local Grafana administrator access are prerequisites. Preserve this infrastructure when rebuilding SSO. No VM, Docker or Nginx redeployment is required.

## 3. Core IAM concepts

### OAuth 2.0 vs OpenID Connect

- **OAuth 2.0:** Authorization framework that allows an application to access a protected resource with an access token. It supports delegated access on behalf of a user, as well as app-only access where no user signs in.
- **OpenID Connect (OIDC):** Authentication layer on top of OAuth 2.0. The client requests the `openid` scope and receives an ID token describing the authenticated identity.
- **SSO:** Reusing an existing identity-provider session to sign into applications. SSO does not mean all applications have identical permissions.

Grafana uses OIDC for user authentication and claims from the identity provider for application authorization. An OAuth access token is not automatically proof of authentication to an application.

### Client ID, secret and client types

| Concept | Meaning |
|---|---|
| Client ID | Public identifier for an application |
| Client secret | Credential used by a confidential client to authenticate itself to the authorization server |
| Confidential client | Server-side application capable of protecting its credential, such as Grafana |
| Public client | Application unable to safely protect a shared secret, such as a mobile app or browser SPA |
| PKCE | Protects authorization code exchange by binding the code to a random verifier; can be used alongside a client secret |

The secret authenticates Grafana, not the human user. The user authenticates at Entra.

### Authorization code flow

1. The user selects Microsoft sign-in in Grafana.
2. Grafana redirects the browser to Entra's authorization endpoint with the client ID, redirect URI, scopes, state and PKCE challenge.
3. Entra authenticates the user and evaluates applicable access policies.
4. The browser returns to Grafana's registered redirect URI with a short-lived authorization code and state.
5. Grafana exchanges the code at Entra's token endpoint using its client credential and PKCE verifier.
6. Grafana processes the identity and role claims and creates a local application session.

State helps protect the authorization transaction against cross-site request forgery; a nonce, when used, binds the ID token to the authentication request.

| Artifact | Meaning |
|---|---|
| Authorization code | Temporary, one-time value exchanged for tokens |
| ID token | Identity evidence addressed to the OIDC client |
| Access token | Authorizes calls to the intended protected resource |
| Refresh token | Obtains fresh tokens without an interactive login, when issued |
| Session cookie | Maintains the application's own signed-in session |

Unlike the browser redirect, the backend token exchange is generally not visible in browser DevTools.

### App registration vs enterprise application

| App registration (application object) | Enterprise application (service principal) |
|---|---|
| Defines the application | Represents the application in a particular tenant |
| Client ID, credentials, redirect URIs and app-role definitions | User/group assignments, consent grants and app sign-in logs |
| One application definition in its home tenant | Separate local service principal in each consuming tenant, where provisioned |

Creating an app registration in the Entra portal normally also creates its home-tenant service principal. Both share the Application (client) ID but have different object IDs.

**Assignment, consent and authorization are different controls:**

- Assignment determines who may sign into the enterprise application when assignment is required.
- Consent authorizes requested API permissions; admin consent may be necessary under tenant policy.
- Conditional Access evaluates the conditions under which authentication is permitted.
- App roles determine application-specific privileges after authentication.
- OIDC scopes such as `openid profile email` request identity information; they do not grant Grafana Admin or Viewer privileges.

## 4. Register Grafana in Microsoft Entra ID

Navigate to **App registrations → New registration**.

| Setting | Value |
|---|---|
| Name | Grafana |
| Supported account types | Accounts in this organizational directory only |
| Platform | Web |
| Redirect URI | https://grafana.corp.barry-tech.com/login/azuread |

The redirect URI is Grafana's receiving endpoint, defined by its native Entra authentication provider. It must match the application configuration exactly.

Under **Certificates & secrets**, create a client secret. Record the **Value**, not the secret ID, securely. Record the Application (client) ID and Directory (tenant) ID. Keep the server-side client confidential; do not enable implicit or public client flows.

Under **Endpoints**, locate the v2 authorization and token URLs. The OIDC discovery document is the authoritative source for the provider's issuer, endpoints and signing-key URL:

```text
https://login.microsoftonline.com/TENANT_ID/v2.0/.well-known/openid-configuration
```

Replace TENANT_ID with the actual Directory (tenant) ID.

## 5. Configure application authorization

Navigate to **App registrations → Grafana → App roles → Create app role**.

| Display name | Allowed member types | Value |
|---|---|---|
| Grafana Admin | Users/Groups | Admin |
| Grafana Editor | Users/Groups | Editor |
| Grafana Viewer | Users/Groups | Viewer |

Navigate to **Enterprise applications → Grafana → Users and groups → Add user/group**. Assign the appropriate user or dedicated security group to each role. Set **Properties → Assignment required** to Yes for controlled access.

### How Grafana knows the app roles

Entra includes assigned app-role values in the token for Grafana. Illustrative ID token claims:

```json
{
  "aud": "GRAFANA_CLIENT_ID",
  "roles": ["Admin"]
}
```

- The **claim** is a statement about identity or authorization; here, `roles` contains the assigned app-role values.
- The native Entra provider in Grafana already understands the exact values `Admin`, `Editor` and `Viewer`. No custom mapper is needed.
- A display name of Administrator is acceptable, but a **Value** of Administrator is not the built-in Admin role.
- Grafana Admin is an organization administrator, distinct from GrafanaAdmin (server administrator).
- Strict role mapping prevents an unmapped user from receiving a fallback role.

## 6. Configure Grafana authentication

Sign in with the local Grafana administrator. Open **Administration → Authentication → Entra ID**.

| Setting | Value |
|---|---|
| Enabled | On |
| Client ID | Entra Application (client) ID |
| Client secret | Secret Value |
| Scopes | openid profile email |
| Authorization URL | https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/authorize |
| Token URL | https://login.microsoftonline.com/TENANT_ID/oauth2/v2.0/token |
| Allowed organizations | TENANT_ID |
| Allow sign up | On (external OAuth user creation) |
| Auto login | Off |
| Use PKCE | On |
| Role attribute strict | On |
| Skip org role sync | Off |
| Allow assign Grafana admin | Off |

These are the reproduction settings; the exact saved advanced options were not independently captured. If following the official provider guide, also register the application root URL as instructed. Keep local sign-up disabled and retain local administrator access.

During the first sign-in, Entra displayed an admin-consent request. After it was addressed, login succeeded. Review the actual requested permissions under the enterprise application; grant only necessary permissions. Consent does not replace user/role assignment.

## 7. Validation

Open Grafana in an incognito window and select **Sign in with Microsoft**. Verify the actual organization role using the Grafana administrator console.

| Validation performed | Result |
|---|---|
| Direct Entra SSO | Passed |
| Admin app-role assignment | Passed |
| Viewer app-role assignment | Passed |

If authentication succeeds but the role is incorrect, check the app-role **Value**, enterprise application assignment, token claims and Grafana role synchronization. Entra sign-in logs help isolate authentication and access-policy failures.

## 8. Comparison with SAML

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

## 9. References

- [Grafana native Entra ID authentication](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/entraid/)
- [Microsoft Entra application objects and service principals](https://learn.microsoft.com/en-us/entra/identity-platform/app-objects-and-service-principals)
- [Microsoft Entra app roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps)
- [Microsoft identity platform authorization code flow](https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-auth-code-flow)
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

Never commit client secrets, raw tokens or session cookies to GitHub.
