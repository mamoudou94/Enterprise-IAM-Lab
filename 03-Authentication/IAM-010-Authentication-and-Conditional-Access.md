# IAM-010 — Authentication Methods and Conditional Access

**BarryTech Enterprise IAM Lab**  
**Date:** December 16, 2026  
**Prerequisite:** IAM-009 — Microsoft Entra Hybrid Join and Intune Enrollment

## 1. Objective

I established an authentication and access control baseline in Microsoft Entra ID using security groups, MFA, passwordless authentication, device compliance and identity risk.

## 2. Security groups

**Configuration path:** Entra ID > Groups > All groups > New group.

I separated departmental membership, licensing, privileged authentication and administrative role assignments.

| Group | Purpose | Role-assignable |
|---|---|---|
| SG-DEPT-Finance | Finance department | No |
| SG-DEPT-HR | Human Resources department | No |
| SG-DEPT-IT | IT department | No |
| SG-DEPT-Operations | Operations department | No |
| SG-DEPT-Sales | Sales department | No |
| SG-DEPT-Security | Security department | No |
| SG-IAM-Emergency-Access | Emergency access exclusions | No |
| SG-IAM-Privileged-Accounts | Privileged account authentication policies | No |
| SG-LIC-M365-E5 | Microsoft 365 E5 licensing | No |
| SG-LIC-Entra-Governance | Entra Governance licensing | No |
| SG-RBAC-Helpdesk-Admins | Helpdesk Administrator role | Yes |
| SG-RBAC-User-Admins | User Administrator role | Yes |

All groups are Security groups. The two RBAC groups use assigned membership and **Microsoft Entra roles can be assigned to the group = Yes**. Departmental groups provide the foundation for Joiner, Mover and Leaver workflows.

## 3. Authentication methods

**Configuration path:** Entra ID > Authentication methods > Policies.

### Microsoft Authenticator

| Setting | Configuration |
|---|---|
| Authenticator OTP | Allowed |
| Number matching | Enabled |
| Application name in notifications | Microsoft managed |
| Geographic location in notifications | Microsoft managed |
| Companion applications | Microsoft managed |

### Passkey (FIDO2)

| Setting | Configuration |
|---|---|
| Allow self-service setup | Enabled |
| Default passkey profile — Enforce attestation | Enabled |
| Passkey types | Device-bound |
| Target specific AAGUIDs | Disabled |

I made passkeys available without enforcing them for every user because my lab workstations run on virtual machines.

### Registration campaign

**Configuration path:** Entra ID > Authentication methods > Registration campaign.

| Setting | Configuration |
|---|---|
| State | Microsoft managed |
| Authentication method | Passkey (FIDO2), Microsoft managed |
| Include | All users |
| Exclude | None |

## 4. Conditional Access

**Configuration path:** Entra ID > Conditional Access > Policies.

I retained Microsoft's baseline policies and created separate policies for device trust, privileged authentication, identity risk and registration.

### Microsoft-managed policies

| Policy | State |
|---|---|
| Block legacy authentication | On |
| Multifactor authentication for Azure Management | On |
| Multifactor authentication for admins | On |
| Multifactor authentication for all users | On |

### Custom policy configuration

The table records the policy design and the state at the end of this implementation. My design excludes emergency access accounts from restrictive policies.

| Policy | Users | Target resources / condition | Access control | State |
|---|---|---|---|---|
| CA-001-Privileged-Accounts-Phishing-Resistant-MFA | SG-IAM-Privileged-Accounts | Cloud resources | Require phishing-resistant MFA authentication strength | Report-only |
| CA-002-Require-Compliant-Device | All users with exclusions | All resources | Require device to be marked as compliant | On |
| CA-003-SignIn-Risk | All users with exclusions | All resources; Medium and High sign-in risk | Require MFA | On |
| CA-004-User-Risk | All users with exclusions | All resources; Medium and High user risk | User risk remediation; sign-in frequency Every time | On |
| CA-005-Protect-Security-Registration | Intended users | User actions > Register security information | Authentication requirement for security registration | On |
| CA-006-Protect-Device-Registration | Intended users | User actions > Register or join devices | Authentication requirement for device registration | On |

For CA-002, I use the compliant-device grant separately from the baseline MFA policies, rather than combining both requirements in a single general MFA policy.

## 5. Validation

I used the Conditional Access tab of the Entra sign-in logs to identify the previous device-compliance failure (error 53000). After correcting the old policy, I separated MFA and device compliance in the new baseline. I initially created the custom policies in Report-only mode before enabling them, with the exception of CA-001.

## 6. Final result

I established the security group structure, authentication method settings and a Conditional Access baseline for BarryTech.

## References

- [Microsoft Learn — Conditional Access grant controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant)
- [Microsoft Learn — Risk-based access policies](https://learn.microsoft.com/en-us/entra/id-protection/howto-identity-protection-configure-risk-policies)
- [Microsoft Learn — Require compliant devices](https://learn.microsoft.com/en-us/mem/intune/protect/create-conditional-access-intune)
