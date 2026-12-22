# Active Directory & Windows Server 2022 Homelab

An isolated enterprise network and Active Directory infrastructure lab built in **VMware Workstation Pro 17**. This project demonstrates core Windows system administration, identity management, group policies, and client troubleshooting.

> **OpSec Notice:** All domain names (`lab.local`), user accounts (`lumi`), and network diagrams are anonymized for public documentation.

---

## Architecture Overview
- **Hypervisor:** VMware Workstation Pro 17
- **Domain:** `lab.local`
- **Network Mode:** Isolated Host-Only / Internal LAN segment (RFC 1918 lab subnet)

| Hostname | Role | Operating System | Key Services |
| :--- | :--- | :--- | :--- |
| `DC01.lab.local` | Primary Domain Controller | Windows Server 2022 | AD DS, DNS, DHCP, GPO, File Shares |
| `CL01.lab.local` | Management / Client PC | Windows 10 | RSAT, PowerShell, Domain-joined client |

---

## Implemented Tasks & Configurations
1. **Active Directory Domain Services (AD DS)**
   - Promoted Windows Server 2022 to Domain Controller for `lab.local`.
   - Structured Organizational Units (OUs) by department and role.
   - Created user accounts, security groups, and delegated administrative accounts (least privilege).
2. **DNS & DHCP**
   - Configured Active Directory-integrated Forward and Reverse Lookup Zones.
   - Set up DHCP scope, reservations, and default gateway/DNS options for lab clients.
3. **Group Policy Objects (GPO) & Folder Redirection**
   - Configured baseline password/lockout and security policies.
   - Implemented **Folder Redirection** for user documents to centralized server shares with NTFS permissions.
4. **Remote Administration (RSAT & PowerShell)**
   - Managed users, groups, and GPOs remotely from the Windows 10 client using **RSAT**.
   - Verified replication, DNS resolution, and policy application via PowerShell (`gpresult`, `Resolve-DnsName`, `Get-ADUser`).
5. **Troubleshooting & Performance Tuning**
   - Diagnosed and resolved virtualization, internal DNS/DHCP resolution, and disk I/O performance issues.

---

## Lab Screenshots
### Hidden Network Share & Mapped Drive
![Active Directory Hidden Share and Mapped Drive](screenshots/ad-mapped-drive-share.png)

*Isolated VMware lab showing a domain-joined Windows 10 client accessing a hidden network share (`\\ad_dns\muhasebe_dokuman$`) mapped as drive `M:`.*

---

## Next Planned Additions
- [ ] Anonymized topology diagram (`docs/topology.png`)
- [ ] Sanitized PowerShell helper scripts (`scripts/`)
- [x] Lab verification screenshots (`screenshots/`)
