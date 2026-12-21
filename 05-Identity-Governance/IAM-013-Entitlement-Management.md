# IAM-013 — Entitlement Management

**BarryTech Enterprise IAM Lab**  
**Date:** December 19, 2026  
**Prerequisite:** IAM-012 — Access Reviews  
**Status:** Implemented and tested; one package assignment visible in Entra

## 1. Objective

I implemented Microsoft Entra Entitlement Management to govern temporary Finance access through a reusable access package. The objective is to centralize access requests, approval requirements, resource assignment and lifecycle management instead of relying on individual manual group additions.

## 2. Design and IAM concepts

| Component | Purpose |
|---|---|
| Catalog | Organizes resources and access packages within a business area |
| Resource role | Defines the access granted to a resource, such as group membership |
| Access package | Bundles resource roles into a requestable entitlement |
| Assignment policy | Defines eligible requesters, approval requirements and assignment lifecycle |
| My Access | Provides the requester and approver experience |
| Access reviews | Periodically certify whether existing assignments should continue |

```mermaid
flowchart TD
    A["CAT-Finance"] --> B["AP-Finance-Temporary-Access"]
    B --> C["Resource role: group membership"]
    B --> D["Assignment policy"]
    E["Employee requests access in My Access"] --> D
    D --> F{"Approval if required"}
    F -->|Approved| G["Package assignment and resource provisioning"]
    F -->|Denied| H["No new access granted"]
    G --> I["Expiration, removal or access certification"]
```

The diagram represents the entitlement management workflow. The specific approval and expiration settings of this package must be checked in its policy.

## 3. Catalog and access package configuration

**Administrative path:** Microsoft Entra admin center > ID Governance > Entitlement management.

### 3.1 Catalog

I created the Finance catalog to organize departmental resources.

| Setting | Configuration |
|---|---|
| Catalog name | CAT-Finance |
| Business area | Finance |
| Resource type | Groups and Teams |

**Portal path:** Entitlement management > Catalogs > CAT-Finance > Resources.

### 3.2 Access package

I created and tested the Finance temporary access package.

| Setting | Verified configuration |
|---|---|
| Name | AP-Finance-Temporary-Access |
| Catalog | CAT-Finance |
| Created on | December 19, 2026 |
| Hidden | No |
| Groups and Teams resource roles | 1 |
| Application resource roles | 0 |
| SharePoint resource roles | 0 |
| Microsoft Entra role resource roles | 0 |
| Enabled policies | 1 |
| Disabled policies | 0 |
| Assignments | 1 |
| Pending requests | 0 |

The package is visible in My Access to users who meet the relevant visibility and eligibility conditions. The Overview screenshot confirms the catalog, package, policy count and assignment count; the precise resource group, policy name, eligible population, approver, assignment duration and review settings are not shown.

### 3.3 Configuration workflow for reference

1. Navigate to **Entitlement management > Catalogs** and create or open CAT-Finance.
2. Under **Resources**, add the intended cloud-managed Finance access group.
3. Navigate to **Access packages > New access package** and select CAT-Finance.
4. Enter the access package name and description.
5. Add the appropriate group resource role, typically Member.
6. Configure the assignment policy: requester scope, business justification, approval routing (if required), assignment duration, extension and review settings.
7. Review the configuration and create the package.

For temporary access, use a resource with an appropriate source of authority and a finite assignment lifetime. Avoid including privileged groups or unrelated resources without an explicit business requirement.

## 4. Request, approval and provisioning workflow

### 4.1 Requester

**Portal:** [My Access](https://myaccess.microsoft.com) > Access packages.

1. Sign in as a test employee in the policy's eligible population.
2. Find AP-Finance-Temporary-Access and select Request.
3. Provide the requested information and business justification, if configured.
4. Submit the request and track its state in Request history.

### 4.2 Approver

**Portal:** My Access > Approvals.

If the assignment policy requires approval, the designated approver reviews the request, checks the employee's business need and approves or denies it. An approved request proceeds to resource provisioning. A denied request does not create a new assignment.

### 4.3 Administrator

**Portal:** Entra admin center > ID Governance > Entitlement management > Access packages > AP-Finance-Temporary-Access.

| View | What to verify |
|---|---|
| Overview | Package, catalog, policy and activity counts |
| Resource roles | Exact group and access role granted |
| Policies | Requester scope, approval and lifecycle controls |
| Requests | Request history and provisioning status |
| Assignments | Assigned identity, assignment status and expiration |
| Access reviews | Review settings and certification history, if configured |
| Separation of Duties | Incompatible access packages or group memberships, if configured |

Validate the resource itself after assignment: open the specific group in Entra and confirm the expected membership. The access package assignment is not, by itself, proof of successful access to every downstream application.

## 5. Validation and evidence

I completed the initial entitlement management test. The package overview confirms one assignment and no pending requests.

| Test | Result |
|---|---|
| CAT-Finance created | Verified |
| AP-Finance-Temporary-Access created | Verified |
| Group resource role configured | Verified — one group/Teams resource role |
| Assignment policy enabled | Verified — one enabled policy |
| Package tested | Confirmed by lab owner |
| Package assignment recorded | Verified — one assignment |
| Request/approval history and exact assigned user | Not captured in the supplied overview |
| Automatic expiration and resource removal | Not independently verified |
| Rejected request and separation-of-duties test | Not independently verified |

**Evidence:** Microsoft Entra access package Overview, provided December 19, 2026. Tenant-specific object IDs and account identifiers are intentionally omitted from this portfolio document.

## 6. Expiration and remediation

A temporary access package should have an appropriate expiration policy, and the administrator should validate the removal of the assignment and package-managed resource access when that period ends.

For an expiration/removal test:

1. Check the assignment's expiration in **Assignments**.
2. Allow the test assignment to expire or remove the assignment as an authorized administrator.
3. Verify assignment status and confirm the expected Finance group membership is removed.
4. Check whether independent direct membership or another access package provides the same access.

An access review can complement expiration by periodically validating continued business need. As established in IAM-012, review decisions and their enforcement must be distinguished.

## 7. Final result

I implemented and tested a Finance entitlement management package in Microsoft Entra ID Governance. The package contains one group resource role, one enabled policy and one recorded assignment. This demonstrates a centralized entitlement model for managing departmental access.

The exact policy settings and granular positive/negative test outcomes should be recorded from the Policies, Resource roles, Requests and Assignments views before claiming specific approval, expiry or separation-of-duties scenarios as verified.

**Next:** IAM-014 — Lifecycle Workflows (Joiner, Mover, Leaver).

## References

- [Microsoft Learn — Create an access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-create)
- [Microsoft Learn — Request an access package](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-request-access)
- [Microsoft Learn — Configure approval settings](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-access-package-approval-policy)
