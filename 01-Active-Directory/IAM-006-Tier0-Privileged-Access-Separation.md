# IAM-006 — Tier 0 Privileged Access Separation

**BarryTech Enterprise IAM Lab**  
**Domain:** `corp.barry-tech.com` | **Status:** Implemented and tested on UTIL01  
**Predecessor:** IAM-005 — Delegated Helpdesk Administration

## 1. What are we building?

**Business requirement:** Domain administrators must not expose their privileged credentials by signing in to lower-trust management servers. Helpdesk administrators must retain their approved access.

**Solution:** Separate administrative identities by trust level and enforce a computer-scoped Group Policy that explicitly denies Tier 0 interactive sign-ins on UTIL01.

This is a controlled pilot, not a domain-wide rollout. DC01, DC02 and SYNC01 are excluded from this policy.

| Component | Purpose |
|---|---|
| DC01 / DC02 | Tier 0 domain controllers |
| SYNC01 | Identity synchronization server; excluded from pilot |
| UTIL01 | Lower-tier member server for delegated helpdesk administration |
| `adm.Alpha.Barry` | Dedicated Tier 0 domain administrator |
| `adm.mamoudou.barry` | Dedicated delegated helpdesk administrator (Tier 2 role) |
| `GG-T0-AD-Admins` | Tier 0 identities targeted by the deny rights |
| `GPO-Tier0-Deny-Logon-LowerTier` | Centrally enforces logon restrictions on scoped computers |

**IAM concept:** Privileged access separation reduces credential exposure and lateral movement. A lower-tier system compromise should not provide an easy path to the credentials of a domain administrator.

## 2. Step 1 — Configure the Tier 0 identity (DC01)

**Why:** Separate everyday and helpdesk identities from highly privileged domain administration.

1. Open Active Directory Users and Computers (ADUC).
2. Locate the dedicated account `adm.Alpha.Barry`.
3. Under account properties, **Member Of**, verify membership in **Domain Admins** and the custom security group `GG-T0-AD-Admins`. Create the custom group as a Global Security group if rebuilding the lab.
4. Under **Account > Account options**, select **Account is sensitive and cannot be delegated**.
5. Apply the changes.

The custom group defines which identities the lower-tier deny policy targets. Domain Admin membership grants administrative privileges; the custom group alone does not. The sensitive-account flag restricts Kerberos delegation of the identity; it does not itself block interactive sign-ins.

Optional verification on DC01 with the AD PowerShell module:

```powershell
Get-ADPrincipalGroupMembership 'adm.Alpha.Barry' |
  Select-Object Name
Get-ADUser 'adm.Alpha.Barry' -Properties AccountNotDelegated |
  Select-Object SamAccountName, AccountNotDelegated
Get-ADGroupMember 'GG-T0-AD-Admins'
```

Expected: both memberships are present and AccountNotDelegated is True. The user confirmed these configurations; raw command output was not supplied.

## 3. Step 2 — Create and scope the GPO (DC01)

**Why:** One reusable policy can protect multiple lower-tier computers. The OU link and security filtering determine where it applies; the denied user group determines who is blocked.

1. Open **Group Policy Management** (gpmc.msc).
2. Navigate to the domain > BarryTech > Member Servers.
3. Create and link **GPO-Tier0-Deny-Logon-LowerTier**.
4. Under **Scope > Security Filtering**, target only the UTIL01 computer account (`UTIL01$`). Enable Computers in the object picker if needed.
5. Verify UTIL01 has **Read** and **Apply Group Policy** permissions. Remove broad Apply Group Policy permission from other principals; retain appropriate read-only permissions where needed.
6. Ensure the recovery administrator is not in the denied group, including nested memberships. Keep an authorized administrative session open.

**Important:** The GPO is linked to the Member Servers OU, with the default Authenticated Users security filtering retained. This allows the policy to apply to eligible member servers within that OU. The GG-T0-AD-Admins security group determines which privileged accounts are denied local and Remote Desktop logon. Domain controllers remain outside the scope of this GPO.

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

Check that GPO-Tier0-Deny-Logon-LowerTier appears in the applied computer GPOs. Open **secpol.msc > Local Policies > User Rights Assignment** to inspect both effective deny rights.

Use fresh test logons rather than an existing session. Test both the restricted account and the approved account without saving privileged credentials on UTIL01. Prefer dedicated lab test credentials.

| Test | Expected result | Recorded outcome |
|---|---|---|
| Tier 0 account signs in to UTIL01 | Denied | Passed, user-confirmed |
| Approved helpdesk admin signs in to UTIL01 | Allowed | Passed, user-confirmed |
| Both deny rights configured | Correct group | Complete, user-confirmed |
| GPO filtered to UTIL01 | Pilot only | Configuration reported complete |

The overall allow/deny behavior was confirmed by the user. Separate console versus RDP test logs, effective policy exports and negative scope checks on other computers were not supplied; do not claim independent evidence for those checks.

## 6. Troubleshooting and recovery

| Problem | What to check |
|---|---|
| GPO not applied | UTIL01 OU, enabled link, computer filtering, Read/Apply permissions, DNS and policy refresh |
| Tier 0 sign-in still succeeds | Fresh session, effective deny right for the actual logon type, group membership, winning GPO |
| Helpdesk access denied | Direct and nested Tier 0 membership, IAM-005 allow rights, other deny policies |
| Recovery account blocked | Use an authorized unaffected management path from DC01; review effective rights |

**Rollback:** From DC01, using an unaffected authorized administrator, correct the pilot policy or disable its specific link if necessary. Refresh policy on UTIL01 using the recovery session, inspect both effective deny rights, and verify approved access again. If settings remain in effect, explicitly restore the previously recorded approved deny lists through a scoped policy; do not assume unlinking alone restores every security setting. Do not weaken domain-wide policies to recover one server.

## 7. Evidence and security boundaries

Optional evidence to export for the portfolio (not yet captured):

- GPO Scope and Settings showing the link, computer filter and two deny rights.
- `gpresult /h C:\Temp\IAM-006-UTIL01.html /scope computer` (create the directory first).
- Sanitized Tier 0 group membership and AccountNotDelegated output.
- Separate denied and allowed console/RDP test records; Security log events 4625 and 4624 where auditing is enabled. Check account, logon type, status and timestamp.
- Computer policy reports confirming DC01, DC02 and SYNC01 are outside the pilot.

Never publish passwords, authentication tokens or sensitive logs.

**Limitations:** This control covers local interactive and Remote Desktop logons only. It does not block every network, service or batch logon, invalidate existing sessions, or provide a full privileged access workstation architecture. The domain administrator remains highly privileged in AD. Future expansion requires a reviewed inventory, separate recovery path, change approval and fresh positive/negative tests.

## 8. Completion and key takeaways

- Dedicated Tier 0 identity and Domain Admin membership: complete.
- Custom Tier 0 group and sensitive-account flag: complete.
- Computer-scoped restriction GPO on UTIL01: complete.
- Tier 0 denial and helpdesk access preservation: tested successfully.
- Wider member server and workstation deployment: not performed.

**Core lesson:** Administrative privilege and permission to sign in to a particular computer are different controls. Use groups to identify privileged identities, scope computer policies to the intended systems, and test both denial and preservation of legitimate access before expanding the boundary.
