# IAM-015B — SAML 2.0 Federation: Microsoft Entra ID and Keycloak

**Project:** BarryTech Enterprise IAM Engineering Lab  
**Category:** Application integration, federation and single sign-on  
**Prerequisite:** IAM-015A — Keycloak Infrastructure Deployment  
**Lab date:** December 24–25, 2026  
**Status:** SP-initiated sign-in and account mapping demonstrated; additional security validation and clean rebuild pending.

## 1. Purpose and learning objectives

This lab establishes trust between Microsoft Entra ID and self-hosted Keycloak using SAML 2.0. An employee can authenticate using their corporate Entra identity rather than maintaining another password in Keycloak.

The objective is not merely to configure SSO, but to understand what each system does, how identity travels between them, why the configuration values must match, and how to validate and recreate the integration.

After completing this lab, be able to explain:

- Authentication, authorization, federation, SSO and provisioning.
- Identity providers, service providers and identity brokers.
- Entity IDs, ACS URLs, metadata, SAML bindings and RelayState.
- NameID, UPN, object ID, attributes and claims.
- SAML authentication requests, responses, assertions and signatures.
- Just-in-time account creation, claim mapping and identity lifecycle limitations.
- How to validate successful and denied access, and reset the integration safely.

## 2. Existing environment

This lesson starts after Docker, PostgreSQL, Keycloak, Nginx, internal DNS and HTTPS have been deployed and validated in IAM-015A. VM creation and infrastructure installation are intentionally excluded.

| Component | Configuration |
|---|---|
| Identity provider (IdP) | Microsoft Entra ID, BarryTech tenant |
| Service provider (SP) / identity broker | Keycloak 26.8.4 |
| Keycloak realm | barrytech |
| Realm display name | BarryTech |
| Internal Keycloak URL | https://keycloak.corp.barry-tech.com |
| Keycloak host | srv-app01 (192.168.1.150) |
| Database | PostgreSQL 17 |
| HTTPS termination | Nginx; trusted BarryTech lab CA |
| Entra enterprise application | Keycloak (non-gallery) |
| Federation protocol | SAML 2.0 |
| Test application | Keycloak built-in account console |
| Proposed future application | Grafana (not yet deployed in this lesson) |

Tenant identifiers, application identifiers and personal user details are omitted from this public-facing runbook. Replace placeholders with values from your own tenant. Never commit passwords, client secrets, private keys, session cookies, raw SAML responses or live RelayState values.

### Architecture

```mermaid
flowchart LR
    U[Employee browser]
    E[Microsoft Entra ID]
    K[Keycloak / realm barrytech]
    A[Keycloak account console]
    D[(PostgreSQL)]
    U -->|1. Open account console| A
    A -->|2. Request authentication| K
    U -->|3. SAML request via browser| E
    E -->|4. SAML response via browser| U
    U -->|5. POST response to ACS| K
    K -->|6. Create or link user| D
    K -->|7. Establish session| A
```

The browser carries the SAML request and response between the systems. Entra does not need a direct inbound connection to the private Keycloak ACS for this browser-based flow. The user's browser must be able to reach both Entra and Keycloak, resolve the internal hostname, and trust the Keycloak HTTPS certificate.

## 3. Theory: Identity and access fundamentals

| Term | Meaning | Example in this lab |
|---|---|---|
| Identification | Claiming who you are | Entering a corporate UPN |
| Authentication (AuthN) | Proving the claimed identity | Entra verifies credentials and applies applicable MFA |
| Authorization (AuthZ) | Deciding what an authenticated identity may access | Enterprise application assignment and Keycloak/application roles |
| Provisioning | Creating, updating or removing an account | Keycloak creates a local user on first federated login |
| Federation | A trust relationship allowing one system to accept another's identity information | Keycloak trusts SAML assertions from Entra |
| Single sign-on (SSO) | Using an existing authentication session to access applications without repeatedly entering credentials | Entra may reuse its session when the employee accesses Keycloak |
| Identity provider (IdP) | System that authenticates the user and issues identity information | Entra ID |
| Service provider (SP) | System that consumes trusted identity information and provides a service | Keycloak, relative to Entra |
| Identity broker | Intermediary that delegates authentication to an external IdP and manages downstream identity | Keycloak |

Federation and SSO are related but not identical. Federation establishes trust across identity boundaries; SSO describes the sign-in experience. A federated sign-in may still require MFA or reauthentication if policy requires it.

