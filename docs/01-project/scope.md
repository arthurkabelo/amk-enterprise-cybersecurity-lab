# Project Scope

## 1. In Scope
This lab simulates **AMK Technologies** across seven sequential phases (Phase 1 Foundation through Phase 7 Hardening & Operational Maturity), using five clean-installed VirtualBox virtual machines as the starting baseline:
- **OPNsense Firewall**
- **Windows Server 2025**
- **Ubuntu Server**
- **Kali Linux**
- **Windows 11**

### Core Technical Scope
- **Networking (`03-network-infrastructure`):** WAN/LAN setup, routing, subnetting, proposed network zones (`10.10.10.0/24`–`10.10.60.0/24` for VLANs 10–60), VirtualBox Internal Networks initially (with 802.1Q VLAN trunking evaluated later where appropriate), DHCP, DNS integration, NAT, stateful firewall rules, VPN, traffic monitoring, and firewall logging.
- **Active Directory & Windows (`04-active-directory`):** AD DS, domain controller setup, AD-integrated DNS, DHCP, OUs, departmental structure (IT, Human Resources, Finance, Operations, Management), users/groups, RBAC, GPOs, Windows Firewall, PowerShell administration, event logging/auditing, and file/print sharing.
- **Linux Services (`05-linux-services`):** OpenSSH (key-based auth), SFTP, Nginx, Samba, UFW/host firewalling, system logging, permissions/ownership, user/group management, service hardening, scheduled maintenance, backups, and optional AD integration.
- **Databases (`06-databases`):** MariaDB and the `amk_corporate` schema (`Employees`, `Departments`, `Assets`, `Applications`, `Access_Logs`, `Tickets`), relational modeling, queries/joins/indexes, users/roles/privileges, authentication vs. authorization vs. application-level access control, SQL injection mitigation, backups, and recovery.
- **Security Monitoring (`07-security-monitoring`):** Resource evaluation and staged Wazuh deployment (agents, Windows/Linux logs, FIM, SCA, vulnerability detection, alert investigation, correlation, reporting, and OPNsense log forwarding).
- **Security Testing (`08-security-testing`):** Controlled assessments from Kali Linux against isolated vulnerable targets (e.g., Metasploitable 2, OWASP Juice Shop) using a 9-step methodology and full defensive follow-through.
- **Operations & Governance (`09-operations`):** Change records, hardening reviews, access/privilege audits, VM snapshots plus independent backups and restore tests, and incident response procedures.

## 2. Staged & Optional Additions
Introduced only when a clear architectural or learning need exists and hardware resources permit:
- Isolated vulnerable target VMs in a dedicated isolated segment.
- **Wazuh** components staged according to available RAM/CPU headroom.
- A second Windows Domain Controller (for replication/redundancy testing).
- **Security Onion** (only if later justified and feasible on host hardware).

## 3. Out of Scope & Boundaries
- **No Unauthorized or Exposed Testing:** Never scan, probe, or attack networks/systems outside the lab, and never expose vulnerable targets to the home network (`192.168.1.0/24`) or the internet.
- **No All-at-Once VM Sprawl:** Do not run every VM and heavy monitoring service simultaneously on a 12 GB laptop.
- **Simulation vs. Production:** VirtualBox networking and single-host virtualization simulate enterprise concepts; they do not replicate physical data-center redundancy, hardware switching ASICs, or production scale.
- **No Secrets in Version Control:** Passwords, private keys, API tokens, and sensitive credentials are never committed to GitHub.
