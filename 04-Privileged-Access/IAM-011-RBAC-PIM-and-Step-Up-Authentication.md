# IAM-011 — RBAC, Privileged Identity Management and Step-Up Authentication

**BarryTech Enterprise IAM Lab**  
**Date:** December 16, 2026  
**Prerequisite:** IAM-010 — Authentication Methods and Conditional Access

## 1. Objective

I implemented least-privilege administration with role-based access control (RBAC) and Privileged Identity Management (PIM). I used eligible role assignments to grant temporary administrative access instead of permanent active privileges.

## 2. Architecture

```mermaid
flowchart LR
    A["Dedicated admin account"] --> B["Role-assignable security group"]
    B --> C["Eligible Entra role"]
    C -->|"PIM activation"| D["Temporary administrative access"]
    D -->|"Expiration or deactivation"| C
```

## 3. Role assignments

**Configuration path:** Entra admin center > ID Governance > Privileged Identity Management > Microsoft Entra roles > Assignments > Add assignments.

| Role-assignable group | Entra role | Scope | Assignment |
|---|---|---|---|
| SG-RBAC-Helpdesk-Admins | Helpdesk Administrator | Directory | Permanent eligible |
| SG-RBAC-User-Admins | User Administrator | Directory | Permanent eligible |

My account allocation design uses adm.djogo.barry for Helpdesk Administrator and adm.Alpha.Barry for User Administrator. Routine privileged accounts are targeted separately through SG-IAM-Privileged-Accounts.

## 4. PIM role settings

**Configuration path:** PIM > Microsoft Entra roles > Roles > Select role > Role settings > Edit.

I designed two activation models: self-service elevation for Helpdesk and approval-based elevation for User Administration.

### Activation

| Setting | Helpdesk Administrator | User Administrator |
|---|---|---|
| Maximum activation duration | 4 hours | 2 hours |
| Authentication requirement | MFA | MFA |
| Require justification | Yes | Yes |
| Require ticket information | Yes | Yes |
| Require approval | No | Yes |
| Approvers | Not required | Designated reviewers |
| Notifications | Enabled | Enabled |

### User Administrator assignment settings

| Setting | Configuration |
|---|---|
| Allow permanent eligible assignment | Yes |
| Allow permanent active assignment | No |
| Expire active assignments after | 15 days |
| Require MFA on active assignment | Yes |
| Require justification on active assignment | Yes |

The 15-day expiration applies to direct active assignments, not the two-hour PIM activation duration.

## 5. Step-up authentication

I created a dedicated Conditional Access authentication context to require fresh authentication during PIM activation.

**Configuration path:** Entra ID > Conditional Access > Authentication contexts > New authentication context.

| Setting | Configuration |
|---|---|
| Name | AC-Privileged-Role-Activation |
| Publish to apps | Enabled |

**Configuration path:** Entra ID > Conditional Access > Policies > New policy.

| Setting | Configuration |
|---|---|
| Name | CA-006-PIM-Require-Reauthentication |
| Include | SG-IAM-Privileged-Accounts |
| Exclude | SG-IAM-Emergency-Access |
| Target resources | Authentication context |
| Context | AC-Privileged-Role-Activation |
| Grant | Require multifactor authentication |
| Session | Sign-in frequency — Every time |
| State | On |

The policy must be associated with each PIM role under **Role settings > Activation > On activation, require > Microsoft Entra Conditional Access authentication context**, selecting AC-Privileged-Role-Activation.

## 6. Validation

**Configuration path:** PIM > My roles > Microsoft Entra roles > Eligible assignments.

I tested both PIM activation workflows. Helpdesk uses self-service activation; User Administrator requires approval through **PIM > Approve requests**.

The expected permission boundaries are:

| Operation | Helpdesk Administrator | User Administrator |
|---|---|---|
| Reset password of nonprivileged cloud-only user | Allowed | Allowed |
| Create a user | Denied | Allowed |
| Assign Global Administrator | Denied | Denied |
| Modify Conditional Access | Denied | Denied |

## 7. Troubleshooting

**Problem:** I could activate both roles without receiving a new MFA challenge.

**Action:** I created the authentication context and enabled a Conditional Access policy with an Every time sign-in frequency. The retest did not produce an additional MFA prompt, so I could not confirm fresh authentication or the role-to-context association.

## 8. Final result

I implemented group-based eligible role assignments and successfully tested both PIM role activation workflows. Fresh authentication during elevation was not validated.

## References

- [Microsoft Learn — Role-assignable groups](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/groups-concept)
- [Microsoft Learn — PIM role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings)
- [Microsoft Learn — Activate Microsoft Entra roles](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-activate-role)