A user being authenticated does not automatically make them authorized. Entra can decide whether an employee may sign in to the Keycloak enterprise application; Keycloak and any downstream application still make their own authorization decisions.

### Why use Keycloak if Entra is already an IdP?

Keycloak and Entra overlap as identity platforms, but Keycloak is also a self-hosted broker that can integrate multiple upstream identity providers and expose standard protocols to downstream applications. This lab demonstrates a multi-system trust model rather than replacing Entra.

A future design could allow Grafana to use Keycloak via OpenID Connect while Entra authenticates the employee via SAML. The two relationships have separate clients, trust settings and sessions. Grafana can also integrate directly with Entra; it does not inherently require Keycloak.

## 4. Theory: SAML 2.0

Security Assertion Markup Language (SAML) is an XML-based standard used to exchange authentication and identity information. SAML Web Browser SSO commonly involves an identity provider, a service provider and a browser.

### 4.1 Core configuration terms

| Term | Definition | Lab value |
|---|---|---|
| SP entity ID | Unique logical identifier of the application consuming SAML assertions; the expected audience in this integration | https://keycloak.corp.barry-tech.com/realms/barrytech |
| IdP entity ID | Identifier of the trusted SAML issuer | https://sts.windows.net/TENANT_ID/ |
| ACS (Assertion Consumer Service) URL | Endpoint where the browser delivers the SAML response | https://keycloak.corp.barry-tech.com/realms/barrytech/broker/entra-id/endpoint |
| SSO service URL | Endpoint at the IdP to which the authentication request is sent | https://login.microsoftonline.com/TENANT_ID/saml2 |
| Single logout service URL | Endpoint for federated logout messages, if supported and configured | https://login.microsoftonline.com/TENANT_ID/saml2 (observed in imported settings) |
| Federation metadata | XML description of supported endpoints, identifiers, bindings and signing keys | App Federation Metadata URL from Entra |
| Binding | Specifies how a SAML message is transported | HTTP-POST or HTTP-Redirect |
| RelayState | State that accompanies a SAML message so the recipient can resume the intended browser transaction | Opaque Keycloak-generated value in the observed request |

**Entity ID is not the ACS URL.** An entity ID answers “Who is this system?” An ACS URL answers “Where should the response be delivered?” Entity IDs often resemble URLs but are logical identifiers, not necessarily browsable endpoints.

In Keycloak, the broker **Redirect URI** displayed at the top of the SAML identity provider configuration is the ACS URL. In Entra, the same value is called **Reply URL (Assertion Consumer Service URL)**.

### 4.2 SP-initiated versus IdP-initiated SSO

SP-initiated SSO starts at the application. Keycloak sends an AuthnRequest to Entra, and Entra returns a response tied to that transaction. This is the flow validated in this lab.

IdP-initiated SSO starts at the identity provider (for example, an application tile). A true unsolicited SAML response is sent without a prior SP AuthnRequest. The receiving application must explicitly support that flow and know how to route the user. A My Apps tile pointing to the Keycloak account URL can instead launch SP-initiated SSO. Do not assume the broker ACS alone supports unsolicited sign-in; this was not tested.

```mermaid
sequenceDiagram
    actor U as Employee / browser
    participant K as Keycloak (SP)
    participant E as Entra (IdP)
    U->>K: Open account console
    K-->>U: Offer Microsoft Entra ID login
    U->>K: Select Microsoft Entra ID
    K-->>U: AuthnRequest + RelayState
    U->>E: Deliver AuthnRequest
    E->>E: Evaluate user, assignment and applicable policies
    E-->>U: SAMLResponse + RelayState
    U->>K: POST to ACS
    K->>K: Validate trust, assertion and transaction
    K->>K: Map claims, create/link user, establish session
    K-->>U: Account console
```

### 4.3 Request, response and assertion

- **AuthnRequest:** The SP asks the IdP to authenticate the user. It identifies the requester, its desired response endpoint and the transaction.
- **SAMLResponse:** The IdP's protocol-level reply. It contains a status and, on success, typically an assertion.
- **Assertion:** The actual statement about the authenticated subject; it can include subject identity, authentication details, attributes and restrictions.

A conceptual (not captured) SAML response contains:

