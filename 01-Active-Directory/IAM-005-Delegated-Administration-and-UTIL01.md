# IAM-005 — Build a Delegated Helpdesk Administration Server


## 1. Project Goal and IAM Concepts

### Main Goal

Design and implement a secure, centralized Active Directory administration environment using **delegated permissions, security groups, and Group Policy**.

The goal is to allow authorized IT administrators to perform specific administrative tasks without granting unnecessary privileges or requiring direct access to domain controllers.

In this lab, we configured **UTIL01** as a dedicated management server, delegated HR password-reset permissions to a helpdesk administrator, and restricted unauthorized access to the server.

### IAM Concepts Covered

| IAM Concept | How We Applied It |
|---|---|
| **Authentication (AuthN)** | Authenticated administrators using Active Directory domain credentials. |
| **Authorization (AuthZ)** | Controlled who could sign in to UTIL01 and which Active Directory operations they could perform. |
| **Role-Based Access Control (RBAC)** | Used security groups to assign permissions based on administrative responsibilities. |
| **Least Privilege** | Allowed HR password resets without granting Domain Admin privileges. |
| **Delegated Administration** | Delegated password-reset permissions to `GG-Helpdesk-Password-Reset` on the HR OU. |
| **Privileged Account Separation** | Separated the standard account `mamoudou.barry` from the administrative account `adm.mamoudou.barry`. |
| **Centralized Access Management** | Used Group Policy to manage sign-in permissions on UTIL01. |
| **Access Validation** | Tested both authorized and unauthorized operations to verify access restrictions. |

### Expected Security Outcomes

After completing this implementation:

- `adm.mamoudou.barry` can sign in to UTIL01 and perform authorized administrative tasks.
- The administrator can reset passwords for employees in the HR OU.
- Password-reset attempts against Finance users are denied.
- The standard account `mamoudou.barry` cannot sign in to UTIL01.
- Server access permissions are centrally managed through Group Policy.
- Helpdesk administrators do not require Domain Admin privileges.

### Key IAM Engineering Takeaway

**Authentication verifies identity, while authorization determines what that identity is allowed to access or perform.**

This lab implemented two independent authorization controls:

1. **Management Server Access:** Group Policy determines which administrators can sign in to UTIL01.
2. **Active Directory Access:** Security group membership and delegated permissions determine which Active Directory operations those administrators can perform.

**Primary IAM Focus:** Authorization, Role-Based Access Control, Least Privilege, and Delegated Administration.

**Supporting IAM Concept:** Active Directory Authentication.


**BarryTech Enterprise IAM Lab**  
**Domain:** `corp.barry-tech.com` · **Date:** December 5, 2026  
**Outcome:** A dedicated admin account can use UTIL01 to reset HR passwords, but not Finance passwords. UTIL01 access is managed centrally using Group Policy.

> **How to use this guide:** Follow Steps 1–5 in order. Each step explains **why**, **where**, and **what to do**. Commands are for checking results, not a substitute for the GUI procedures. This is a lab implementation; the final GPO export and sign-in logs were not captured.

## 1. What are we building?

**Business requirement:** A helpdesk administrator needs to reset an HR employee's password. That administrator should not get Domain Admin rights, reset Finance passwords, or have to sign in to a domain controller.

**Our solution:** Give the administrator (1) permission to access a management server, and separately (2) permission to reset passwords in the HR OU.

```text
                          Active Directory: corp.barry-tech.com
                         DC01 (192.168.1.110) / DC02 (192.168.1.111)
                                      |
        +-----------------------------+-------------------------------+
        |                                                             |
 GG-UTIL01-RDP-Users                                    GG-Helpdesk-Password-Reset
        |                                                             |
  GPO grants UTIL01                                      Delegation grants HR OU
  sign-in access                                         password-reset access
        |                                                             |
        +------------------ adm.mamoudou.barry ------------------------+
                                      |
                          UTIL01 (Proxmox member server)
                          ADUC + Active Directory tools
                                      |
                         HR: allowed | Finance: denied
```

**Remember the distinction:** Access to **UTIL01** does **not** automatically grant permission to change **Active Directory**. These are two separate authorization checks.

### Lab components

