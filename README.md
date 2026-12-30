# Enterprise IAM Engineering Lab

**BarryTech Academy · Hybrid Identity & Access Management**

I designed and implemented an enterprise-style identity environment that connects on-premises Active Directory with Microsoft Entra ID, device trust, privileged access, identity governance, enterprise applications and workload identities. This repository documents the implementation, design decisions, validation and troubleshooting from my personal lab.

## Architecture

[View the enterprise IAM architecture and identity flows](Architecture/README.md).

## Engineering portfolio

| Domain | Implementation | Technical documentation |
|---|---|---|
| Active Directory | Windows Server AD DS, DNS, replication, scoped helpdesk delegation and Tier 0 logon separation | [IAM-003](01-Active-Directory/IAM-003-DC02-Preparation.md) · [IAM-004](01-Active-Directory/IAM-004-DC02-Promotion.md) · [IAM-005](01-Active-Directory/IAM-005-Delegated-Administration-and-UTIL01.md) · [IAM-006](01-Active-Directory/IAM-006-Tier0-Privileged-Access-Separation.md) |
| Hybrid identity & endpoint trust | Microsoft Entra Connect, hybrid device join, forest SCP and automatic Intune enrollment | [IAM-009](02-Hybrid-Identity/IAM-009-Hybrid-Join-and-Intune-Enrollment.md) |
| Authentication | Authentication methods, MFA, FIDO2/passkeys and Conditional Access | [IAM-010](03-Authentication/IAM-010-Authentication-and-Conditional-Access.md) |
| Privileged access | Group-based RBAC, eligible admin roles and PIM activation/approval workflows | [IAM-011](04-Privileged-Access/IAM-011-RBAC-PIM-and-Step-Up-Authentication.md) |
| Identity governance | Departmental and privileged access reviews, access packages and joiner/mover/leaver workflows | [IAM-012](05-Identity-Governance/IAM-012-Access-Reviews.md) · [IAM-013](05-Identity-Governance/IAM-013-Entitlement-Management.md) · [IAM-014](05-Identity-Governance/IAM-014-Lifecycle-Workflows.md) |
| Application integration | Keycloak deployment; SAML and OIDC federation; Grafana role mapping; SCIM user provisioning; Azure Automation managed identity | [IAM-015A](06-Application-Integration/IAM-015A-Keycloak-Infrastructure-Deployment.md) · [IAM-015B](06-Application-Integration/IAM-015B-SAML-Federation-Entra-ID-Keycloak.md) · [IAM-016](06-Application-Integration/IAM-016-Grafana-Entra-ID-OIDC.md) · [IAM-017](06-Application-Integration/IAM-017-Grafana-Keycloak-OIDC-Brokered-Federation.md) · [IAM-018](06-Application-Integration/IAM-018-Grafana-Cloud-Entra-ID-SAML.md) · [IAM-019](06-Application-Integration/IAM-019-SCIM-Provisioning-and-Identity-Lifecycle.md) · [IAM-020](06-Application-Integration/IAM-020-Azure-Automation-Managed-Identity.md) |

## Validated outcomes

- **Directory services:** Promoted a second domain controller across Hyper-V and Proxmox; verified replication, DNS, SYSVOL and NETLOGON.
- **Least privilege:** Delegated HR password resets while denying Finance resets; applied Tier 0 logon restrictions to lower-tier systems and protected the synchronization server.
- **Hybrid device identity:** Joined a domain workstation to Microsoft Entra ID in hybrid mode and enrolled it into Intune.
- **Authentication and privileged access:** Configured authentication methods and Conditional Access; tested eligible Helpdesk and User Administrator PIM activation workflows.
- **Governance:** Completed Finance and privileged-group access reviews, validated an access-package assignment, and tested joiner, mover and leaver workflows, including hybrid account operations.
- **SSO and federation:** Validated Entra-to-Keycloak SAML sign-in, direct Grafana OIDC sign-in with Admin and Viewer roles, brokered Keycloak OIDC sign-in, and Grafana Cloud SAML sign-in with Admin and Viewer roles.
- **Provisioning:** Established SCIM connectivity and created two Grafana Cloud accounts before their first sign-in through on-demand provisioning.
- **Workload identity:** Validated secretless Microsoft Graph authentication and user retrieval from a PowerShell 7.4 Azure Automation runbook using a system-assigned managed identity.

## Technology stack

Windows Server · AD DS · DNS · Group Policy · Hyper-V · Proxmox · Microsoft Entra ID · Entra Connect · Microsoft Intune · Entra ID Governance · PIM · Ubuntu · Docker · PostgreSQL · Nginx · Keycloak · Grafana · SAML 2.0 · OAuth 2.0 · OpenID Connect · SCIM · Azure Automation · Microsoft Graph · PowerShell

## Documentation and validation

This is a personal engineering lab, not a production deployment. Each technical document distinguishes implemented configuration, observed results and recommended security settings. No unverified workflow is presented as a completed outcome. Credentials, live tokens, and private keys must never be committed; example identifiers are used where practical.

**Author:** Mamoudou Barry — BarryTech Academy