| Field | Why it matters |
|---|---|
| Issuer | Identifies the trusted Entra IdP |
| Status | Indicates whether the protocol operation succeeded |
| InResponseTo | Correlates a solicited response with the original request |
| Destination | Identifies the intended response endpoint |
| Subject / NameID | Identifies the authenticated user to the SP |
| SubjectConfirmationData / Recipient | Restricts where the bearer assertion may be accepted |
| AudienceRestriction | Limits the assertion to the intended SP entity ID |
| NotBefore / NotOnOrAfter | Restricts the assertion's validity period |
| AuthnStatement | Provides authentication-event details |
| AttributeStatement | Contains additional user claims |
| Signature | Enables verification of authenticity and integrity |

The IdP's statement is accepted because of established trust and successful checks, not simply because a username appears in it. Expired assertions, incorrect issuer/audience/recipient, invalid signatures and replayed messages must not be accepted. Maintain accurate clocks on participating servers.

### 4.4 Bindings, encoding and RelayState

- HTTP-Redirect commonly carries a DEFLATE-compressed, Base64-encoded and URL-encoded message in a query parameter.
- HTTP-POST commonly carries Base64-encoded XML as an HTML form field.
- The AuthnRequest's ProtocolBinding specifies the requested **response** binding, not necessarily how that request itself arrived.
- Base64 is a reversible encoding, not encryption or a security control.
- RelayState is not the assertion, a user identifier, or a password. It helps preserve transaction/navigation context, must be treated as untrusted unless protected and validated, and should not be manipulated or published.

## 5. Theory: NameID, UPN and claims

These terms are often confused because they can all represent user-related information.

| Term | Purpose | Example |
|---|---|---|
| UPN (User Principal Name) | Directory sign-in name | employee@barry-tech.com |
| Email / mail | Messaging address | employee@barry-tech.com; may differ from UPN |
| sAMAccountName | Legacy on-premises AD sign-in name | employee |
| Entra object ID | Directory identifier of a particular object for its lifetime | GUID; changes if the user object is deleted and recreated |
| NameID | SAML protocol subject identifier that the SP uses to recognize a user | Persistent opaque identifier, or another configured format |
| Claim / attribute | Named assertion about a user | givenname = Alex, surname = Example |
| Local username | How Keycloak represents the user in its own database | employee@barry-tech.com |

A UPN identifies a directory login; it may change if an employee changes name or domain. An email address is not guaranteed to be the same as the UPN. An object ID identifies the specific directory object, but is not an email or a username.

NameID identifies the subject of a SAML assertion. Its **format** describes the type of identifier, while the source/transform configuration influences its value. A persistent NameID from Entra is generally an opaque, pairwise identifier scoped to the federation relationship; do not expect it to equal the source object ID literally. A replacement enterprise application or identity object can affect the identifier. Inspect your own assertion to confirm the actual value.

Common NameID formats:

| Format | Typical behavior |
|---|---|
| persistent | Stable, opaque identifier within a federation relationship |
| transient | Temporary identifier for a transaction or short-lived context |
| emailAddress | Identifier formatted as an email address; stability depends on the source |
| unspecified | No specific identifier format declared |

A stable federation subject is preferable to treating an editable email address as the unique linking key. In Keycloak, the external identity link associates an IdP and its external subject with a local user. A readable username or email is separately mapped; it is not inherently the external subject.

Claims supply additional facts, including name, email and potentially group membership or roles. Claims are not permissions by themselves: the receiving application must decide how to use them.

### 5.1 Entra default SAML attributes observed in this lab

Each attribute below has the namespace prefix:

```text
http://schemas.xmlsoap.org/ws/2005/05/identity/claims/
```

| Claim suffix | Entra source | Meaning |
|---|---|---|
| emailaddress | user.mail | Email |
| givenname | user.givenname | First name |
| surname | user.surname | Last name |
| name | user.userprincipalname | UPN |

The original Entra NameID screen showed user.userprincipalname. For the rebuild, use persistent NameID with a stable subject configuration (user.objectid as the selected source where supported). The captured Keycloak request confirms that persistent format was requested, but the final Entra NameID source and returned assertion were not independently captured. Do not document them as verified.

### 5.2 JIT provisioning versus SCIM

Just-in-time provisioning creates or links a Keycloak user when the user first successfully signs in. The broker may also update mapped attributes on subsequent sign-ins.