| Component | Purpose |
|---|---|
| DC01 / DC02 | Existing domain controllers; run AD DS, DNS, and domain Group Policy. |
| UTIL01 | Domain-joined Windows Server member server on Proxmox, used for helpdesk administration. **Not** a domain controller. |
| `mamoudou.barry` | Everyday IT employee account; should not have management-server access. |
| `adm.mamoudou.barry` | Dedicated helpdesk admin account; use for this exercise. |
| `adm.Alpha.Barry` | Higher-trust/Tier 0 identity; do not use on UTIL01. |
| `GG-Helpdesk-Password-Reset` | Grants the *specific AD action* on the HR OU after delegation. |
| `GG-UTIL01-RDP-Users` | Identifies who may sign in to UTIL01 under the GPO. In this lab it is also used for console access. |

**Prerequisites:** DC01/DC02 healthy; departmental OUs created; a normal HR test account and Finance test account exist; `adm.mamoudou.barry` exists; an authorized domain/GPO admin account is available for initial setup.

## 2. Step 1 — Delegate HR password reset (on DC01 or DC02)

**Why:** Put an exact, limited permission on a *group*, not directly on one person. A replacement helpdesk technician can then be added to the same group.

1. Open **Active Directory Users and Computers** (`dsa.msc`).
2. Locate `BarryTech > Security Groups > Administrative > GG-Helpdesk-Password-Reset` (create a **Global / Security** group if missing).
3. On **Members**, add **`adm.mamoudou.barry`**.
4. Navigate to `BarryTech > Employees > HR`.
5. Right-click **HR > Delegate Control > Next**.
6. Add **`GG-Helpdesk-Password-Reset`**.
7. Choose **Reset user passwords and force password change at next logon**; finish the wizard.

**What changed?** The HR OU's applicable AD permissions now allow the group to reset passwords for ordinary HR users. We did **not** delegate Finance or add the helpdesk account to Domain Admins.

**Optional membership check** (in PowerShell with AD tools):

```powershell
Get-ADGroupMember 'GG-Helpdesk-Password-Reset' |
  Select-Object Name, SamAccountName
```

**Observed in this lab:** The output listed `adm.mamoudou.barry` as a member. Group membership alone is not proof of delegation; the tests in Step 6 provide that evidence.

## 3. Step 2 — Join UTIL01 to the domain and install ADUC (on UTIL01)

**Why:** Administrators should use a management host rather than log in directly to the domain controllers for routine helpdesk work. ADUC is the graphical AD management console; it is part of **RSAT (Remote Server Administration Tools)**.

### Join the domain

1. Set UTIL01's DNS servers to your **AD DNS servers** (DC01 `192.168.1.110`, DC02 `192.168.1.111`), not public DNS on the NIC.
2. Open **System Properties > Computer Name > Change**.
3. Under **Member of: Domain**, enter **`corp.barry-tech.com`** (not `CORP\barry-tech.com`).
4. When prompted, provide a domain account authorized to join computers. Restart.
5. In ADUC, locate the UTIL01 computer object and move it to **`BarryTech > Member Servers`** if necessary.

**Checks on UTIL01:**

```powershell
(Get-CimInstance Win32_ComputerSystem) | Select-Object Name, PartOfDomain, Domain
nltest /dsgetdc:corp.barry-tech.com
```

**Observed:** `UTIL01`, `True`, `corp.barry-tech.com`; DC discovery succeeded and returned DC01 at `192.168.1.110`.

### Install RSAT / ADUC from the GUI

1. Open **Server Manager > Manage > Add Roles and Features**.
2. Select **Role-based or feature-based installation**, choose UTIL01, and skip Server Roles.
3. Under **Features**, open **Remote Server Administration Tools > Role Administration Tools > AD DS and AD LDS Tools**.
4. Install **AD DS Tools** (ADUC and related snap-ins) and **Active Directory module for Windows PowerShell**.
5. Launch **Server Manager > Tools > Active Directory Users and Computers**, or run `dsa.msc`.

