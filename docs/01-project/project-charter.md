# Project Charter: AMK Enterprise Cybersecurity Lab

## 1. Project Overview
The **AMK Enterprise Cybersecurity Lab** is a long-term, practical infrastructure engineering and cybersecurity laboratory designed to simulate the IT environment of a medium-sized organisation. Rather than treating tools or operating systems as isolated tutorials, the lab focuses on designing, deploying, configuring, securing, monitoring, testing, troubleshooting, and documenting an interconnected enterprise environment.

Developed alongside Cybersecurity programme at Botho University Botswana, this project serves both as a structured hands-on learning environment and as a technical portfolio demonstrating real-world systems administration, networking, defensive engineering, and controlled offensive security skills.

## 2. Business Scenario
The lab models **AMK Technologies**, a fictional medium-sized organisation operating internal business services and departmental workflows across functional units such as:
- **IT**
- **Human Resources (HR)**
- **Finance**
- **Operations**
- **Management**

The environment supports centralized identity and access management, internal file and web/database services, network segmentation and firewall enforcement, centralized security monitoring, and structured incident/vulnerability workflows all within a safe, isolated virtual lab.

## 3. Objectives
- **Build a coherent enterprise architecture:** Connect network routing/firewalling, identity services, Linux/database workloads, client endpoints, security monitoring, and security testing into a unified lab.
- **Learn operations:** Understand why technologies exist, how they work internally, how they interact, how they fail, and how to configure, validate, and secure them.
- **Apply disciplines:** Practice changing records, baseline snapshots, independent backups and restoration testing, least privilege, and defense in depth.
- **Connect offense and defense:** Execute authorized security assessments from Kali Linux and trace their root causes, logs, detections, and remediations across the infrastructure.
- **Produce portfolio-grade documentation:** Maintain version-controlled Markdown documentation (published via MkDocs Material), diagrams, configurations, scripts, and test evidence.

## 4. Scope

### In Scope (Core & Staged)
- **Network Infrastructure (OPNsense):** WAN/LAN setup, routing, subnetting, network segmentation (proposed VLANs 10–60 mapped to `10.10.10.0/24`–`10.10.60.0/24` via VirtualBox Internal Networks initially, with 802.1Q VLANs evaluated where appropriate), DHCP, DNS integration, NAT, stateful firewall rules, VPN connectivity, traffic monitoring, and firewall logging.
- **Windows Enterprise Infrastructure (Windows Server 2025 & Windows 11):** AD DS, domain controller promotion, AD-integrated DNS, DHCP, OUs, users/groups, RBAC, Group Policy Objects (GPOs), Windows Firewall, PowerShell administration, event logging/auditing, and file/print sharing.
- **Linux Enterprise Infrastructure (Ubuntu Server):** OpenSSH and SSH key authentication, SFTP, Nginx, Samba, UFW/host firewalling, system logging, file permissions/ownership, user/group management, service hardening, scheduled maintenance, backups, and optional AD integration.
- **Database Infrastructure (MariaDB):** Relational schema design (`amk_corporate` with tables such as `Employees`, `Departments`, `Assets`, `Applications`, `Access_Logs`, and `Tickets`), primary/foreign keys, SQL queries/joins/indexing, users/roles/least-privilege access, authentication vs. authorization vs. application-level access control, SQL injection defense, backups, and recovery.
- **Security Monitoring & Logging:** Evaluation of Wazuh resource requirements and staged deployment for endpoint agents, Windows/Linux log collection, File Integrity Monitoring (FIM), configuration assessment, vulnerability detection, alert investigation, and OPNsense log forwarding.
- **Offensive Security & Penetration Testing (Kali Linux):** Controlled assessments against isolated targets (such as Metasploitable 2 or OWASP Juice Shop) following a 9-step methodology paired with defensive log analysis and remediation.

### Out of Scope / Guardrails
- Unauthorized scanning, probing, or attacks against systems outside the isolated lab or exposed to home/public networks.
- Running the entire multi-VM stack and heavy monitoring tools simultaneously on constrained laptop hardware.
- Treating VirtualBox simulation as equivalent to production enterprise hardware without noting differences.

## 5. Architecture