SCIM is a separate protocol for managing identity lifecycle through create/update/delete or disable operations. It can provision accounts before first login and support deprovisioning without waiting for the user to sign in.

SAML is not a complete provisioning or offboarding system. Removing an Entra application assignment does not necessarily delete the existing Keycloak user, revoke already-issued application sessions or remove local roles. Those lifecycle operations require deliberate design and validation.

## 6. Theory: Trust and security

Three security mechanisms have different purposes:

| Mechanism | Protects | In this lab |
|---|---|---|
| TLS / HTTPS | Network transport between browser and server | Nginx TLS certificate trusted through BarryTech root CA |
| SAML XML signature | Integrity and authenticity of the signed SAML message or assertion | Entra signs using its signing private key; Keycloak verifies using the trusted public certificate |
| SAML assertion encryption | Confidentiality of the assertion itself beyond the transport channel | Optional and not enabled in the initial lab |

The private key used by Entra to sign assertions is not the Keycloak/Nginx TLS private key. The Entra metadata advertises the public signing certificate; Keycloak uses that certificate to validate the signature. The BarryTech CA certificate is for HTTPS trust. Neither replaces the other.

Recommended baseline for the rebuild: Entra signs both response and assertion using SHA-256; Keycloak validates signatures and requires signed assertions. Keep assertion encryption off for this initial learning lab unless deliberately configuring it. Enabling signature validation must not be confused with requiring encryption.

The observed AuthnRequest XML did not include an XML signature. Request signing can be configured separately by sharing the SP's signing certificate with the IdP; do not infer from this that the response was unsigned. Verify response signatures and actual signing configuration separately.

Additional controls:

- Verify trusted issuer, expected audience and ACS, message correlation, expiry and replay protection.
- Protect broker state and restrict redirects.
- Use a dedicated test group and least privilege.
- Keep automatic account linking by email disabled; retain the first broker login flow.
- Do not blindly enable Trust Email: understand whether the upstream provider has validated email ownership.
- Track certificate expiry and rollover. Refresh trusted metadata or manage old/new signing certificates during a controlled overlap, according to the provider's supported configuration. Test the new key before removing trust in the old one.
- Treat SAML assertions as sensitive authentication material. Never upload a captured live assertion to an online decoder or public repository.

## 7. Implementation: Create the Entra enterprise application

### 7.1 Create a non-gallery application

1. Sign in to https://entra.microsoft.com using an appropriately authorized administrative account.
2. Open **Identity → Applications → Enterprise applications → New application**.
3. Select **Create your own application**.
4. Name the application **Keycloak**.
5. Select **Integrate any other application you don't find in the gallery (Non-gallery)**.
6. Select **Create**.

A gallery entry was suggested in the portal, but the non-gallery path was chosen to learn the underlying SAML configuration manually. An enterprise application represents the service principal through which Entra controls access and SSO. It is not the Keycloak container itself.

### 7.2 Configure Basic SAML Configuration

Open the new enterprise application → **Single sign-on → SAML → Basic SAML Configuration → Edit**.

| Field | Value |
|---|---|
| Identifier (Entity ID) | https://keycloak.corp.barry-tech.com/realms/barrytech |
| Reply URL (ACS) | https://keycloak.corp.barry-tech.com/realms/barrytech/broker/entra-id/endpoint |
| Sign-on URL | Leave blank for the initial test |
| Relay State | Leave blank |
| Logout URL | Leave blank for the initial test |

Save. Copy the values exactly, including the realm and broker alias; do not add trailing slashes arbitrarily.

The optional sign-on URL can later point to the account console to launch SP-initiated login from an application tile.

### 7.3 Configure Attributes & Claims

Open **Attributes & Claims → Edit**.

1. Review the unique user identifier (NameID).
2. For the rebuild, use **Persistent** format and a stable source configuration as discussed in Section 5; inspect the actual returned identifier.
3. Retain the four default attributes described in Section 5.1.
4. Make sure the test employee has populated UPN, mail, first name and surname.
5. No group claim is necessary for this basic account console test.

The observed advanced claims settings were: attribute name format disabled, issuer with application ID disabled, audience override none, no custom claims provider configured.

### 7.4 Configure certificate and obtain metadata

In **SAML Certificates**, review the active certificate, expiration, signing option and signing algorithm. For the rebuild, select **Sign SAML response and assertion** and **SHA-256**, then save if changes are needed.