**Troubleshooting we encountered:** ADUC originally displayed only *Saved Queries* and a *directory schema not accessible* error. UTIL01 was correctly domain-joined, but `whoami` showed `UTIL01\Administrator` (a **local**, not domain, account). After signing in with an authorized **domain** account, ADUC displayed `corp.barry-tech.com`, BarryTech OUs, and five HR test users. This supports an authentication-context explanation; the screenshot does not establish that no other factor contributed.

## 4. Step 3 — Create the UTIL01 access group (in ADUC)

**Why:** We want to approve administrators centrally by group membership, rather than visiting UTIL01 each time an administrator joins or leaves.

1. In ADUC, navigate to `BarryTech > Security Groups > Administrative`.
2. Create **`GG-UTIL01-RDP-Users`** with **Global** scope and **Security** type.
3. Add **`adm.mamoudou.barry`** to its **Members** tab.

At this point the group **identifies approved users**, but UTIL01 has not yet been configured to honor it. That's what the GPO does next.

## 5. Step 4 — Configure UTIL01 access centrally using a GPO (on DC01)

**Why:** A GPO lets a domain administrator configure the server's local sign-in rights from Active Directory. **We do not manually edit UTIL01 local group membership or its logon-right settings as the final management method.**

### A. Create and target the GPO

1. On DC01, open **Group Policy Management** (`gpmc.msc`).
2. Under `corp.barry-tech.com > BarryTech`, right-click **Member Servers**.
3. Choose **Create a GPO in this domain, and Link it here**; name it **`GPO-UTIL01-RDP-Access`**.
4. Under the GPO's **Scope > Security Filtering**, target the **UTIL01 computer account only** (`UTIL01$`), not every computer in Member Servers. When adjusting filtering, preserve appropriate **Read** permission for GPO processing (e.g., Authenticated Users with **Read only**, without **Apply Group Policy**). Confirm the actual scope afterward with `gpresult`.

**Why target only UTIL01?** A future FILE01 or SYNC01 may be in the same OU and must not automatically receive helpdesk sign-in rules.

### B. Add the domain group to UTIL01's local RDP group

Edit the GPO:

`Computer Configuration > Preferences > Control Panel Settings > Local Users and Groups`

1. **New > Local Group**.
2. **Action:** `Update`.
3. **Group name:** `Remote Desktop Users (built-in)`.
4. Under **Members**, add **`CORP\GG-UTIL01-RDP-Users`** using **Add to this group**.
5. Leave **Delete all member users** and **Delete all member groups** unchecked.

**Result:** When UTIL01 applies the GPO, Windows adds the domain group to UTIL01's local `Remote Desktop Users` group. This does **not** make members local administrators. RDP must also be enabled and the RDP logon right/firewall must permit access.

### C. Fix unexpected console access

**What we discovered:** `mamoudou.barry` (ordinary employee) could still sign in using the **Proxmox console**. On UTIL01, we inspected `secpol.msc > Local Policies > User Rights Assignment > Allow log on locally` and saw:

```text
Administrators
Backup Operators
Users
```

The broad **Users** entry explains why a qualifying ordinary domain user could sign in at the console. **RDP and console permissions are separate**; adding an approved RDP group doesn't remove existing console access.

**Fix in the same GPO on DC01** (do not change this directly on UTIL01):

`Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > User Rights Assignment > Allow log on locally`

1. Select **Define these policy settings**.
2. Allow **`BUILTIN\Administrators`** and **`CORP\GG-UTIL01-RDP-Users`**.
3. Exclude the broad **Users** and **Backup Operators** entries unless specifically required.

**Safety:** This policy replaces the effective allow list when it wins. Before applying, ensure a trusted recovery Administrator can still sign in, and keep a working authorized session open while testing. Do **not** broadly add `Domain Users` to a *Deny log on* policy: privileged identities commonly belong to that group too.

**Naming note:** The group name says *RDP*, but this lab also uses it for console access. In a larger enterprise, rename/restructure to a general management-access group or split console and RDP groups.

### D. Apply and inspect (on UTIL01)

```powershell
gpupdate /force
Get-LocalGroupMember -Group 'Remote Desktop Users'
gpresult /r /scope computer
```

Check for `CORP\GG-UTIL01-RDP-Users` and `GPO-UTIL01-RDP-Access`. Reopen `secpol.msc` to inspect the **effective** console allow list.

