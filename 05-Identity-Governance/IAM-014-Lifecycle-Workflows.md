# IAM-014 — Lifecycle Workflows (Joiner, Mover, Leaver)

**BarryTech Enterprise IAM Lab**  
**Date:** December 20, 2026  
**Prerequisite:** IAM-013 — Entitlement Management  
**Status:** Implemented and successfully tested

## 1. Objective

I implemented Microsoft Entra Lifecycle Workflows to automate identity lifecycle events in a hybrid Active Directory and Microsoft Entra ID environment. The design assigns appropriate access during onboarding, adjusts departmental permissions when an employee changes roles, and revokes access during offboarding.

## 2. Architecture and IAM concepts

| Component | Responsibility |
|---|---|
| Active Directory Domain Services | Authoritative source for synchronized employee identities |
| Microsoft Entra Connect Sync | Synchronizes identities and attributes from AD DS to Entra ID |
| Microsoft Entra Lifecycle Workflows | Evaluates lifecycle triggers and orchestrates automated tasks |
| Microsoft Entra Provisioning Agent | Performs supported lifecycle account operations in on-premises AD |
| Cloud-managed departmental groups | Provide group-based access to authorized resources |
| Group Managed Service Account (gMSA) | Provides the provisioning agent's managed AD service identity |

```mermaid
flowchart TD
    A["On-premises AD DS — corp.barry-tech.com"] --> B["Entra Connect Sync — SYNC01"]
    B --> C["Microsoft Entra ID"]
    C --> D["Lifecycle Workflows"]
    D --> E["Joiner: assign Finance access"]
    D --> F["Mover: remove Finance / assign Sales access"]
    D --> G["Leaver: revoke access"]
    G --> H["Provisioning Agent — SYNC01"]
    H --> I["Disable synchronized AD test account"]
    I --> B
```

Each workflow has a trigger (when), a scope (who), and tasks (what). The workflows use different triggers to model realistic employee lifecycle events.

## 3. Joiner — LCW-001-Joiner

**Configuration path:** Entra admin center > ID Governance > Lifecycle Workflows > Workflows > Create workflow.

| Setting | Configuration |
|---|---|
| Name | LCW-001-Joiner |
| Template | Onboard new hire employee |
| Category | Joiner |
| Trigger type | Time based attribute |
| Scope | department equals Finance |
| Task | Add user to groups |
| Target | SG-DEPT-Finance |
| Automatic scheduling | Enabled |

The account creation date was proposed for the initial lab to avoid requiring a separate hire-date attribute. The review screenshot displayed employeeHireDate; the final saved event attribute was not independently captured. Verify the current trigger in the workflow's settings before reproducing scheduled behavior.

### Implementation and validation

1. Created the onboarding workflow and scoped it to Finance.
2. Configured group membership assignment to SG-DEPT-Finance.
3. Used a synchronized employee without the target membership.
4. Executed the workflow on demand and confirmed successful access assignment.

**Result:** PASS — on-demand onboarding and group assignment confirmed. The overall lifecycle tests were subsequently reported successful; separate scheduled-run evidence was not supplied.

## 4. Mover — LCW-002-Mover

**Business scenario:** An employee transfers from Finance to Sales. The employee should no longer retain Finance access solely because of their previous department.

| Setting | Configuration |
|---|---|
| Name | LCW-002-Mover |
| Template | Employee job profile change |
| Category | Mover |
| Trigger type | Attribute changes |
| Trigger attribute | department |
| Scope | department equals Sales |
| Task 1 | Remove user from selected groups (SG-DEPT-Finance) |
| Task 2 | Add user to groups (SG-DEPT-Sales) |
| Automatic scheduling | Enabled |

### Implementation and validation

1. Configured the attribute-change trigger and Sales scope.
2. Configured the specific Finance group removal and Sales group assignment.
3. Changed the test employee's department in on-premises AD and synchronized the update to Entra.
4. Validated the employee transition.

The workflow does not indiscriminately remove every access package assignment, which could revoke entitlements unrelated to the department change.

| Membership | Before | After |
|---|---|---|
| SG-DEPT-Finance | Member | Removed |
| SG-DEPT-Sales | Not a member | Member |

