# IAM-018 — Grafana Cloud Integration with Microsoft Entra ID (SAML 2.0)

**BarryTech Enterprise IAM Lab**  
**Date:** December 27, 2026  
**Outcome:** SAML SSO and Admin/Viewer role mapping successfully tested.  
**Next lesson:** SCIM provisioning with the same enterprise application.

## 1. Objective

Integrate a SaaS application with Microsoft Entra ID using SAML 2.0, configure application roles, and prepare a stable identity identifier for SCIM provisioning.

This lab uses the Grafana Cloud trial rather than the existing self-hosted Grafana. Grafana's native SCIM integration requires SAML for authentication with the same identity provider. This is a Grafana product requirement, not a restriction of the SCIM standard.

## 2. Architecture

```mermaid
flowchart LR
    U[Employee / browser] --> G[Grafana Cloud — SP]
    G <-->|SAML 2.0| E[Microsoft Entra ID — IdP]
    E --- R[App roles and user assignments]
```

| Component | Configuration |
|---|---|
| Identity provider (IdP) | Microsoft Entra ID — barry-tech.com |
| Service provider (SP) | Grafana Cloud stack: https://dashingdune570.grafana.net |
| Enterprise application | Grafana-SAML |
| Authentication method | SP-initiated SAML 2.0 |
| Authorization | Entra app roles and Grafana SAML role mapping |

No additional VM, DNS, Nginx, Docker or private CA configuration is required.

## 3. Core IAM concepts

### SAML authentication flow

1. The user opens Grafana and selects Microsoft Entra ID.
2. Grafana generates a SAML AuthnRequest and redirects the browser to Entra.
3. Entra authenticates the user and evaluates applicable assignment and access policies.
4. Entra returns a SAML response containing the signed authentication evidence and user attributes through the browser to Grafana's ACS endpoint.
5. Grafana validates the response, identifies the user, interprets role claims and establishes a session.

| Term | Meaning |
|---|---|
| Entity ID | Unique identifier for the SP or IdP; not necessarily a reachable URL |
| ACS URL | SP endpoint that receives the SAML response |
| NameID | Identifier of the authenticated subject within the SAML assertion |
| SAML assertion | XML structure carrying statements about the authenticated subject |
| Attribute / claim | Individual item of identity or authorization information carried in the assertion |
| Metadata | XML describing identifiers, endpoints, bindings and public certificates |
| JIT provisioning | Creates an application account when a user successfully signs in for the first time |

### Signed requests vs. signed responses

The two directions involve separate signing keys and trust relationships:

| Direction | Signer | Verifier |
|---|---|---|
| SAML authentication request | Grafana private key | Entra, using Grafana's public verification certificate |
| SAML response or assertion | Entra private key | Grafana, using Entra's public signing certificate |

Request signatures protect the origin and integrity of authentication requests when enforced. Response/assertion signatures allow the SP to verify the identity information issued by the IdP. Signing does not encrypt the contents; TLS protects the transport. The SAML keys are separate from a website's HTTPS certificate.

## 4. Configure Grafana Cloud SAML

Open **Administration → Authentication → SAML**.

### General settings

| Setting | Value |
|---|---|
| Display name | Microsoft Entra ID |
| Entity ID | https://dashingdune570.grafana.net/saml/metadata |
| Allow signup | On (JIT during initial SAML testing) |
| Auto login | Off |
| Single logout | Off |
| Identity provider initiated login | Off |
| Max issue delay | Default 90 seconds |
| Metadata valid duration | Default 48 hours |

The Entity ID format and ACS path are defined by Grafana's documentation, not by the SAML specification. Verify the SP metadata and generated endpoints when reproducing the integration.

### Sign requests

For the signed-request configuration, enable **Sign requests**, select **Generate key and certificate**, use the generated X.509 certificate and private key, and select **RSA-SHA256**. Keep the private key secret. Retain the public certificate for Entra verification.

