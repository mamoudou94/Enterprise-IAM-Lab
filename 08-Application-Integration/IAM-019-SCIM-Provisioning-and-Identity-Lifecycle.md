# IAM-019 — SCIM Provisioning and Identity Lifecycle Management

**BarryTech Enterprise IAM Lab**  
**Date:** December 27–28, 2026  
**Outcome:** Successfully established SCIM connectivity and provisioned Entra users into Grafana Cloud before their first sign-in. Diagnosed why scheduled provisioning had not started.

## 1. Objective

Integrate Microsoft Entra ID with Grafana Cloud using SCIM to automate application account provisioning and prepare for ongoing user, group and access lifecycle management. Understand how SCIM complements the SAML federation and application role mapping implemented in IAM-018.

## 2. Architecture

```mermaid
flowchart LR
    U[Employee] -->|Sign in| G[Grafana Cloud]
    G <-->|SAML SSO| E[Microsoft Entra ID]
    E -->|SCIM over HTTPS| G
    E --- R[Users, groups and app roles]
```

| Component | Responsibility |
|---|---|
| Microsoft Entra ID | Identity provider and SCIM provisioning client |
| Grafana Cloud | SAML service provider and SCIM service provider (target application) |
| Grafana-SAML enterprise application | SSO configuration, application assignments and provisioning configuration |
| Grafana service account | Authenticates and authorizes Entra's provisioning API requests |

The Grafana Cloud stack used in this lab is `dashingdune570.grafana.net`. SAML SSO and application role mapping are already configured. No changes to the self-hosted Grafana, Docker or Nginx environment are required.

## 3. Core IAM concepts

### 3.1 What is SCIM?

System for Cross-domain Identity Management (SCIM) is an open standard for exchanging and managing identity information across systems using HTTP APIs and JSON.

SCIM allows an identity provider to create, update and deprovision accounts in a target application without requiring the user to sign in first. It can also synchronize groups and memberships when the target supports them.

| Technology | Purpose |
|---|---|
| SAML 2.0 | Federated authentication and SSO using XML assertions |
| OAuth 2.0 | Authorization framework for access to protected resources |
| OpenID Connect | Authentication layer built on OAuth 2.0 |
| SCIM 2.0 | Provisioning and lifecycle management of users and groups |

SCIM is independent of the SSO protocol. An application can support SAML or OIDC without supporting SCIM. Grafana's documented SCIM integration uses SAML for sign-in and identity correlation. This is a Grafana requirement, not a general SCIM requirement.

### 3.2 Just-in-time (JIT) vs SCIM provisioning

| JIT provisioning | SCIM provisioning |
|---|---|
| The application creates the account during the first successful sign-in. | The provisioning service can create the account before the user's first sign-in. |
| Typically updates identity data when the user signs in. | Updates identity data through independent API requests. |
| Does not by itself manage offboarding. | Supports automated deprovisioning when configured and supported. |

SSO answers **who is signing in?** Application authorization answers **what can this person do?** SCIM answers **which accounts and memberships should exist?**

### 3.3 SCIM resources and operations

RFC 7643 defines the identity schemas; RFC 7644 defines the HTTP protocol.

| Request (relative to SCIM base URL) | Purpose |
|---|---|
| `GET /Users` | Find or list users; filters can locate specific accounts |
| `POST /Users` | Create a user |
| `PATCH /Users/{id}` | Apply partial updates, such as deactivation |
| `PUT /Users/{id}` | Replace a user resource |
| `DELETE /Users/{id}` | Delete a user resource |
| `/Groups` | Manage groups and their memberships |

Support for individual operations and attributes depends on the application.