Copy **App Federation Metadata URL**. Keycloak can use this to retrieve the IdP entity ID, SSO/SLO endpoints, supported formats and signing certificate. Alternatively, obtain the Federation Metadata XML for supported import workflows.

A separate Certificate (Base64) download is not normally required when the metadata provides the signing certificate and Keycloak is configured to validate it. Keep track of this certificate for rollover. The signing selections above are the intended baseline; the prior final selections were not independently captured.

### 7.5 Control access

In enterprise application **Properties**, use:

| Property | Intended configuration |
|---|---|
| Enabled for users to sign-in | Yes |
| Assignment required | Yes |
| Visible to users | Yes (optional for discovery) |

Create or reuse a dedicated security group, for example **SG-APP-Keycloak-Users**. Add a nonprivileged test employee and assign the group to the Keycloak enterprise application under **Users and groups** (where group assignment is licensed). Direct assignment of the test user is an alternative.

Assignment controls access to the enterprise app, not Keycloak administrative privileges. Confirm actual assignments before testing. The previous group membership and assignment settings were not independently captured.

## 8. Implementation: Configure Keycloak SAML identity provider

1. Open the Keycloak administration console.
2. Switch to realm **barrytech**, not master.
3. Open **Identity providers → SAML v2.0**.
4. Enter the following general configuration.

| Field | Value |
|---|---|
| Alias | entra-id |
| Display name | Microsoft Entra ID |
| Redirect URI (generated) | https://keycloak.corp.barry-tech.com/realms/barrytech/broker/entra-id/endpoint |
| Service provider entity ID | https://keycloak.corp.barry-tech.com/realms/barrytech |
| Use entity descriptor | On |
| SAML entity descriptor | Paste the Entra App Federation Metadata URL |

The alias is part of the ACS URL. If the alias changes, update Entra's Reply URL as well.

Confirm the imported metadata values:

| Keycloak field | Expected value |
|---|---|
| Identity provider entity ID | https://sts.windows.net/TENANT_ID/ |
| Single Sign-On service URL | https://login.microsoftonline.com/TENANT_ID/saml2 |
| Single logout service URL | Imported Entra SAML logout endpoint |
| Artifact Resolution service URL | Blank for this flow |

Review the following settings before adding or saving the provider. Labels may differ slightly across Keycloak versions.

| Setting | Intended value / reason |
|---|---|
| Enabled | On |
| NameID policy format | Persistent |
| Principal type | Subject NameID |
| Allow create | On; Entra may ignore this SAML request flag |
| Validate signature | On |
| Want assertions signed | On |
| Want assertions encrypted | Off for initial lab |
| HTTP-POST binding response | On |
| Want AuthnRequests signed | Off for initial lab; request signing is a separate future exercise |
| Trust email | Off |
| First login flow | First broker login (default) |
| Hide on login page | Off |

Use **Add/Save** and verify the settings. The captured request confirms persistent NameID and requested POST response binding. Other security settings listed are the rebuild baseline, not an assertion that every toggle was previously verified.

## 9. Implementation: Claim mapping in Keycloak

### 9.1 Why mapping is necessary

The initial SSO attempt successfully reached Keycloak's **Update Account Information** screen, but the username was an opaque value and the first name, last name and email were blank. This showed that successful upstream authentication alone did not populate the local profile as desired.

The stable SAML subject identifies the user; it is not necessarily suitable as a display username. Attribute mappers translate Entra claim names into Keycloak profile fields.

### 9.2 Add four identity provider mappers

Go to **barrytech → Identity providers → entra-id → Mappers → Add mapper**.

For the three Attribute Importer mappers, leave **Friendly Name** blank; enter the complete URI in the Attribute Name field.

| Mapper name | Mapper type | Sync mode override | SAML attribute name | User attribute name |
|---|---|---|---|---|
| Map-FirstName | Attribute Importer | Force | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname | firstName |
| Map-LastName | Attribute Importer | Force | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname | lastName |
| Map-Email | Attribute Importer | Force | http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress | email |

Configure the username separately:

| Field | Value |
|---|---|
| Name | Map-Username |
| Mapper type | Username Template Importer |
| Sync mode override | Import |
| Target | LOCAL |
| Template | See below |

```text
${ATTRIBUTE.http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name}
```

