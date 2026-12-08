# Project Scope

## 1. In Scope

This lab simulates **AMK Technologies** across seven sequential phases, using five clean-installed VirtualBox VMs as the starting baseline:
- OPNsense Firewall
- Windows Server 2025
- Ubuntu Server
- Kali Linux
- Windows 11

### Core Technical Scope

- **Networking (`03-infrastructure`):** OPNsense WAN on VirtualBox NAT; six routed security zones using six distinct VirtualBox Internal Networks initially; proposed logical zone IDs 10–60 and subnets `10.10.10.0/24`–`10.10.60.0/24`; DHCP/DNS, NAT, stateful firewall rules, VPN, traffic monitoring, and firewall logging. 802.1Q VLAN trunking is a later evaluation, not the initial deployment.
- **Active Directory & Windows (`04-active-directory`):** AD DS, domain controller setup, AD-integrated DNS, OUs, DHCP administration as a later optional migration, departmental structure, users/groups, RBAC, GPOs, Windows Firewall, PowerShell, auditing, and file/print sharing.
- **Linux Services (`05-linux-services`):** OpenSSH, SFTP, Nginx, Samba, UFW, logging, permissions, service hardening, backups, and optional AD integration.
- **Databases (`06-databases`):** MariaDB and the `amk_corporate` schema, relational modeling, least-privilege roles, SQL injection mitigation, backups, and recovery.
- **Security Monitoring (`07-security-monitoring`):** Resource evaluation and staged Wazuh deployment.
- **Security Testing (`08-security-testing`):** Controlled assessments from Kali against isolated vulnerable targets, with defensive follow-through.
- **Operations & Governance (`09-operations`):** Change records, hardening reviews, access audits, snapshots, independent backups, restore tests, and incident response.

## 2. Staged & Optional Additions

Introduced only when justified and hardware resources permit: isolated vulnerable targets, Wazuh components, a second domain controller, and potentially Security Onion.

## 3. Out of Scope & Boundaries

- No unauthorized scanning, probing, or attacks outside the isolated lab.
- Vulnerable targets are never bridged to the home network (`192.168.1.0/24`) or exposed to the public Internet.
- Do not run every VM and heavy monitoring service simultaneously on the 12 GB laptop.
- VirtualBox simulation is not equivalent to production hardware redundancy or scale.
- Passwords, private keys, API tokens, and sensitive credentials are never committed to GitHub.
