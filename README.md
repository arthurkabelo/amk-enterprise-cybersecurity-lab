# amk-enterprise-cybersecurity-lab
# AMK Enterprise Cybersecurity Lab

Practical infrastructure engineering, systems administration, network security, monitoring, and controlled security testing portfolio simulating **AMK Technologies**—a medium-sized organisation.

Built in **Oracle VirtualBox** on a single laptop (**Intel Core i3-1005G1**, **12 GB RAM**, **Intel UHD** graphics, **~500 GB SSD**) alongside cybersecurity studies at Botho University, this project emphasizes engineering fundamentals, staged VM operation, defensive visibility, and honest documentation of current progress versus planned phases.

---

## Current Status & Environment

- **Current Phase:** Phase 1 — Project Foundation & Architecture (charter, documentation structure, topology/IP planning, VirtualBox networking, baseline snapshots, and initial OPNsense bring-up).
- **Home / Host Network:** `192.168.1.0/24` (`255.255.255.0`) — kept isolated from lab traffic and never exposed to vulnerable test targets.
- **Prepared VirtualBox VMs (Clean Installs):**
  - **OPNsense Firewall:** Routing, NAT, DHCP/DNS, network segmentation/isolation, stateful firewalling, VPN, and logging.
  - **Windows Server 2025:** Active Directory Domain Services (AD DS), AD-integrated DNS, DHCP, OUs, RBAC, Group Policy Objects (GPOs), Windows Firewall, PowerShell, and auditing.
  - **Ubuntu Server:** OpenSSH (key-based auth), SFTP, Nginx, Samba, UFW, logging, backups, service hardening, and **MariaDB** (`amk_corporate`).
  - **Windows 11:** Domain-joined enterprise client workstation for testing authentication, GPOs, RBAC, and internal services.
  - **Kali Linux:** Controlled reconnaissance, scanning, enumeration, vulnerability validation, exploitation testing, and packet analysis.

> **Hardware & Staged Operation Rule:** With **12 GB RAM** and **2 cores / 4 threads**, VMs are **not** all booted simultaneously. Workloads and monitoring tools (such as **Wazuh**, when hardware headroom permits) are staged per phase, and VM snapshots are paired with independent backups and restore tests.

---

## Planned Implementation Phases

1. **Phase 1 — Project Foundation & Architecture:** Charter, requirements, inventory, `diagrams.net` topology, IP/segmentation plan (`10.10.10.0/24`–`10.10.60.0/24` proposed for VLANs 10–60), VirtualBox network setup, baseline snapshots, and GitHub/MkDocs setup.
2. **Phase 2 — Network Infrastructure:** OPNsense WAN/LAN and segment routing, DHCP/DNS, NAT, stateful inter-zone firewall rules, SSH access, and validation with `ping`, `traceroute`, `Nmap`, and `Wireshark`.
3. **Phase 3 — Windows Enterprise Infrastructure:** AD DS promotion, DNS, departmental OUs (IT, HR, Finance, Operations, Management), users/groups, RBAC, GPOs, Windows 11 domain join, auditing, and PowerShell.
4. **Phase 4 — Linux Infrastructure & Databases:** Hardened Ubuntu Server services (SSH/SFTP, Nginx, Samba) and MariaDB (`amk_corporate` schema with least-privilege access, backups, and recovery).
5. **Phase 5 — Security Monitoring:** Resource evaluation and staged Wazuh deployment for Windows/Linux/firewall log collection, FIM, configuration/vulnerability checks, and alert investigation.
6. **Phase 6 — Security Assessment:** Scoped, authorized testing from Kali Linux against isolated targets (e.g., Metasploitable 2 or OWASP Juice Shop), paired with log analysis, remediation, and retesting.
7. **Phase 7 — Enterprise Hardening & Operational Maturity:** Firewall/privilege/AD/Linux/database audits, independent backup and restore testing, incident response procedures, and final assessment.

---

## Repository Structure

```text
amk-enterprise-cybersecurity-lab/
├── README.md
├── mkdocs.yml
├── docs/
│   ├── index.md
│   ├── 01-project/
│   ├── 02-architecture/
│   ├── 03-network-infrastructure/
│   ├── 04-active-directory/
│   ├── 05-linux-services/
│   ├── 06-databases/
│   ├── 07-security-monitoring/
│   ├── 08-security-testing/
│   └── 09-operations/
├── diagrams/
├── configs/
├── scripts/
├── database/
├── tests/
├── evidence/
└── reports/
