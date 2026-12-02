# IAM-004 — DC02 Promotion and Post-Promotion Verification

**Project:** Enterprise Hybrid Identity & Access Management Lab  
**Date verified:** 2026-12-02  
**Status:** **Complete — core post-promotion checks passed**  
**AD domain:** `corp.barry-tech.com`  
**Recording:** DC02 AD DS installation, promotion, and selected verification footage (local OBS files; exact filenames not recorded)

## 1. Objective

Add a **second writable domain controller** for `corp.barry-tech.com` on Proxmox, with DNS and Global Catalog capabilities. Validate directory replication and Active Directory DNS service discovery. This improves availability but **does not replace system-state backup or tested disaster recovery**.

## 2. Environment

| Component | DC01 | DC02 |
|---|---|---|
| Operating system | Windows Server 2025 Standard Evaluation | Windows Server 2022 Standard Evaluation |
| Hypervisor | Hyper-V | Proxmox |
| IPv4 | `192.168.1.110` | `192.168.1.111` |
| AD domain | `corp.barry-tech.com` | `corp.barry-tech.com` |
| AD site | `Default-First-Site-Name` | `Default-First-Site-Name` |
| Global Catalog | Verified `True` | Verified `True` |

**Verified forest functional level:** `Windows2016Forest`  
**Verified domain functional level:** `Windows2016Domain`

These levels allow the current mixed Windows Server 2025/2022 domain-controller deployment.

## 3. Implementation performed

1. Created a Windows Server 2022 VM on Proxmox; prepared networking and joined it to `corp.barry-tech.com` (see `IAM-003-DC02-Preparation.md`).
2. Installed the **Active Directory Domain Services** role through Server Manager.
3. Opened the promotion wizard and selected **Add a domain controller to an existing domain** rather than creating a new domain or forest.
4. Chose `DC01.corp.barry-tech.com` as the **initial replication source**.
5. Encountered a blocking prerequisite error: the forest functional level was incompatible with Windows Server 2022.
6. Investigated and confirmed the original settings were `Windows2025Forest` and `Windows2025Domain`.
7. Resolved functional-level compatibility and **successfully promoted DC02**. The final levels were independently confirmed as Windows Server 2016. **The exact change procedure/commands were not captured in the shared results; do not assume specific commands were run.**
8. Restarted/returned to the promoted server and performed the verification below.

**Promotion configuration:** DNS and Global Catalog capability are supported by post-promotion discovery and GC checks. Exact wizard settings (including DSRM and paths) were not provided; credentials must never be documented.

## 4. Validation and evidence

### 4.1 Domain controllers and Global Catalog

```powershell
Get-ADDomainController -Filter * |
    Select-Object HostName,IPv4Address,OperatingSystem,IsGlobalCatalog
```

| Domain controller | IPv4 | OS | IsGlobalCatalog |
|---|---|---|---|
| `DC01.corp.barry-tech.com` | `192.168.1.110` | Windows Server 2025 Standard Evaluation | `True` |
| `DC02.corp.barry-tech.com` | `192.168.1.111` | Windows Server 2022 Standard Evaluation | `True` |

**Result:** PASS — both DCs discovered, both Global Catalogs.

### 4.2 AD replication

```powershell
repadmin /replsummary
repadmin /showrepl DC02
```

Snapshot captured 2026-12-02:

- Source **DC01:** `0 / 5` replication failures.
- Source **DC02:** `0 / 5` replication failures.
- DC02 successfully replicated inbound from DC01 across all five displayed naming contexts:
  - Domain: `DC=corp,DC=barry-tech,DC=com`
  - Configuration
  - Schema
  - `DomainDnsZones`
  - `ForestDnsZones`

**Result:** PASS — no failures in the captured summary; latest inbound attempts reported success. Replication is ongoing, so this is a point-in-time check.

### 4.3 SYSVOL and NETLOGON on DC02

```powershell
Get-SmbShare -Name SYSVOL,NETLOGON
```

Observed shares:

- `SYSVOL` → `C:\Windows\SYSVOL\sysvol`
- `NETLOGON` → `C:\Windows\SYSVOL\sysvol\corp.barry-tech.com\SCRIPTS`

**Result:** PASS — both shares present on DC02.

### 4.4 DNS on DC01 and independently on DC02

```powershell
# Ask DC01 for DC02's address and AD service locations
Resolve-DnsName dc02.corp.barry-tech.com -Type A -Server 192.168.1.110
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.barry-tech.com -Type SRV -Server 192.168.1.110

# Ask DC02's DNS service directly
Resolve-DnsName dc01.corp.barry-tech.com -Server 192.168.1.111
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.barry-tech.com -Type SRV -Server 192.168.1.111
```

Observed:

- DC01 answered DC02's A record with **`192.168.1.111`**.
- DC02 answered DC01's A record with **`192.168.1.110`**.
- **Both resolvers** returned LDAP SRV targets for **DC01 and DC02**, port **389**.
- DC02's response for DC01 also included two public IPv6 AAAA addresses. This is an observation, **not proof of an IPv6 fault**; review DNS registrations and IPv6 design separately if needed.

**Result:** PASS — DNS resolution and AD service discovery worked when each DC was queried explicitly.

### 4.5 Domain controller diagnostics

```powershell
dcdiag /s:DC02 /q
```

**Result:** PASS — quiet mode returned no reported failures.

### 4.6 Functional levels and FSMO role ownership

```powershell
(Get-ADForest).ForestMode
(Get-ADDomain).DomainMode
netdom query fsmo
```

Verified:

- Forest: `Windows2016Forest`
- Domain: `Windows2016Domain`
- All five FSMO roles currently belong to **DC01**:
  - Schema Master
  - Domain Naming Master
  - PDC Emulator
  - RID Master
  - Infrastructure Master

**Result:** PASS — supported mixed-version functional levels confirmed; FSMO ownership documented.

## 5. Incident / lesson learned

**Symptom:** The DC02 promotion prerequisite check rejected Windows Server 2022 because the existing forest was at Windows Server 2025 functional level.

**Root cause confirmed:** `Windows2025Forest` / `Windows2025Domain` were incompatible with promoting a Windows Server 2022 DC.

**Resolution verified:** The environment now reports `Windows2016Forest` / `Windows2016Domain`, and DC02 promotion succeeded. **Record the exact remediation steps only if recovered from actual logs or work notes; they have not been supplied.**

**Engineering lesson:** Check the forest/domain functional levels and supported DC operating-system versions **before** selecting a mixed-version DC design.

## 6. Remaining infrastructure work — separate milestones

- Review and standardize internal DNS client resolver settings on both DCs, including IPv6 where applicable.
- Confirm time synchronization and design FSMO placement (especially PDC Emulator, since DC01 is on a personal Hyper-V host).
- Perform a controlled DC01-offline service availability test.
- Implement and test supported DC System State backup/recovery.
- Document any future evidence rather than retroactively marking these tests complete.

## 7. Barry-Tech Academy recording notes

**Show briefly:** Existing-domain promotion choice, initial replication source selection, functional-level compatibility issue, successful promotion, `Get-ADDomainController`, `repadmin`, DNS SRV results.

**Avoid repeating:** AD DS and DNS fundamentals already taught in the PowerPoint and DC01 episodes.

**Do not publish:** Passwords, DSRM secret, tokens, unredacted sensitive infrastructure information.

## 8. GitHub placement

Save as:

`01-Active-Directory/IAM-004-DC02-Promotion.md`

Suggested commit message:

`Document DC02 promotion, replication, and DNS verification`