Example SCIM user resource (illustrative, not a captured request):

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "userName": "employee@example.com",
  "externalId": "11111111-2222-3333-4444-555555555555",
  "displayName": "Example Employee",
  "active": true
}
```

- `id`: Identifier issued by the target SCIM service.
- `externalId`: Identifier supplied by the provisioning client; in this lab, the Entra user object ID.
- `userName`: The application's login identifier, which can change.
- `active`: Indicates whether the account is enabled.

## 4. Configure identity correlation between SAML and SCIM

The same Entra identity must be recognized when provisioned through SCIM and when authenticated through SAML. Otherwise, the application may not associate the login with the provisioned account.

In the **Grafana-SAML** enterprise application, navigate to **Single sign-on > Attributes & Claims**. The claim configured in IAM-018 is:

| Setting | Value |
|---|---|
| Name | `userUID` |
| Namespace | Blank |
| Source | Attribute |
| Source attribute | `user.objectid` |

In Grafana, navigate to **Administration > Authentication > SAML > User mapping** and set **External UID attribute** to `userUID`.

The SCIM mapping is `objectId` to `externalId`.

```mermaid
flowchart LR
    E[Entra user object ID] -->|SAML claim userUID| S[Grafana external UID]
    E -->|SCIM externalId| P[Provisioned Grafana identity]
    S ---|Same identifier| P