### Prepared VirtualBox Virtual Machines
| Virtual Machine         | Primary Purpose                                                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| **OPNsense Firewall**   | Routing, firewalling, NAT, DHCP/DNS, network segmentation/isolation, VPN, and traffic/firewall logging                         |
| **Windows Server 2025** | Active Directory Domain Services (AD DS), AD-integrated DNS, DHCP, OUs, GPOs, identity/access management, and Windows auditing |
| **Ubuntu Server**       | Internal Linux services (OpenSSH/SFTP, Nginx, Samba, MariaDB), host firewalling, logging, backups, and service hardening       |
| **Windows 11**          | Domain-joined enterprise client workstation for testing authentication, GPOs, RBAC, and internal services                      |
| **Kali Linux**          | Controlled reconnaissance, scanning, enumeration, vulnerability validation, exploitation testing, and traffic analysis         |

### Staged / Optional Additions
- **Isolated Vulnerable Targets:** Deployed only when needed in an isolated network segment (e.g., Metasploitable 2, OWASP Juice Shop).
- **Security Monitoring (Wazuh):** Evaluated and deployed when memory/CPU headroom supports it; **Security Onion** is only a later optional consideration if justified and feasible.
- **Additional Domain Controller:** Optional later addition to explore replication and redundancy if hardware resources allow.

## 6. Security Objectives
- **Least Privilege & RBAC:** Restrict user, administrative, Linux, and database (`MariaDB`) privileges strictly to job/service requirements.
- **Defense in Depth & Segmentation:** Combine network isolation, stateful OPNsense firewall rules, host firewalls (Windows Firewall / UFW), and hardened service configurations.
- **Secure Authentication & Hardening:** Enforce strong authentication (including SSH keys), reduce attack surface by disabling unnecessary services, and apply updates/hardening baselines.
- **Auditing & Incident Response:** Enable Windows, Linux, database, and firewall logging, trace events, document investigations and remediations.
- **Safe Lab Hygiene:** Keep vulnerable/test systems strictly isolated from external networks.

## 7. Constraints
- **CPU:** Intel Core i3-1005G1 (limited cores/threads; requires conservative vCPU allocation and avoiding heavy concurrent workloads).
- **RAM:** 12 GB total system RAM (host OS + VirtualBox overhead limits concurrent VMs; requires staged VM startup, careful RAM sizing, and realistic evaluation of memory-heavy monitoring tools).
- **GPU:** Intel UHD integrated graphics (keep VM display/acceleration settings modest).
- **Storage:** ~500 GB SSD (requires lean disk sizing, snapshot cleanup, and avoiding bloated/unnecessary VMs).
- **Virtualization Platform:** Oracle VirtualBox (requires designing around VirtualBox networking modes—NAT, NAT Network, Bridged, Host-Only, Internal Network—and 802.1Q VLAN behavior).
- **Budget:** Student/self-funded lab environment (favor open-source/free/evaluation software and efficient resource use).

## 8. Deliverables
- **Repository & Documentation Site:** GitHub repository (`amk-enterprise-cybersecurity-lab`) structured with Markdown docs and **MkDocs Material**.
- **Diagrams:** Architecture and network topology diagrams created in **diagrams.net** (`diagrams/`).
- **Configurations, Scripts & SQL:** Sanitized configuration files (`configs/`), automation/admin scripts (`scripts/`), and database schemas/queries (`database/`).
- **Testing, Evidence & Reports:** Validation results, troubleshooting notes, sanitized test evidence (`evidence/`), vulnerability/incident/remediation reports (`reports/`), and **YouTube** technical walkthroughs/demonstrations where appropriate.

## 9. Success Criteria
The project succeeds when demonstrated by verifiable lab work and documentation that:
1. The enterprise network topology, IP plan, segmentation, and OPNsense firewall policies work and pass Kali/endpoint access tests.
2. Windows Server 2025 runs AD DS, DNS, OUs, RBAC, auditing, and GPOs with Windows 11 domain-joined and policy-enforced.
3. Ubuntu Server delivers hardened services (SSH/SFTP, Nginx, Samba) and hosts MariaDB (`amk_corporate`) with least-privilege access.
4. Security monitoring (Wazuh) and firewall/system logs support alert investigation and incident documentation.
5. Controlled penetration tests on isolated targets are executed, analyzed defensively, remediated, retested, and reported.
6. Backup, snapshot, and restoration procedures are tested and verified, with complete, secret-free documentation published in GitHub/MkDocs.v
