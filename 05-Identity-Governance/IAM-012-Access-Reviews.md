# IAM-012 — Access Reviews

**BarryTech Enterprise IAM Lab**  
**Date:** December 18, 2026  
**Prerequisite:** IAM-010 — Authentication Methods and Conditional Access

## 1. Objective

I implemented recurring access reviews in Microsoft Entra ID Governance to periodically validate departmental and privileged access and remove access that employees no longer require.

## 2. Review design

I used SG-DEPT-Finance to simulate a departmental access certification. The reviewer determines whether each employee has a legitimate business need for continued group membership.

```mermaid
flowchart LR
    A["Finance security group"] --> B["Recurring access review"]
    B --> C["Designated reviewer"]
    C --> D["Approve — retain access"]
    C --> E["Deny — remove access when results are applied"]
```

## 3. Access review configuration

**Configuration path:** Entra admin center > ID Governance > Access reviews > New access review.

| Setting | Configuration |
|---|---|
| Name | AR-001-Finance-Group-Membership |
| Review type | Teams + Groups |
| Resource | SG-DEPT-Finance |
| Scope | All users |
| Reviewers | Selected users |
| Designated reviewer | adm.mamoudou.barry |
| Start date | December 18, 2026 |
| Duration | 1 day |
| Recurrence | Weekly |
| End date | No end date |
| Description | Access review for finance |

I used a short weekly review cycle for the lab. Each review instance evaluates the membership present when it starts.

## 4. Review and remediation workflow

**Reviewer portal:** [My Access](https://myaccess.microsoft.com) > Access reviews > AR-001-Finance-Group-Membership.

I reviewed the Finance group as the designated reviewer and approved or denied continued access based on business need rather than relying solely on system recommendations.

**Remediation path:** Entra admin center > ID Governance > Access reviews > AR-001-Finance-Group-Membership > Current > Results.

For manual remediation, the recommended review settings are **Auto apply results to resource = No** and **If reviewers don't respond = No change**. Once the reviewer completes the decisions, the administrator can finish the current review and apply the results from Review history. Applying a denial removes the direct membership of the denied user from the cloud-managed, assigned-membership group.

## 5. Troubleshooting

**Problem:** The initial review displayed No access to review.

**Resolution:** I recreated the review after confirming the Finance group contained the three test users. The new review included all three members.

## 6. Privileged group access review

I extended recurring access reviews to the role-assignable groups used for PIM. Reviewing membership ensures that only administrators with an ongoing business need retain eligibility for privileged roles.

**Configuration path:** Entra admin center > ID Governance > Access reviews > New access review.

| Setting | Review design |
|---|---|
| Name | AR-002-Privileged-Group-Membership |
| Review type | Teams + Groups |
| Resources | SG-RBAC-Helpdesk-Admins, SG-RBAC-User-Admins |
| Scope | All users |
| Reviewers | Selected independent administrator |
| Duration | 1 day |
| Recurrence | Monthly |
| End date | Never |
| Auto apply results | No |
| If reviewers don't respond | No change |
| Justification required | Yes |

I used the same My Access review workflow to validate continued membership in the privileged groups. Reviewing these groups complements PIM role activation by controlling who remains eligible for administrative privileges.

## 7. Final result

I implemented recurring departmental and privileged group access reviews. I completed the Finance review with two approvals and one denial, and completed the privileged group review. Applying the results is the separate step that enforces any membership changes.

## References

- [Microsoft Learn — Create an access review of groups and applications](https://learn.microsoft.com/en-us/entra/id-governance/create-access-review)
- [Microsoft Learn — Review access to groups and applications](https://learn.microsoft.com/en-us/entra/id-governance/perform-access-review)
- [Microsoft Learn — Complete an access review](https://learn.microsoft.com/en-us/entra/id-governance/complete-access-review)