```

The SAML NameID identifies the assertion's subject; the external UID mapping explicitly correlates the SAML identity with the SCIM-provisioned account. Using a stable object ID avoids relying solely on a changeable email address or UPN.

## 5. Configure SCIM in Grafana Cloud

### 5.1 Enable provisioning

Go to **Administration > Authentication > SCIM**.

| Setting | Configuration |
|---|---|
| Enable User Sync | On |
| Enable Group Sync | On when provisioning groups as Grafana teams |
| Reject Non-Provisioned Users | Enable after validating provisioning, if access must be restricted to SCIM-provisioned users |

Group Sync cannot be enabled alongside Grafana's SAML Team Sync. Retain a separate Grafana Cloud administrator account to manage the configuration.

Copy the **Tenant URL** displayed in Grafana's SCIM configuration. The lab endpoint is:

```text
https://dashingdune570.grafana.net/apis/scim.grafana.app/v0alpha1/namespaces/stacks-1980398
```

The endpoint is generated by Grafana for the stack; it is not the SAML metadata or login URL.

### 5.2 Create a service account and token

Go to **Administration > Users and access > Service accounts**.

1. Create a service account named `SCIM-Provisioning`.
2. Select **No basic role**.
3. Assign the following fixed roles:

   | Role | Purpose |
   |---|---|
   | User administration: Writer (organizational) | Manage provisioned users |
   | Teams: Writer | Manage teams and memberships |

4. Generate a service account token and store it securely.

Entra uses this token as a bearer credential when calling Grafana. It identifies the provisioning service, not the employee. Grant only the permissions needed by SCIM.

## 6. Configure provisioning in Microsoft Entra ID

Go to **Microsoft Entra ID > Enterprise applications > Grafana-SAML > Provisioning**.

Create the provisioning configuration:

| Setting | Value |
|---|---|
| Authentication method | Bearer authentication |
| Tenant URL | SCIM Tenant URL copied from Grafana |
| Secret token | Grafana service account token |

Select **Test connection**, then **Create** after the test succeeds.

### Troubleshooting: HTTP 403 Forbidden

The initial connection test failed with a message that the service account could not list the `Users` resource because of insufficient permissions.

This indicated that Grafana had recognized the service account but denied the requested operation. The required **User administration: Writer (organizational)** role is distinct from the **Organizations: Writer** role shown during troubleshooting. Verify the precise required role and retest the connection.

The provisioning configuration was subsequently created successfully.

## 7. Configure attribute mappings and provisioning scope

### 7.1 User mappings

Go to **Provisioning > Attribute mapping > Users**.

The essential mappings for the lab are:

| Source (Entra ID) | Target (SCIM) | Mapping type |
|---|---|---|
| `userPrincipalName` | `userName` | Direct; matching precedence 1 |
| `objectId` | `externalId` | Direct |
| `displayName` | `displayName` | Direct |
| `mail` | `emails[type eq "work"].value` | Direct |
| Soft-delete expression | `active` | Expression |

The default Entra expression for the account's active state is:

```text
Switch([IsSoftDeleted], , "False", "True", "True", "False")
```

Use the mappings required by Grafana; generic SCIM templates may include other attributes not necessary for the integration.

**Matching precedence** determines the order in which Entra searches for an existing target account before creating one. Matching by `userName` during provisioning is distinct from linking the account to SAML through `externalId`.

### 7.2 Provisioning scope and groups

Set the scope to **Sync only assigned users and groups** and assign the intended access groups to the enterprise application.

| Entra group | Assigned application role |
|---|---|
| SG-APP-Grafana-Admins | Grafana Admin |
| SG-APP-Grafana-Editors | Grafana Editor |
| SG-APP-Grafana-Viewers | Grafana Viewer |

Verify that unrelated groups are not assigned unless access is intended. Only direct user members of assigned groups are provisioned through group assignment; nested group membership is not expanded by Entra provisioning.

For group synchronization, enable group provisioning and verify that the target mappings include the group name, external ID and members. Grafana converts provisioned groups into teams.

**Important:** SCIM team membership is not the same as Grafana organization role assignment. In this lab, Admin, Editor and Viewer are mapped from SAML role claims during sign-in.

## 8. Test on-demand and automatic provisioning

### 8.1 On-demand provisioning

In Entra, select **Provision on demand**, choose an assigned test user and run provisioning.

In Grafana Cloud, go to **Administration > Users and access > Users**.

The lab successfully provisioned two test users. Grafana displayed:

- **Provisioned:** Provisioned
- **Origin:** SAML
- **Last active:** Never
- **Role:** Viewer before first sign-in

This confirms that the accounts were created independently of the SAML login process. The application role can be synchronized from the configured SAML role claims when the user signs in.

### 8.2 Start automatic provisioning

On-demand provisioning is a manual operation and does not start the scheduled provisioning job.

During the lab, users had not automatically synchronized since the previous day. The Entra provisioning overview showed:

- Current cycle: **Initial sync paused**
- Last cycle start time: **Not started**
- Last cycle completed time: **Never**
- Provisioning interval: **40 minutes**

The corrective action is to select **Start provisioning** in the provisioning overview, allow the initial cycle to complete, then verify subsequent incremental cycles in **Provisioning logs**. Initial synchronization can take longer than the normal interval.

Successful on-demand provisioning proves the provisioning path works for the selected users; it does not prove that the scheduled job is running.

## 9. Identity lifecycle: Joiner, Mover and Leaver

| Event | Entra action | Expected application result |
|---|---|---|
| Joiner | Add the employee to the assigned Viewer group. | SCIM creates the account; SAML permits sign-in and maps the role. |
| Mover | Change the employee's membership from Viewer to Editor. | SCIM updates applicable team memberships; SAML maps the new role at sign-in. |
| Leaver | Remove all application assignments for the employee. | Entra deprovisions the out-of-scope account according to the configured mappings and target behavior. |

For lifecycle validation, use a nonprivileged test identity and inspect provisioning logs, the Grafana user and team lists, and a fresh SAML sign-in. Account deactivation (for example, setting `active` to `false`) is distinct from permanent deletion. Existing application sessions may require separate revocation.

**Lab result:** SCIM connectivity and on-demand user creation were confirmed. Completion of the automatic synchronization cycle, group membership synchronization and end-to-end mover/leaver behavior were not independently confirmed.

## 10. Key takeaways

- SSO and provisioning are separate controls that work together.
- SCIM enables identity lifecycle management without waiting for user sign-in.
- A stable external identifier correlates provisioned and authenticated identities.
- App assignments determine provisioning scope; application roles determine privileges.
- Least-privilege API credentials and provisioning logs are essential for reliable operations.
- On-demand provisioning and scheduled provisioning are distinct execution modes.

## References

- [Grafana — Configure SCIM provisioning](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-scim-provisioning/)
- [Grafana — Configure SCIM with Microsoft Entra ID](https://grafana.com/docs/grafana/latest/setup-grafana/configure-access/configure-scim-provisioning/configure-scim-with-entraid/)
- [Microsoft — How application provisioning works](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/how-provisioning-works)
- [Microsoft — On-demand provisioning](https://learn.microsoft.com/en-us/entra/identity/app-provisioning/provision-on-demand)
- [RFC 7643 — SCIM Core Schema](https://www.rfc-editor.org/rfc/rfc7643)
- [RFC 7644 — SCIM Protocol](https://www.rfc-editor.org/rfc/rfc7644)
