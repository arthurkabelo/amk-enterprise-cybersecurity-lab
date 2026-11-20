# Project Objectives

## 1. Core Purpose
The **AMK Enterprise Cybersecurity Lab** is designed to build practical, end-to-end competence in enterprise infrastructure engineering, systems administration, network security, monitoring, and controlled offensive testing—simulated for **AMK Technologies**.

Rather than treating tools as isolated one-off exercises, each component is planned, configured, validated, hardened, documented, and tied back to real-world operational and security principles.

## 2. Technical & Engineering Objectives
- **Network & Firewall Engineering:** Design and deploy routing, subnetting, network segmentation, NAT, DHCP/DNS integration, stateful firewall policies, traffic/firewall logging, and VPN connectivity using **OPNsense** within VirtualBox constraints.
- **Windows Enterprise & Identity Administration:** Deploy **Windows Server 2025** with Active Directory Domain Services (AD DS), AD-integrated DNS, OUs, RBAC, Group Policy Objects (GPOs), Windows Firewall, PowerShell administration, and auditing, validated with a domain-joined **Windows 11** client.
- **Linux Infrastructure & Services:** Administer **Ubuntu Server** with hardened SSH key authentication, SFTP, Nginx, Samba, UFW/host firewalling, logging, permissions/ownership, scheduled maintenance, and optional AD integration.
- **Relational Database Administration:** Design and manage the **`amk_corporate`** database in **MariaDB** (covering tables such as `Employees`, `Departments`, `Assets`, `Applications`, `Access_Logs`, and `Tickets`), enforcing least-privilege access, keys/joins/indexing, backup/recovery, and SQL injection defenses.
- **Security Monitoring & Incident Analysis:** Evaluate resource feasibility and deploy **Wazuh** (where hardware allows) to collect Windows/Linux events, firewall logs, file integrity data, and configuration/vulnerability findings—and investigate alerts and incidents.
- **Controlled Offensive & Defensive Validation:** Use **Kali Linux** against isolated targets (such as Metasploitable 2 or OWASP Juice Shop) following a structured 9-step assessment workflow, then trace root causes, logs, detections, remediations, and retests.

## 3. Professional & Portfolio Objectives
- **Deep Conceptual Understanding:** For every major technology, understand why it exists, what problem it solves, how it works internally, how it interacts with other components, how enterprises run it in production, what weaknesses it introduces, and how to validate, troubleshoot, and secure it.
- **Operational Discipline:** Apply change records, baseline VM snapshots, independent backups and restoration testing, least privilege, and defense in depth.
- **Portfolio-Grade Documentation:** Maintain clean Markdown documentation in GitHub (`amk-enterprise-cybersecurity-lab`) published with **MkDocs Material**, paired with **diagrams.net** diagrams, sanitized configs/scripts/SQL, test evidence, reports, and selected **YouTube** demonstrations.

## 4. Alignment with Project Success Criteria
Progress toward these objectives is measured against actual implemented evidence across the 15 success criteria in the [Project Charter](project-charter.md):
1. Network architecture, segmentation, and OPNsense firewall policies tested and verified.
2. Windows Server 2025 AD DS, DNS, OUs, RBAC, auditing, and GPOs working with Windows 11 joined.
3. Hardened Ubuntu Server services and least-privilege MariaDB (`amk_corporate`) operational.
4. Security monitoring and log collection supporting alert investigation and incident records.
5. Controlled penetration tests executed, analyzed defensively, remediated, retested, and reported.
6. Independent backups and restoration tested, with secret-free GitHub/MkDocs documentation complete.