**Result:** PASS — mover automation reported successfully tested. The exact run history and timestamp were not provided.

## 5. Hybrid account operations — Microsoft Entra Provisioning Agent

The provisioning agent extends Lifecycle Workflows to supported account operations in AD DS. Entra Connect Sync remains responsible for synchronizing identity changes to Entra ID. The two components coexist; no Cloud Sync migration is necessary.

### Configuration

| Setting | Configuration |
|---|---|
| Server | SYNC01 |
| Security boundary | Tier 0 |
| Active Directory domain | corp.barry-tech.com |
| Service identity | provAgentgMSA$ |
| Intended extension configuration | HR-driven provisioning / Microsoft Entra Connect Sync |
| Agent installation and configuration | Successful |

**Administrative path:** Entra admin center > Entra Connect > Cloud Sync > Agents > Download on-premises agent.

1. Downloaded and installed the provisioner on SYNC01.
2. Registered it with Microsoft Entra ID using an authorized administrator.
3. Configured a gMSA and connected the on-premises AD domain.
4. Confirmed that the installation and configuration completed successfully.

For supported hybrid account operations, the provisioning agent must have the appropriate AD permissions, and Lifecycle Workflow tasks must explicitly permit on-premises operations. The service identity is privileged and must remain inside the Tier 0 trust boundary.

## 6. Leaver — LCW-003-Leaver

**Business scenario:** An authorized offboarding event triggers the removal of employee access and disables the test employee's synchronized AD account.

| Setting | Configuration |
|---|---|
| Name | LCW-003-Leaver |
| Template | Offboard an employee |
| Category | Leaver |
| Trigger type | Group membership change |
| Event | Added to group |
| Scope | SG-LCW-Offboarding |
| Trigger group type | Assigned security group |
| Disable User Account | Enabled |
| Disable on-premises account | Enabled |
| Automatic scheduling | Enabled at workflow overview |

### Offboarding process

1. Add an authorized, dedicated test employee to SG-LCW-Offboarding.
2. Execute the workflow on demand or allow its configured schedule to evaluate the trigger.
3. The provisioning agent disables the synchronized account in AD DS.
4. Entra Connect Sync propagates the updated account state.
5. Configured cloud access-removal tasks revoke the applicable departmental memberships.
6. Verify the workflow execution history and resulting account state.

The design retains the account rather than deleting it. The proposed access-removal tasks included selected Finance/Sales groups, access package assignment removal and session revocation where available. The final individual task list and each task's result were not captured separately; do not assume these additional actions were all enabled solely from the overall successful test.

**Result:** PASS — the leaver implementation and testing were confirmed successful by the lab owner.

## 7. Validation summary

| Test | Result |
|---|---|
| Joiner workflow creation | Completed |
| Joiner on-demand group assignment | Passed |
| Mover workflow creation and testing | Passed (user-confirmed) |
| Provisioning agent installation and registration | Completed |
| Leaver workflow creation and testing | Passed (user-confirmed) |
| All three workflows enabled | Verified in workflow overview |
| Individual scheduled execution records | Not separately captured |

## 8. Key IAM engineering takeaways

- Lifecycle Workflows automate joiner, mover and leaver events based on identity attributes or approved group membership changes.
- Departmental access changes should remove obsolete privileges rather than accumulate them.
- Hybrid identity orchestration requires respecting the source of authority. The provisioning agent enables supported AD operations while Entra Connect Sync synchronizes resulting changes.
- Access Reviews, Entitlement Management and Lifecycle Workflows complement one another: certify existing access, govern access requests, and automate identity lifecycle changes.

## References

- [Microsoft Learn — What are Lifecycle Workflows?](https://learn.microsoft.com/en-us/entra/id-governance/what-are-lifecycle-workflows)
- [Microsoft Learn — Lifecycle Workflow templates](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-templates)
- [Microsoft Learn — Automate employee mover tasks](https://learn.microsoft.com/en-us/entra/id-governance/tutorial-mover-custom-workflow-portal)
- [Microsoft Learn — Managing synchronized AD users with Lifecycle Workflows](https://learn.microsoft.com/en-us/entra/id-governance/lifecycle-workflow-on-premises)
- [Microsoft Learn — Install the Microsoft Entra provisioning agent](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/how-to-install)
