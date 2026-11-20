# AMK Technologies Enterprise Architecture

## 1. Architectural Vision
**AMK Enterprise Cybersecurity Lab** models **AMK Technologies**, a medium-sized organisation structured around departmental zones, centralized identity management, internal application/file/database services, stateful network perimeter and inter-zone firewalling, security monitoring, and controlled offensive/defensive validation.

Rather than deploying every service at once, the architecture is designed in layers so each component's role, dependencies, and failure modes are clear.

## 2. Logical Layers & Core Systems

### Network & Perimeter Layer (OPNsense)
- Acts as the central routing, NAT, DHCP/DNS integration, VPN, and stateful firewall enforcement point between the lab's outbound WAN path and internal network segments.
- Enforces segmentation and access control across departmental and functional zones.

### Identity & Windows Infrastructure Layer (Windows Server 2025 & Windows 11)
- Provides Active Directory Domain Services (AD DS), AD-integrated DNS, Organizational Units (OUs) for departments (**IT**, **Human Resources**, **Finance**, **Operations**, **Management**), RBAC, Group Policy Objects (GPOs), Windows Firewall, PowerShell management, and security auditing.
- **Windows 11** serves as a domain-joined enterprise client endpoint for validating authentication, group membership, GPO enforcement, and internal service access.
- *Architectural note:* Active Directory is a directory service (backed by its directory database), not a relational SQL database.

### Linux & Relational Database Layer (Ubuntu Server & MariaDB)
- **Ubuntu Server** hosts internal services such as OpenSSH (key-based authentication), SFTP, Nginx, Samba, UFW/host firewalling, system logging, and scheduled backups/maintenance (with optional Active Directory integration where appropriate).
- **MariaDB** hosts the relational **`amk_corporate`** database (planned tables: `Employees`, `Departments`, `Assets`, `Applications`, `Access_Logs`, `Tickets`) to demonstrate relational modeling, joins, indexing, least-privilege database roles/users, backup/recovery, and SQL injection defenses.

### Security Monitoring & Assessment Layer (Wazuh & Kali Linux)
- **Wazuh** (staged based on hardware headroom) supports centralized event collection (Windows/Linux/firewall logs), File Integrity Monitoring (FIM), configuration assessment, vulnerability detection, and alert investigation.
- **Kali Linux** is used for authorized, scoped assessments against isolated targets (such as Metasploitable 2 or OWASP Juice Shop) paired with defensive log analysis, remediation, and retesting.

## 3. Simulation vs. Production Enterprise
Running in **Oracle VirtualBox** on a single laptop simulates enterprise logic, protocols, and workflows, but differs from production enterprise infrastructure in hardware redundancy, dedicated switching/routing ASICs, high-availability clustering, physical power/cooling, and scale. These differences are documented explicitly alongside every lab implementation.
