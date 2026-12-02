# Enterprise IAM Engineering Lab

An enterprise-style hybrid identity lab built to practice Active Directory, Microsoft Entra ID, authentication, governance, privileged access, and automation.

## Lab at a glance
- **AD domain:** `corp.barry-tech.com`
- **DC01:** Windows Server 2025, Hyper-V; AD DS + DNS; `192.168.1.110`
- **DC02:** Windows Server 2022, Proxmox; joined as member server; promotion pending
- **Approach:** plan → implement → verify → document → recover/troubleshoot

## Milestones
| ID | Milestone | Status | Notes |
|---|---|---|---|
| IAM-003 | DC02 preparation and domain join | Completed | [Technical note](01-Active-Directory/IAM-003-DC02-Preparation.md) |
| IAM-004 | DC02 promotion, DNS, replication verification | Pending | To be documented |
| IAM-005 | AD organizational design, OU structure, users, groups | Pending | To be documented |

## Documentation areas
- `Architecture/`: topology, design decisions and sanitized diagrams
- `01-Active-Directory/`: domain controllers, DNS, OUs, replication and failover
- `02-Hybrid-Identity/`: Microsoft Entra Connect Sync, hybrid devices
- `03-Authentication/`: Kerberos, Windows Hello for Business, FIDO2, SSO
- `04-Privileged-Access/`: AD delegation, LAPS, PIM
- `05-Identity-Governance/`: access reviews, lifecycle and entitlement management
- `06-Automation-Monitoring/`: PowerShell, Graph, monitoring and alerts
- `07-Operations-Case-Studies/`: troubleshooting, incident simulation and recovery

## Security and publishing
Start as a **private repository**. Never commit passwords, certificates, access tokens, exported credentials, live secrets, or unsanitized logs. Screen recordings are kept outside Git. Review IP addresses and infrastructure details before making the repository public.

## Barry-Tech Academy
Videos can be produced later from lab footage plus the milestone notes. Recording is not a prerequisite to completing a milestone.
