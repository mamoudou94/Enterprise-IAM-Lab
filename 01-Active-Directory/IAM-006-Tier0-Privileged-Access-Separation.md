# IAM-006 — Tier 0 Privileged Access Separation

## 1. Objective

**Business requirement:** Domain administrators must not expose their privileged credentials by signing in to lower-trust management servers. Helpdesk administrators must retain their approved access.

**Solution:** I separated administrative identities by trust level and enforced Group Policy to restrict interactive sign-ins between administrative tiers.

The lower-tier policy is linked to the Member Servers OU. UTIL01 was the first server used to validate the restriction. SYNC01 is protected separately under the Tier 0 Servers OU.

| Component | Purpose |
|---|---|
| DC01 / DC02 | Tier 0 domain controllers |
| SYNC01 | Tier 0 identity synchronization server |
| UTIL01 | Lower-tier member server for delegated helpdesk administration |
| FILE01 | Lower-tier file server |
| `adm.tier0` | Dedicated Tier 0 domain administrator |
| `adm.tier1` | Dedicated delegated helpdesk administrator (Tier 2 role) |
| `GG-T0-AD-Admins` | Tier 0 identities targeted by the deny rights |
| `GPO-Tier0-Logon-Restrictions` | Centrally enforces Tier 0 logon restrictions on lower-tier member servers |
| `GPO-Tier0-Server-Admin-Access` | Controls administrative access to Tier 0 member servers |

**IAM concept:** Privileged access separation reduces credential exposure and lateral movement. A lower-tier system compromise should not provide an easy path to the credentials of a domain administrator.

## 2. Step 1 — Configure the Tier 0 identity (DC01)

**Why:** Separate everyday and helpdesk identities from highly privileged domain administration.

1. Open Active Directory Users and Computers (ADUC).
2. Locate the dedicated account `adm.tier0`.
3. Under account properties, **Member Of**, verify membership in **Domain Admins** and the custom security group `GG-T0-AD-Admins`. Create the custom group as a Global Security group if rebuilding the lab.
4. Under **Account > Account options**, select **Account is sensitive and cannot be delegated**.
5. Apply the changes.

The custom group defines which identities the lower-tier deny policy targets. Domain Admin membership grants administrative privileges; the custom group alone does not. The sensitive-account flag restricts Kerberos delegation of the identity; it does not itself block interactive sign-ins.

Optional verification on DC01 with the AD PowerShell module:

```powershell
Get-ADPrincipalGroupMembership 'adm.tier0' |
  Select-Object Name
Get-ADUser 'adm.tier0' -Properties AccountNotDelegated |
  Select-Object SamAccountName, AccountNotDelegated
Get-ADGroupMember 'GG-T0-AD-Admins'
```

I configured both group memberships and enabled AccountNotDelegated. Use the commands above to verify the settings.

## 3. Step 2 — Create and scope the GPO (DC01)

**Why:** One reusable policy can protect multiple lower-tier computers. The OU link and security filtering determine where it applies; the denied user group determines who is blocked.

1. Open **Group Policy Management** (gpmc.msc).
2. Navigate to the domain > BarryTech > Member Servers.
3. Create and link **GPO-Tier0-Logon-Restrictions**.
4. Under **Scope > Security Filtering**, retain the default `Authenticated Users` entry.
5. Verify the OU link is enabled and that eligible computer accounts have **Read** and **Apply Group Policy** permissions. The policy applies to computers within the Member Servers OU scope.
6. Ensure the recovery administrator is not in the denied group, including nested memberships. Keep an authorized administrative session open.

**How I scoped the GPO:** I linked the GPO to the Member Servers OU and retained `Authenticated Users` in Security Filtering so eligible computer accounts in that OU could receive and apply the computer policy. Within User Rights Assignment, I added `GG-T0-AD-Admins` to both deny logon settings to prevent Tier 0 administrators from signing in to lower-tier servers. I kept domain controllers and Tier 0 servers outside this GPO's scope.

- **GPO link:** Determines where the policy is in scope.
- **Security Filtering:** Determines which computer accounts can receive and apply this policy.
- **User Rights Assignment:** Determines which users or groups are denied console or RDP access.

## 4. Step 3 — Configure deny logon rights (DC01)

Edit the GPO and navigate to:

**Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment**

| Policy setting | Denied group |
|---|---|
| Deny log on locally | CORP\GG-T0-AD-Admins |
| Deny log on through Remote Desktop Services | CORP\GG-T0-AD-Admins |

For each setting, select **Define these policy settings** and add the group. When reproducing the change, review existing effective deny entries before defining the list; avoid inadvertently dropping existing required restrictions.

**What changed?** A matching deny right overrides an allow right for that logon type, even when the account is a member of Administrators. Console and Remote Desktop sign-ins have distinct rights, so both are configured.

The IAM-005 access policy remains in place. This new GPO adds a separate Tier 0 boundary rather than replacing delegated helpdesk access.

## 5. Step 4 — Apply and verify (UTIL01)

Run these commands from an elevated authorized session:

```powershell
gpupdate /force
gpresult /r /scope computer
```

Check that GPO-Tier0-Logon-Restrictions appears in the applied computer GPOs. Open **secpol.msc > Local Policies > User Rights Assignment** to inspect both effective deny rights.

Use fresh test logons rather than an existing session. Test both the restricted account and the approved account without saving privileged credentials on UTIL01. Prefer dedicated lab test credentials.