**Important:** `Allow log on through Remote Desktop Services` is a *different* right from `Allow log on locally`. For RDP, confirm that the effective RDP allow/deny rights, Remote Desktop configuration, firewall, and Network Level Authentication permit the approved group. The recorded walkthrough does not independently prove each of those settings.

## 6. Step 5 — Test both security boundaries

Use **`CORP\adm.mamoudou.barry`** for helpdesk actions—not `CORP\Administrator`—otherwise the test is invalid.

| Test | Expected | Evidence from this lab |
|---|---|---|
| Sign in to UTIL01 with the approved admin account | Allowed | User later reported overall access working; no separate log captured. |
| Open ADUC on UTIL01 and reset an HR test user's password | **Allowed** | **Passed, user-confirmed.** |
| Try to reset a Finance test user's password | **Denied** | **Passed, user-confirmed.** |
| `mamoudou.barry` signs in through Proxmox console *before* restriction | Allowed (unwanted) | **Observed** and correlated with `Users` in effective console logon right. |
| `mamoudou.barry` signs in through Proxmox console *after* GPO restriction | **Denied** | User confirmed final setup working; exact sign-in evidence not captured. |
| `gpresult` shows the GPO applies only to UTIL01 | Correct targeting | **Still needs an exported report** for repository evidence. |

**How to test safely:** Keep an authorized admin session open. Test the ordinary account in a separate session. Use fictional HR and Finance accounts only. Don't record passwords or commit credentials to GitHub.

### What the tests prove

- **Server access:** The UTIL01 access GPO decides which identities can sign in to the administration server.
- **AD access:** The HR OU delegation decides what `adm.mamoudou.barry` can change once signed in.
- **Least privilege:** A successful HR reset plus a denied Finance reset demonstrates the intended *scoped* permission under the tested conditions. It does not prove the account has no other effective privileges.

## 7. Troubleshooting and safe rollback

| Problem | Check first |
|---|---|
| Cannot join domain | Domain field must be `corp.barry-tech.com`; check AD DNS; use `CORP\Administrator` only at the credential prompt. |
| ADUC cannot find directory | `whoami` (local vs domain account), `nltest /dsgetdc:corp.barry-tech.com`, domain membership and DNS. |
| GPO not applied | UTIL01 object location, GPO link/filter, GPO Read/Apply permissions, then `gpresult /r /scope computer`. |
| Approved admin cannot RDP | Domain-group membership, local Remote Desktop Users, RDP service/NLA/firewall, `Allow/Deny log on through Remote Desktop Services`. |
| Ordinary user can still use Proxmox console | Effective `Allow log on locally`, nested memberships, and winning GPO. |
| Finance reset succeeds unexpectedly | Make sure the session is the helpdesk identity, not Domain Admin; inspect additional group membership/delegations. |

**If you lock out authorized administrators:** From DC01 using an approved GPO administrator, open `gpmc.msc`, correct the UTIL01-targeted logon-right policy or temporarily disable that GPO link after assessing its other settings. Refresh policy via an authorized recovery session and retest. Keep local recovery credentials secured. Avoid changing domain-wide logon rights to fix one member server.

## 8. Final review and next improvements

**Implemented/reported working:** Domain-joined UTIL01; GUI-installed RSAT/ADUC; HR-specific delegated password resets; centrally managed RDP-group membership and console sign-in restriction; negative Finance reset test.

**Evidence worth exporting:** GPO Scope/Settings screenshots, `gpresult /h`, UTIL01 local RDP-group membership, the final effective console logon rights, and sanitized sign-in/audit results. These weren't all provided during the session, so this guide doesn't claim they were independently verified.

**Operational boundaries:** Don't use Tier 0 `adm.Alpha.Barry` on UTIL01. In production, use approved identity verification and a helpdesk ticket before resetting passwords; protect initial passwords and audit changes. Keep UTIL01 patched and restrict RDP network exposure.

**Next IAM stages (not performed here):** Additional departmental delegation, Tier 0 protected administration, identity synchronization using SYNC01, and Microsoft Entra self-service password reset with writeback.

---

**Core lesson:** **Groups identify the role. GPO governs access to the management server. AD delegation governs what that role can do in the directory. Test both an allowed and a denied action.**
