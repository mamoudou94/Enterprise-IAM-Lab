# Enterprise IAM architecture

This logical architecture represents the implemented lab components and validated integration paths. It intentionally omits live endpoints, credentials, and tenant-specific identifiers.

```mermaid
flowchart TB
  subgraph AD["On-premises identity"]
    DC1["DC01 · AD DS and DNS"]
    DC2["DC02 · AD DS and DNS"]
    UTIL["UTIL01 · Delegated administration"]
    SYNC["SYNC01 · Entra Connect Sync"]
    PC["PC-01 · Domain workstation"]
    DC1 <-->|AD replication| DC2
    UTIL -->|Scoped AD delegation| DC1
    DC1 --> SYNC
    PC -->|Domain identity| DC1
  end
  subgraph CLOUD["Microsoft cloud"]
    ENTRA["Microsoft Entra ID"]
    INTUNE["Microsoft Intune"]
    GOV["Identity Governance · PIM"]
    CA["Conditional Access · MFA"]
    AUTO["Azure Automation · Managed identity"]
    GRAPH["Microsoft Graph"]
    GOV --> ENTRA
    CA --> ENTRA
    AUTO -->|Managed identity authentication| ENTRA
    AUTO -->|User.Read.All| GRAPH
  end
  SYNC -->|Directory synchronization| ENTRA
  PC -->|Hybrid join| ENTRA
  PC -->|MDM enrollment| INTUNE
  INTUNE -->|Device compliance signals| ENTRA
  subgraph APPS["Enterprise applications"]
    KC["Keycloak · Identity broker"]
    GF["Self-hosted Grafana"]
    GFC["Grafana Cloud"]
  end
  ENTRA -->|SAML federation| KC
  KC -->|OIDC brokered SSO| GF
  ENTRA -->|Direct OIDC SSO| GF
  ENTRA -->|SAML SSO and role claims| GFC
  ENTRA -->|SCIM on-demand user provisioning| GFC
```

## Identity and authorization flows

| Flow | Implemented control |
|---|---|
| Workforce identity | AD identities synchronized to Microsoft Entra ID; hybrid device registration and Intune enrollment |
| Administrative access | Scoped AD delegation, Tier 0 logon restrictions, Entra RBAC and PIM |
| Governance | Access reviews, entitlement management and lifecycle workflows |
| Application authentication | Direct SAML/OIDC integrations and Keycloak identity brokering |
| Application authorization | Entra app-role mapping verified for direct Grafana OIDC and Grafana Cloud SAML |
| Account provisioning | SCIM on-demand user creation; independent of first SAML login |
| Non-human identity | Azure Automation system-assigned managed identity with Graph application permissions |

See the [portfolio index](../README.md) for the supporting implementation notes and validation boundaries.
