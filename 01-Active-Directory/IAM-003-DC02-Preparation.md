# IAM-003 — DC02 Preparation and Domain Join

**Project:** Enterprise Hybrid Identity & Access Management Lab  
**Track:** Phase 1 — Active Directory Infrastructure  
**Status:** Domain joined; DC02 promotion pending  
**Recording:** DC02 preparation / DNS troubleshooting / GUI domain join (exact OBS filename not yet recorded)

## Objective

Deploy Windows Server 2022 as a Proxmox virtual machine and join it to the existing `corp.barry-tech.com` Active Directory domain. This is preparation for promoting DC02 as a second writable domain controller, improving AD DS and DNS availability.

## Lab environment

| Component | Configuration |
|---|---|
| DC01 | Windows Server 2025, Hyper-V; AD DS and DNS |
| DC01 IPv4 | `192.168.1.110` |
| DC02 | Windows Server 2022, Proxmox |
| AD domain | `corp.barry-tech.com` |
| Lab network | `192.168.1.0/24` |
| Gateway | `192.168.1.254` |
| DC02 IPv4 | **Not yet recorded — add actual assigned address** |
| DC02 DNS | Internal AD DNS at DC01 (`192.168.1.110`); review any IPv6 DNS configuration |

## Completed implementation

1. Created the DC02 VM on Proxmox and installed Windows Server 2022.
2. Configured the server to discover DC01 through the lab's internal DNS service.
3. Verified an explicit DNS lookup of `dc01.corp.barry-tech.com` using DC01 as the resolver.
4. Verified domain controller discovery using `nltest /dsgetdc:corp.barry-tech.com`.
5. Encountered DNS-related failures when attempting to join the existing domain using the GUI.
6. Adjusted DNS configuration; after this change, a default-resolver lookup for the AD LDAP SRV record succeeded.
7. Joined `corp.barry-tech.com` using the Windows Server GUI and restarted DC02.
8. Verified `DomainRole = 3`, indicating DC02 remains a domain member server (not yet a DC).
9. Confirmed `Get-ADDomainController -Filter *` returned DC01 only, consistent with DC02 not yet being promoted.

## DNS/domain-join troubleshooting

**Symptoms:** DC02's explicit DNS queries to DC01 worked, but DNS resolution via the default resolver failed during the initial domain-join attempt.

**Evidence:** Explicit internal DNS lookup and `nltest` succeeded; a subsequent default DNS SRV lookup failed; after a DNS configuration change, the default SRV lookup succeeded and domain join completed.

**Suspected cause:** Incorrect default resolver configuration, potentially external IPv6 DNS servers. Prior lab experience involved IPv6 resolver interference, but this incident's *exact root cause has not been confirmed*.

**Fix applied:** DNS configuration was changed. **Record the specific setting or command used before publishing this as a case study.** Do not claim that disabling IPv6 is generally required for Active Directory.

**Lesson learned:** Successful DNS queries directed to a particular server do not prove the system's default resolver configuration is correct.

## Commands used and useful evidence

```powershell
# Resolve DC01 explicitly through the internal DNS server
Resolve-DnsName dc01.corp.barry-tech.com -Server 192.168.1.110

# Discover domain controller
nltest /dsgetdc:corp.barry-tech.com

# Test SRV resolution using configured/default DNS
Resolve-DnsName _ldap._tcp.dc._msdcs.corp.barry-tech.com -Type SRV

# Confirm domain membership and server role
Get-CimInstance Win32_ComputerSystem |
    Select-Object Name,Domain,PartOfDomain,DomainRole

# List promoted domain controllers
Get-ADDomainController -Filter * |
    Select-Object HostName,IPv4Address,OperatingSystem,IsGlobalCatalog
```

## Verified status

| Check | Result |
|---|---|
| DC01 hostname lookup against internal DNS | Passed |
| Domain controller discovery | Passed |
| Default-resolver LDAP SRV lookup after DNS change | Passed |
| Domain join via GUI | Completed; DC02 restarted |
| DC02 `DomainRole` | `3` — domain member server |
| AD DC enumeration | DC01 only; DC02 promotion pending |

## Next milestone: IAM-004 — DC02 Promotion

- Install or confirm AD DS role and management tools on DC02.
- Promote as an additional **writable** domain controller in the **existing** `corp.barry-tech.com` domain.
- Enable DNS Server and Global Catalog; configure a secure DSRM password.
- Verify DC01/DC02 discovery, directory replication, DNS registration, and SYSVOL/NETLOGON.
- Record actual output and troubleshooting in `IAM-004-DC02-Promotion.md`.

## Barry-Tech Academy production notes

- **Captured:** DC02 preparation, DNS discovery/troubleshooting, GUI domain join.
- **Recording boundary:** Stop before DC02 promotion.
- **Voiceover later:** Explain why internal DNS is required, what the domain join does, and how it differs from DC promotion.
- **Before publishing:** Remove passwords, secrets, domain administrator credentials, sensitive identifiers, and any other nonpublic information from footage and documentation.

## Evidence to complete later

- [ ] Actual DC02 static IP and DNS client configuration
- [ ] Exact DNS/IPv6 configuration change that resolved the incident
- [ ] OBS recording filename(s)
- [ ] Sanitized screenshot or output showing successful domain membership