| Test | Expected result | Result |
|---|---|---|
| Tier 0 account signs in to UTIL01 | Denied | Passed |
| Approved helpdesk admin signs in to UTIL01 | Allowed | Passed |
| Both deny rights configured | Correct group | Complete |
| GPO linked to Member Servers | Authenticated Users filtering | Verified in Group Policy Management |
| GPO applied to FILE01 | Lower-tier restriction applies | Confirmed in gpresult output |

I verified that the Tier 0 account was denied access to UTIL01 and the approved helpdesk account retained access. Test console and RDP separately and review effective policies before expanding the GPO scope.

## 6. Step 5 — Extend Tier 0 protection to SYNC01 (DC01)

**Why:** SYNC01 hosts Microsoft Entra Connect and is a highly privileged identity infrastructure server. Lower-tier administrators must not be able to sign in to it.

1. Open Active Directory Users and Computers (ADUC).
2. Under BarryTech, create the **Tier 0 Servers** OU at the same level as Member Servers.
3. Move SYNC01 into the new OU.
4. Open Group Policy Management.
5. Create and link **GPO-Tier0-Server-Admin-Access** to the Tier 0 Servers OU. Retain the default Authenticated Users security filtering and verify the link and scope in Group Policy Management.

The following OU structure separates the lower-tier member servers from SYNC01:

```text
BarryTech
├── Member Servers
│   ├── UTIL01
│   └── FILE01
└── Tier 0 Servers
    └── SYNC01
```

Because Tier 0 Servers is a separate OU, SYNC01 is outside the scope of the Member Servers OU link. Domain-level policies still apply.

### Configure logon rights

Edit the new GPO and navigate to:

**Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment**

| Policy setting | Configured groups |
|---|---|
| Allow log on locally | `BUILTIN\Administrators` |
| Allow log on through Remote Desktop Services | `BUILTIN\Administrators` |
| Deny log on locally | `CORP\GG-T1-Server-Admins`, `CORP\GG-T2-Workstation-Admins`, `CORP\GG-Helpdesk-Password-Reset` |
| Deny log on through Remote Desktop Services | Same three lower-tier groups |

Verify that Tier 0 and recovery administrators are not members of the denied groups. Preserve necessary baseline deny entries when defining these settings.

### Configure local Administrators group membership

Within the same GPO, navigate to:

**Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups**

Create a new Local Group preference item.

| Setting | Value |
|---|---|
| Action | Update |
| Group name | Administrators (built-in) |
| Add member | `CORP\GG-T0-AD-Admins` |
| Delete all member users | Disabled |
| Delete all member groups | Disabled |

This adds the Tier 0 security group without removing existing local administrator memberships. Review existing memberships to ensure unauthorized administrators do not retain administrative privileges.

### Apply and verify (SYNC01)

Run these commands from an elevated authorized session:

```powershell
gpupdate /force
gpresult /r /scope computer
Get-LocalGroupMember -Group "Administrators"
Get-Service ADSync
```

Verify that GPO-Tier0-Server-Admin-Access appears in the applied GPOs, the lower-tier restriction does not apply, and the effective deny rights no longer include the authorized Tier 0 group.

| Test | Expected result |
|---|---|
| `adm.tier0` signs in to SYNC01 | Allowed |
| Tier 1 administrator signs in | Denied |
| Tier 2 administrator signs in | Denied |
| Helpdesk administrator signs in | Denied |
| Standard employee signs in | Denied |
| Local recovery administrator signs in | Allowed |
| Entra Connect synchronization service | Running |

I configured the Tier 0 Servers GPO and moved SYNC01 into its scope. Use the test matrix above to validate each access path before relying on this policy.

## 7. Troubleshooting and recovery

| Problem | What to check |
|---|---|
| GPO not applied | Computer OU, enabled link, security filtering, Read/Apply permissions, DNS and policy refresh |
| Tier 0 sign-in still succeeds | Fresh session, effective deny right for the actual logon type, group membership, winning GPO |
| Helpdesk access denied | Direct and nested Tier 0 membership, IAM-005 allow rights, other deny policies |
| Recovery account blocked | Use an authorized unaffected management path from DC01; review effective rights |

**Rollback:** From DC01, using an unaffected authorized administrator, correct the affected GPO or disable its specific link if necessary. Refresh policy on UTIL01 using the recovery session, inspect both effective deny rights, and verify approved access again. If settings remain in effect, explicitly restore the previously recorded approved deny lists through a scoped policy; do not assume unlinking alone restores every security setting. Do not weaken domain-wide policies to recover one server.

## 8. Security considerations

Never publish passwords, authentication tokens or sensitive logs.

**Limitations:** This control covers local interactive and Remote Desktop logons only. It does not block every network, service or batch logon, invalidate existing sessions, or provide a full privileged access workstation architecture. The domain administrator remains highly privileged in AD. Future expansion requires a reviewed inventory, separate recovery path, change approval and fresh positive/negative tests.

## 9. Completion and key takeaways

- Dedicated Tier 0 identity and Domain Admin membership: complete.
- Custom Tier 0 group and sensitive-account flag: complete.
- OU-scoped restriction GPO on Member Servers: complete.
- Tier 0 denial and helpdesk access preservation: tested successfully.
- FILE01 lower-tier GPO application: confirmed.
- SYNC01 Tier 0 OU and access GPO: complete.
- Workstation policy deployment: not covered in this lab.

**Core lesson:** Administrative privilege and permission to sign in to a particular computer are different controls. Use groups to identify privileged identities, scope computer policies to the intended systems, and test both denial and preservation of legitimate access before expanding the boundary.
