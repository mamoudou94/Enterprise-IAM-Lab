# IAM-009 — Microsoft Entra Hybrid Join and Intune Enrollment

**BarryTech Enterprise IAM Lab**  
**Date:** December 16, 2026  
**Prerequisite:** IAM-008 — Hybrid Identity with Microsoft Entra Connect

## 1. Objective

I integrated my domain-joined Windows workstation with Microsoft Entra ID and enrolled it in Intune to support centralized device management and device-based Conditional Access while retaining on-premises AD membership.

## 2. Architecture

```mermaid
flowchart TD
    A["PC-01 — corp.barry-tech.com"] --> B["Microsoft Entra hybrid join"]
    B --> C["Synchronized user sign-in — PRT"]
    C --> D["Automatic Intune enrollment"]
    D --> E["Device compliance"]
    E --> F["Conditional Access"]
```

## 3. Microsoft Entra hybrid join

**Configuration path:** SYNC01 > Microsoft Entra Connect > Configure > Configure device options > Configure Microsoft Entra hybrid join.

My hybrid join configuration uses the following components:

| Component | Configuration |
|---|---|
| AD forest | corp.barry-tech.com |
| Entra domain | barry-tech.com |
| Device | PC-01, Windows domain-joined workstation |
| Synchronization scope | Workstation OU containing PC-01 |
| Device registration | Service Connection Point (SCP) for the Entra tenant |
| Join type | Microsoft Entra hybrid joined |

The computer object synchronizes through Entra Connect, and Windows completes device registration with Entra ID.

## 4. Automatic Intune enrollment

**Configuration path:** Intune admin center > Devices > Windows > Enrollment > Automatic Enrollment.

| Setting | Configuration |
|---|---|
| MDM user scope | All |
| MDM discovery URL | Default Microsoft Intune URL |
| WIP user scope | None |
| Enrollment user | mamoudou.barry@barry-tech.com |
| License | Microsoft 365 E5 (no Teams) |

I used the following Group Policy to automate MDM enrollment on domain-joined workstations.

**GPO path:** Computer Configuration > Policies > Administrative Templates > Windows Components > MDM > Enable automatic MDM enrollment using default Microsoft Entra credentials.

| Setting | Enrollment design |
|---|---|
| Policy | Enabled |
| Credential type | User Credential |
| GPO link | Workstation OU |

The workflow uses a licensed synchronized user signing in to PC-01 after Group Policy has applied.

```powershell
gpupdate /force
```

## 5. Validation

My device registration and PRT validation command, run from the employee's Windows session:

```powershell
dsregcmd /status
```

| Field | Expected value |
|---|---|
| AzureAdJoined | YES |
| DomainJoined | YES |
| AzureAdPrt | YES |

I verified PC-01 in **Entra ID > Devices > All devices** and **Intune > Devices > Windows**.

| Property | Result |
|---|---|
| Join type | Microsoft Entra hybrid joined |
| Ownership | Corporate |
| MDM | Microsoft Intune |
| Primary user | mamoudou.barry@barry-tech.com |
| Intune compliance | Compliant |

## 6. Troubleshooting

**Problem:** PC-01 was not enrolling in Intune, and sign-in with my synchronized account failed with error 53000 (device not compliant), even after completing MFA.

**Resolution:** I removed the existing Require MFA policy because it also required a compliant device. This resolved the sign-in issue. I also removed the PC-01 device object from Entra ID; PC-01 subsequently rejoined and enrolled successfully.

## 7. Final result

I completed the hybrid join and Intune enrollment of PC-01, establishing a managed workstation for device-based Conditional Access testing.

## References

- [Microsoft Learn — Verify Microsoft Entra hybrid join](https://learn.microsoft.com/en-us/entra/identity/devices/how-to-hybrid-join-verify)
- [Microsoft Learn — Troubleshoot Windows automatic MDM enrollment](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-enrollment/troubleshoot-windows-auto-enrollment)