**Force** means the mapped value can be updated on subsequent broker sign-ins; it is not background synchronization. **Import** applies the mapping during initial import rather than treating every sign-in as a username rename. Verify behavior on existing users and test UPN changes separately.

The expected outcome: a readable local Keycloak account using the UPN, plus first name, last name and email from Entra. The underlying linked subject remains distinct from the local username.

## 10. Test and validate

### 10.1 Positive sign-in test

1. Open an InPrivate/incognito browser window on a machine that can resolve the Keycloak hostname and trusts the lab CA.
2. Open the account console:

   https://keycloak.corp.barry-tech.com/realms/barrytech/account/

3. Select **Microsoft Entra ID**.
4. Authenticate as the assigned test employee.
5. Complete applicable authentication challenges.
6. If the first broker login flow requests profile review, verify the received information and complete the process.
7. Confirm the Keycloak account console displays the expected UPN, email and names.

**Observed:** After completing the mapping and login exercise, the Keycloak personal information page showed the expected username, email, first name and last name.

### 10.2 Review Entra sign-in logs

In the Entra enterprise app, open **Sign-in logs** (or **Monitoring & health → Sign-in logs** and filter Application = Keycloak).

Review the interactive sign-in record, status, user, application, authentication details and Conditional Access results.

**Observed:** Interactive sign-in records for the Keycloak application were visible, including the expected member account and browser client. The screenshot did not independently establish the exact MFA or Conditional Access policy applied. Check these fields separately.

### 10.3 Review Keycloak user and session

In the barrytech realm, open **Users**, select the test user, and inspect:

- Details (profile attributes).
- Identity provider / federated identity link (entra-id).
- Credentials (verify that no local password was unnecessarily created).
- Role mapping (no unexpected privileged roles).
- Sessions and sign-in events, if enabled.

Sign in again using the same Entra account. Verify that the existing Keycloak user is reused rather than creating a duplicate.

### 10.4 Negative access and lifecycle tests

Use a separate disposable test employee or remove only the intended test assignment temporarily. Do not experiment on emergency administration accounts.

| Test | Expected result | Status |
|---|---|---|
| Assigned employee signs in and sees correct profile | Successful account access | Observed |
| Entra logs show interactive Keycloak events | Corresponding events available | Observed |
| Same employee signs in repeatedly | Existing identity link reused | Pending verification |
| Unassigned employee signs in with assignment required | Entra denies access; commonly AADSTS50105 | Pending |
| Remove test assignment and start a fresh login | New Entra-mediated login denied | Pending |
| Revoke existing Keycloak user sessions | Existing Keycloak sessions invalidated according to application behavior | Pending |
| Verify issuer, audience and signature in actual response | All expected values and signature checks confirmed | Pending |
| Validate exact MFA/Conditional Access behavior | Entra authentication detail matches policy | Pending |

A fresh sign-in test is important because a user may still have an existing Keycloak or application session. Entra and Keycloak maintain independent sessions. A SAML assertion is not the same as the session cookie that keeps the user signed in. For offboarding, combine upstream access removal with required local account/session changes.

## 11. Inspect the SAML protocol in browser developer tools

The goal is to understand the messages exchanged, not merely watch the login succeed.

### 11.1 Capture an AuthnRequest

1. Open the Keycloak account console in a fresh private browser.
2. Open DevTools (F12) → **Network** before initiating login.
3. Select **All**, enable **Preserve log**, and clear existing entries.
4. Select Microsoft Entra ID.
5. Find the request to the Entra SAML endpoint (filter by saml2 if useful).
6. Inspect **Headers** for method and URL, then **Payload** or query parameters for SAMLRequest and RelayState.
7. Copy only the encoded SAMLRequest field, not the full HTML response.

The following sanitized XML represents the real AuthnRequest decoded during this lab. The transaction ID and tenant ID are replaced; the timestamp and structure are illustrative of the observed request.

```xml
<samlp:AuthnRequest
  xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
  xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
  AssertionConsumerServiceURL="https://keycloak.corp.barry-tech.com/realms/barrytech/broker/entra-id/endpoint"
  AttributeConsumingServiceIndex="0"
  Destination="https://login.microsoftonline.com/TENANT_ID/saml2"
  ForceAuthn="false"
  ID="ID_example"
  IssueInstant="2026-12-25T15:29:20.396Z"
  ProtocolBinding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
  Version="2.0">
  <saml:Issuer>https://keycloak.corp.barry-tech.com/realms/barrytech</saml:Issuer>
  <samlp:NameIDPolicy
    AllowCreate="true"
    Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent"/>
</samlp:AuthnRequest>
```