Signed requests are not universally mandatory in SAML. To enforce them in Entra, upload the Grafana public certificate under the enterprise application's **Single sign-on → SAML Certificates → Verification certificates** and enable **Require verification certificates**. This is distinct from the Entra token-signing certificate downloaded from the IdP. When enforcement is enabled, initiate testing from Grafana.

The lab wizard advanced through the signing step; the final certificate details and Entra verification enforcement were not separately captured, so verify them when reproducing this setup.

## 5. Configure the Entra enterprise application

In the Entra admin center, open **Enterprise applications → New application** and create a dedicated SAML-capable application named **Grafana-SAML** (for example, the Microsoft Entra SAML Toolkit gallery template).

Select **Single sign-on → SAML**.

### Basic SAML Configuration

| Setting | Value |
|---|---|
| Identifier (Entity ID) | https://dashingdune570.grafana.net/saml/metadata |
| Reply URL (ACS URL) | https://dashingdune570.grafana.net/saml/acs |
| Sign on URL | https://dashingdune570.grafana.net |

Copy the **App Federation Metadata URL** from Entra's SAML Certificates section. In Grafana's **Connect Grafana with Identity Provider** step, use it as the IdP metadata URL. This establishes trust in Entra's identity provider metadata and signing keys.

Set **Assignment required** to Yes under the enterprise application properties for controlled lab access. Assign only designated test users or groups.

### Attributes & Claims

The source attribute is a property in the Entra directory. The claim name identifies that information in the SAML assertion. Grafana must use the exact claim name to find its value.

The following table combines the standard claims and the two additional claims used in this lab.

| SAML claim name | Entra source attribute |
|---|---|
| NameID (required subject) | user.objectid |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name | user.userprincipalname |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress | user.mail |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname | user.givenname |
| http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname | user.surname |
| http://schemas.microsoft.com/identity/claims/displayname | user.displayname |
| userUID | user.objectid |

To add the display name, use **Add new claim**: Name `displayname`, Namespace `http://schemas.microsoft.com/identity/claims`, Source Attribute, Source attribute `user.displayname`.

To add the SCIM correlation claim, use **Add new claim**: Name `userUID`, Namespace blank, Source Attribute, Source attribute `user.objectid`.

Keep the NameID format compatible with Grafana's requested format. Grafana initially displayed Transient, while Entra's selected format was truncated in the screenshot. The successful login confirms interoperability but not the exact final format.

### Why send userUID as well as NameID?

NameID identifies the subject of a SAML assertion. Grafana's External UID mapping expects a separate attribute called `userUID` for correlation with SCIM `externalId`. Using the same source value in NameID alone does not replace that additional claim.

The Entra Object ID is stable during the lifetime of the directory object, unlike UPN or email, and allows the application to identify the same person across authentication and provisioning.

## 6. Configure Grafana user mapping

In **Administration → Authentication → SAML → User mapping**, set:

| Grafana field | SAML attribute name |
|---|---|
| Name attribute | http://schemas.microsoft.com/identity/claims/displayname |
| Login attribute | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name |
| Email attribute | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress |
| External UID attribute | userUID |
| Groups / Org attribute | Blank for this exercise |
| Azure AD service account configuration | Blank |
| Force use Graph API | Off |

Do not add Microsoft Graph permissions merely to map app roles. Group-overage lookup is a separate use case.

These names were obtained from the Grafana and Microsoft documentation and must match the actual Entra claims. Claim URIs are identifiers, not URLs that Grafana calls.

## 7. Configure app roles and SAML authorization

App roles are application-specific permissions, independent of the sign-in protocol. Entra can deliver them in OIDC JWTs or SAML assertions.

