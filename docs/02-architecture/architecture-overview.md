# AMK Technologies Enterprise Architecture

## 1. Architectural Vision

**AMK Enterprise Cybersecurity Lab** models **AMK Technologies**, a medium-sized organisation with departmental zones, centralized identity management, internal application/file/database services, stateful perimeter and inter-zone firewalling, security monitoring, and controlled offensive/defensive validation.

The architecture is implemented in stages so component roles, dependencies, and failure modes remain clear.

## 2. Logical Layers & Core Systems

### Network & Perimeter Layer (OPNsense)

- Central routing, outbound NAT, initial DHCP services, DNS integration, VPN, and stateful firewall enforcement.
- Enforces segmentation and access control between the six internal zones.
- Initial VirtualBox design: WAN on NAT plus six distinct VirtualBox Internal Networks. The six zone identifiers are logical IDs at this stage; no 802.1Q trunk is configured.

### Identity & Windows Infrastructure Layer (Windows Server 2025 & Windows 11)

- Provides AD DS, AD-integrated DNS, OUs for IT, HR, Finance, Operations, and Management, RBAC, GPOs, Windows Firewall, PowerShell administration, and security auditing.
- Windows 11 is the domain-joined client endpoint for validating authentication, group membership, GPO enforcement, and service access.
- Windows Server DHCP is deferred. OPNsense is the initial DHCP authority; a later scope migration may be used to practice Windows DHCP administration.
- Active Directory is a directory service, not a relational SQL database.

### Linux & Relational Database Layer (Ubuntu Server & MariaDB)

- Ubuntu Server hosts OpenSSH (key-based authentication), SFTP, Nginx, Samba, UFW/host firewalling, logging, and scheduled backups/maintenance.
- MariaDB hosts the relational `amk_corporate` database and demonstrates relational modeling, joins, indexing, least-privilege roles, backup/recovery, and SQL injection defenses.

### Security Monitoring & Assessment Layer (Wazuh & Kali Linux)

- Wazuh (staged based on hardware headroom) supports centralized event collection, FIM, configuration assessment, vulnerability detection, and alert investigation.
- Kali Linux is used for authorized, scoped assessments against isolated targets, paired with defensive log analysis, remediation, and retesting.

## 3. Simulation vs. Production Enterprise

Running in Oracle VirtualBox on a single laptop simulates enterprise logic, protocols, and workflows, but differs from production infrastructure in hardware redundancy, dedicated switching/routing ASICs, high-availability clustering, physical power/cooling, and scale. These limitations are documented alongside implementation evidence.
