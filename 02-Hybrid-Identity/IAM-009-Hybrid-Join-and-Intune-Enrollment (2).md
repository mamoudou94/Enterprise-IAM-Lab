# IAM-009 — Microsoft Entra Hybrid Join and Intune Enrollment

**BarryTech Enterprise IAM Lab**  
**Date:** December 16, 2026  
**Updated:** December 27, 2026  
**Prerequisite:** IAM-008 — Hybrid Identity with Microsoft Entra Connect

## 1. Objective

I integrated my domain-joined Windows workstation with Microsoft Entra ID and enrolled it in Intune to support centralized device management and device-based Conditional Access while retaining on-premises AD membership.

## 2. Architecture

```mermaid
flowchart TD
    A["PC-01 — AD domain joined"] --> B["SCP — Entra tenant discovery"]
    AD["AD computer object"] --> SYNC["Entra Connect — device synchronization"]
    B --> C["Microsoft Entra hybrid join"]
    SYNC --> C
    C --> D["Synchronized user sign-in — PRT"]
    D --> E["Intune enrollment"]
    GPO["MDM enrollment GPO + MDM user scope"] --> E
    E --> F["Device compliance"]
    F --> G["Conditional Access"]
```

## 3. Microsoft Entra hybrid join

Microsoft Entra hybrid join establishes a cloud device identity while retaining the workstation's on-premises AD domain membership.

| Component | Configuration |
|---|---|
| AD forest | corp.barry-tech.com |
| Entra domain | barry-tech.com |
| Authentication model | Managed domain — Password Hash Synchronization (PHS) |
| Device | PC-01, Windows domain-joined workstation |
| Synchronization scope | Workstation OU containing PC-01 |
| Join type | Microsoft Entra hybrid joined |

### 3.1 Service Connection Point (SCP)

An SCP is an AD object that enables domain-joined Windows devices to discover the Microsoft Entra tenant for device registration.

It is stored in the AD forest's Configuration partition and contains two discovery values:

| SCP keyword | Purpose |
|---|---|
| `azureADId` | Unique identifier of the Microsoft Entra tenant |
| `azureADName` | Verified domain used to determine the device registration flow |

The SCP provides tenant discovery. It does not synchronize computer objects, complete device registration, or enroll devices in Intune.

### 3.2 Configure the forest-level SCP

**Configuration path:** SYNC01 > Microsoft Entra Connect > Configure > Configure device options.

1. Authenticate with a Microsoft Entra Hybrid Identity Administrator account.
2. Select **Configure Microsoft Entra hybrid join**.
3. Select the Windows 10 or later domain-joined device option.
4. On the SCP configuration page, select the forest and authentication service.
5. Select **Add** and provide authorized on-premises Enterprise Admin credentials.
6. Continue to **Ready to configure**, select **Configure**, and exit the wizard.

| Setting | BarryTech configuration |
|---|---|
| Forest | corp.barry-tech.com |
| Authentication service | Microsoft Entra ID (Azure Active Directory in older wizard versions) |
| Entra tenant | BarryTech |
| AD credentials | Authorized Enterprise Admin account |

This wizard configures the forest-level SCP. Ensure the OU containing PC-01 is included in Entra Connect synchronization. The computer object is synchronized to Entra ID, and Windows completes registration with the Microsoft Entra Device Registration Service.

### 3.3 Verify the SCP

On DC01, open `adsiedit.msc`, connect to the **Configuration** naming context, and locate:

```text
CN=Configuration,DC=corp,DC=barry-tech,DC=com
└── CN=Services
    └── CN=Device Registration Configuration
        └── CN=62a0ff2e-97b9-4513-943f-0d221bd30080
```

Open the object's properties and inspect the `keywords` attribute. Alternatively, use PowerShell with the Active Directory module:

```powershell
$configNC = (Get-ADRootDSE).configurationNamingContext
$scpDN = "CN=62a0ff2e-97b9-4513-943f-0d221bd30080,CN=Device Registration Configuration,CN=Services,$configNC"

Get-ADObject -Identity $scpDN -Properties keywords |
    Select-Object -ExpandProperty keywords
```

Expected keyword format:

```text
azureADId:<BarryTech tenant ID>
azureADName:<verified Entra domain>
```

For BarryTech, compare the returned tenant ID with the tenant's Overview page in Entra ID and confirm that the domain is a verified domain (for example, `barry-tech.com`). The exact SCP keyword output has not yet been captured in this lab record.

## 4. Automatic Intune enrollment

Intune enrollment establishes device management, not device identity. After hybrid join, the MDM GPO triggers automatic enrollment using the licensed user’s Entra credentials.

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

The workflow uses a licensed synchronized user included in the MDM user scope signing in to PC-01 after Group Policy has applied. Windows creates a scheduled task to initiate enrollment. The GPO does not configure the SCP or replace hybrid join.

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

**Operational lesson:** In production, use a scoped and temporary enrollment exception or an appropriate bootstrap policy rather than broadly removing MFA or compliant-device requirements. Verify the SCP, synchronization scope, device registration and enrollment status before deleting device objects. Restore the intended security controls after troubleshooting.

## 7. Final result

I completed the hybrid join and Intune enrollment of PC-01, establishing a managed workstation for device-based Conditional Access testing.

## References

- [Microsoft Learn — Configure Microsoft Entra hybrid join](https://learn.microsoft.com/en-us/entra/identity/devices/how-to-hybrid-join)
- [Microsoft Learn — Manual hybrid join configuration and SCP verification](https://learn.microsoft.com/en-us/entra/identity/devices/hybrid-join-manual)
- [Microsoft Learn — Automatic MDM enrollment using Group Policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/enroll-a-windows-10-device-automatically-using-group-policy)

- [Microsoft Learn — Verify Microsoft Entra hybrid join](https://learn.microsoft.com/en-us/entra/identity/devices/how-to-hybrid-join-verify)
- [Microsoft Learn — Troubleshoot Windows automatic MDM enrollment](https://learn.microsoft.com/en-us/troubleshoot/mem/intune/device-enrollment/troubleshoot-windows-auto-enrollment)