In **App registrations → Grafana-SAML → App roles**, define the following roles for Users/Groups (use the application object corresponding to the enterprise application's Application ID):

| Display name | Value | Grafana role |
|---|---|---|
| Grafana Admin | Admin | Organization administrator |
| Grafana Editor | Editor | Edit dashboards |
| Grafana Viewer | Viewer | View dashboards |

Assign roles using **Enterprise applications → Grafana-SAML → Users and groups**. Check the assigned role, not just Default Access.

### Role claim

Role mapping initially failed. The troubleshooting procedure is to ensure Entra actually emits the assigned app roles, rather than assuming application assignment alone is sufficient.

In **Attributes & Claims**, if the required role claim is not already present, add:

| Field | Value |
|---|---|
| Name | role |
| Namespace | http://schemas.microsoft.com/ws/2008/06/identity/claims |
| Source | Attribute |
| Source attribute | user.assignedroles |

Illustrative SAML assertion fragment:

```xml
<Attribute Name="http://schemas.microsoft.com/ws/2008/06/identity/claims/role">
  <AttributeValue>Admin</AttributeValue>
</Attribute>
```

### Map roles in Grafana

| Setting | Value |
|---|---|
| Role attribute | http://schemas.microsoft.com/ws/2008/06/identity/claims/role |
| None | Blank |
| Viewer | Viewer |
| Editor | Editor |
| Admin | Admin |
| Skip organization role sync | Off |

Save and apply the configuration, then sign out and initiate a fresh SAML login. Grafana evaluates role mapping at sign-in. The app-role **Value**, not the display name, must match the configured Grafana mapping. An unmatched role normally falls back to Viewer unless another default is configured; application assignment remains important.

Unlike the native Entra OIDC connector in IAM-016, this SAML integration allows explicit mappings from arbitrary incoming role values to Grafana's internal roles. For example, Administrator could map to Admin if configured accordingly.

## 8. Validation

Keep the original Cloud Portal administrator session open. In an incognito window, navigate to the stack's login page (https://dashingdune570.grafana.net/login) and select the SAML provider. Use a designated Entra user, not the Grafana Cloud Portal login.

Observed results under **Administration → Users and access → Users**:

| Test identity | Origin | Role | Result |
|---|---|---|---|
| adm.alpha.barry | SAML | Viewer | Passed |
| adm.mamoudou.barry | SAML | Admin | Passed |
| Original Cloud Portal account | grafana.com | Admin | Preserved |

The initial apparent Admin result was actually the Cloud Portal account, identifiable by the `grafana.com` origin. The final screenshot confirmed two SAML users with different roles. Exact final claim configuration was not separately captured after troubleshooting.

The **Provisioned** column was empty for the SAML users at this stage. These accounts were created through JIT rather than SCIM.

## 9. Prepare for SCIM

Retain this enterprise application and SAML configuration for the next lab.

| Function | Mechanism |
|---|---|
| Authenticate user | SAML |
| Convey application role | SAML role claim |
| Enforce permissions | Grafana RBAC |
| Maintain user accounts and teams | SCIM (next lesson) |
| Link authentication to a provisioned account | SAML userUID = SCIM externalId = Entra user.objectid |

SCIM provisioning does not require the employee to log in. Grafana SCIM provisions users and teams, while SAML role synchronization handles basic roles. For the first SCIM test, use a new test account that has never signed in to Grafana to demonstrate pre-provisioning independently of JIT.

## 10. References

- [Grafana — SAML with Microsoft Entra ID](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/saml/configure-saml-with-entraid/)
- [Grafana — SAML user interface and mapping](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/saml/saml-ui/)
- [Grafana — SAML role and team sync](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-authentication/saml/configure-saml-team-role-mapping/)
- [Microsoft — SAML token claims](https://learn.microsoft.com/en-us/entra/identity-platform/reference-saml-tokens)
- [Microsoft — Configure the role claim](https://learn.microsoft.com/en-us/entra/identity-platform/enterprise-app-role-management)
- [Microsoft — Enforce signed authentication requests](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/howto-enforce-signed-saml-authentication)
- [Grafana — SCIM provisioning](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-scim-provisioning/)

Keep private keys, secrets, raw SAML responses and session cookies out of the repository. Public certificate and metadata information can be recorded as appropriate.