| Observed field | Interpretation |
|---|---|
| AssertionConsumerServiceURL | Keycloak tells Entra where to deliver the response |
| Destination | Entra SSO endpoint receiving the request |
| Issuer | Keycloak SP entity ID (not the user's identity) |
| ID | Unique request transaction identifier |
| IssueInstant | UTC timestamp when the request was issued |
| ForceAuthn=false | Existing IdP authentication may be reused, subject to policy |
| Version=2.0 | SAML protocol version |
| AttributeConsumingServiceIndex=0 | References the requested attribute service index |
| ProtocolBinding=HTTP-POST | Keycloak asks for the response using POST |
| NameIDPolicy Format=persistent | Requests a persistent subject identifier |
| AllowCreate=true | Indicates the IdP may create an identifier; Entra may ignore this flag |

The supplied SAMLRequest was directly Base64-decodable XML. The HTTP request method itself was not separately captured; inspect Headers to determine the actual request binding.

### 11.2 Decode locally using PowerShell

In Windows PowerShell, paste the following commands one at a time, then paste only the Base64 field when prompted. For a POST-bound SAML message:

```powershell
$encoded = Read-Host 'Paste only the SAMLRequest or SAMLResponse field'
$xmlText = [System.Text.Encoding]::UTF8.GetString(
    [System.Convert]::FromBase64String($encoded)
)
$xmlText
```

To inspect well-formed XML as an object:

```powershell
[xml]$saml = $xmlText
$saml.DocumentElement.LocalName
$saml.DocumentElement.OuterXml
```

Expected root element: AuthnRequest for the request, Response for the reply. The last command displays XML rather than the original Base64. A Redirect-bound message may require URL decoding and decompression first.

Do not paste a complete HTML sign-in page or the output of the developer tools Response tab as PowerShell code. It is not the SAML field and can produce parser errors. The script only decodes; it does not validate a cryptographic signature.

### 11.3 Capture the response (repeat during the rebuild)

Keep the Network recording active through completed authentication. Look for a POST to:

```text
https://keycloak.corp.barry-tech.com/realms/barrytech/broker/entra-id/endpoint
```

If a text filter misses the event, clear filters, use All, and inspect requests using the Keycloak domain and method. Chrome filter syntax such as method:POST and domain:keycloak.corp.barry-tech.com may help. Inspect **Payload → Form Data → SAMLResponse**. Decode it locally using the previous commands.

Check issuer, destination, audience, subject, claims, timestamps, signature presence, and InResponseTo where applicable. Compare the latter against the request ID. Presence of a signature is not proof of successful cryptographic verification; confirm Keycloak is configured to validate it.

**Actual outcome:** The provided AuthnRequest was decoded successfully. Attempts to capture/decode the SAMLResponse did not produce usable XML, and this portion was deliberately deferred. No actual response contents or cryptographic validation results are claimed here.

## 12. Safe reset procedure: Remove only SAML federation

**Do not delete the realm, PostgreSQL database, Docker volumes, Nginx, DNS records, root CA, Ubuntu VM, or Entra/AD employee account.** The goal is to repeat IAM-015B, not rebuild IAM-015A.

This procedure has not yet been executed.

### 12.1 Prepare

- Verify independent access to the Keycloak master administration console using the permanent local admin in a separate browser session.
- Record the current IdP alias, settings, mapper configuration, enterprise application identity, assignments and certificate details in a secure location.
- Ensure an appropriate secured backup of Keycloak configuration/database exists. Do not push backups to GitHub.
- Identify the specific disposable JIT-created test Keycloak user, and determine whether it has any other linked IdPs, clients, roles or local credentials.
- Confirm no other users or applications depend on the test federation.

### 12.2 Disable the integration before deleting

1. In Entra's Keycloak enterprise application, disable user sign-in or remove the dedicated test assignment.
2. In Keycloak's barrytech realm, disable the entra-id identity provider.
3. Revoke sessions for the intended test user; inspect any downstream application sessions if relevant.
4. Verify the master administrator still has access.

### 12.3 Remove Keycloak federation configuration

1. If preserving a pre-existing Keycloak user, remove only the entra-id identity link after verifying the user has a valid alternative authentication method. Do not unlink accounts blindly.
2. If the user was created solely for this disposable experiment and has no dependent usage, delete that local test user for a clean first-broker-login exercise. This deletes only the Keycloak user, not the Entra or AD account.
3. Open **barrytech → Identity providers → entra-id** and delete that provider.
4. Confirm the provider and its mappers are gone. Check whether any local users or links remain rather than assuming deletion deprovisions all accounts.
5. Verify the local admin and realm remain accessible.

### 12.4 Remove the Entra enterprise application

1. In Entra → Enterprise applications, open the dedicated **Keycloak** test app.
2. Verify its object ID matches the application used in this lab; do not delete a similarly named production app.
3. Delete the dedicated enterprise application/service principal through its properties if a full re-creation is desired.
4. Check for a corresponding app registration left behind and remove it only if you independently establish it belongs exclusively to this retired test integration and is not in use. Deleting a service principal and deleting an application registration are different operations.
5. Retain the dedicated security group and test directory user for reuse.

An alternative is to retain the enterprise application and remove/reconfigure only its SAML configuration, but full re-creation provides practice establishing trust from scratch.

### 12.5 Rebuild

- Use Sections 7–9 to recreate the enterprise application and provider.
- Obtain fresh metadata and validate the new signing certificate and configuration.
- Reassign the test group/user; enable sign-in and the Keycloak IdP.
- Verify the exact entity ID, ACS, issuer and endpoints match.
- Perform fresh JIT sign-in, claim mapping, repeat sign-in, negative assignment test and protocol inspection.
- If a fresh federation relationship produces a different external subject, handle the identity through a controlled linking process. Do not automatically merge identities solely because UPN/email matches.

## 13. Key takeaways for an IAM engineer

| Interview question | Answer |
|---|---|
| Why can an authenticated user still be denied access? | Authentication proves identity; authorization evaluates the right to access an application or resource. |
| What is the difference between ACS URL and Entity ID? | ACS is the response delivery endpoint; Entity ID is the logical SP identifier and expected audience. |
| How does Keycloak trust Entra? | It uses configured issuer metadata and trusted signing keys to verify SAML messages and their restrictions. |
| Why is a persistent NameID preferable to an email identifier? | Email/UPN can change; a stable federation subject reduces the risk of identity mismatches. |
| Is a claim necessarily a permission? | No. Application policy or role mapping decides how claims influence access. |
| Does SAML automatically deprovision users? | No. SAML SSO and JIT do not provide a complete lifecycle; separate provisioning and session management are required. |
| Is Base64 encryption? | No. It is a reversible representation of data. |
| Is TLS sufficient to establish SAML trust? | No. TLS protects transport; SAML signature and assertion validation establish message-level trust. |
| What does SAML RelayState do? | It carries transaction/navigation state associated with the SAML exchange. |
| Can Keycloak be both an IdP and an SP? | Yes, in different relationships. It is the SP toward Entra here and can act as IdP toward a downstream application. |

## 14. Next lessons

1. Rebuild the SAML integration independently using this runbook.
2. Complete the pending protocol inspection and negative-access tests.
3. Deploy Grafana and integrate it with Keycloak using OpenID Connect.
4. Study OAuth 2.0 authorization, OIDC ID/access/refresh tokens, claims, scopes and role mapping.
5. Compare direct Grafana-to-Entra integration with brokered authentication.
6. Extend the lab into provisioning (SCIM), lifecycle management, Conditional Access and application role governance.

## References

- [Microsoft — SAML single sign-on protocol](https://learn.microsoft.com/en-us/entra/identity-platform/single-sign-on-saml-protocol)
- [Microsoft — Configure SAML-based single sign-on](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/add-application-portal-setup-sso)
- [Microsoft — Customize SAML token claims](https://learn.microsoft.com/en-us/entra/identity-platform/saml-claims-customization)
- [Microsoft — SAML certificate signing options](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/certificate-signing-options)
- [Keycloak — Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Chrome DevTools — Network reference](https://developer.chrome.com/docs/devtools/network/reference/)
- [OWASP — SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html)

---

**Evidence boundary:** This runbook distinguishes configurations visible in screenshots, reported successful tests, intended rebuild settings, and pending checks. No reset or external configuration changes were performed when preparing this document.
