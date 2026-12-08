# Project Charter: AMK Enterprise Cybersecurity Lab

## 1. Project Overview

The **AMK Enterprise Cybersecurity Lab** is a long-term infrastructure engineering and cybersecurity laboratory simulating the IT environment of a medium-sized organisation. It focuses on designing, deploying, configuring, securing, monitoring, testing, troubleshooting, and documenting an interconnected enterprise environment.

## 2. Business Scenario

The lab models **AMK Technologies**, a fictional medium-sized organisation with IT, Human Resources, Finance, Operations, and Management departments. The environment supports centralized identity and access management, internal services, network segmentation, centralized monitoring, and controlled security validation.

## 3. Objectives

- Build a coherent architecture connecting routing/firewalling, identity, Linux/database workloads, endpoints, monitoring, and security testing.
- Learn operational systems engineering and apply change control, snapshots, independent backups, and restoration testing.
- Connect authorized offensive testing with defensive log analysis and remediation.
- Produce portfolio-grade documentation, diagrams, sanitized configurations, and test evidence.

## 4. Scope

### In Scope

- **Network Infrastructure (OPNsense):** WAN via VirtualBox NAT; six routed zones using six separate VirtualBox Internal Networks initially; proposed logical zone IDs 10–60 and subnets `10.10.10.0/24`–`10.10.60.0/24`; DHCP, DNS integration, NAT, firewall rules, VPN, traffic monitoring, and logging. 802.1Q VLAN trunking is a later learning exercise.
- **Windows Enterprise Infrastructure:** AD DS, AD-integrated DNS, OUs, users/groups, RBAC, GPOs, Windows Firewall, PowerShell, auditing, and file/print services. Windows DHCP is a later optional scope-migration exercise.
- **Linux Infrastructure:** OpenSSH/SFTP, Nginx, Samba, UFW, logging, permissions, hardening, backups, and optional AD integration.
- **Database Infrastructure:** MariaDB relational schema `amk_corporate`, least-privilege roles, SQL injection defenses, backup and recovery.
- **Security Monitoring:** Evaluate and stage Wazuh for event collection, FIM, configuration assessment, and alert investigation.
- **Offensive Security:** Authorized assessments from Kali against isolated targets, paired with defensive log analysis and remediation.

### Out of Scope / Guardrails

- Unauthorized testing outside the isolated lab.
- Exposing vulnerable targets to home/public networks.
- Running the entire multi-VM stack and heavy monitoring tools simultaneously on constrained laptop hardware.
- Treating VirtualBox simulation as equivalent to production hardware.

## 5. Prepared Virtual Machines

| Virtual Machine | Primary Purpose |
|---|---|
| OPNsense Firewall | Routing, NAT, DHCP, firewall segmentation, DNS integration, VPN, logging |
| Windows Server 2025 | AD DS, AD-integrated DNS, later optional DHCP, OUs, GPOs, identity/access management, auditing |
| Ubuntu Server | SSH/SFTP, Nginx, Samba, MariaDB, logging, backups, hardening |
| Windows 11 | Enterprise client endpoint and domain/GPO validation |
| Kali Linux | Controlled reconnaissance, scanning, vulnerability validation, exploitation testing, packet analysis |

## 6. Network Architecture

The authoritative initial design is one OPNsense WAN adapter on VirtualBox NAT and six internal-facing OPNsense adapters, each connected to a distinct VirtualBox Internal Network: `AMK-IT-MGMT`, `AMK-EMPLOYEES`, `AMK-SERVERS`, `AMK-DMZ`, `AMK-MONITORING`, and `AMK-SECURITY-LAB`.

The corresponding logical zone IDs and subnets are 10/`10.10.10.0/24`, 20/`10.10.20.0/24`, 30/`10.10.30.0/24`, 40/`10.10.40.0/24`, 50/`10.10.50.0/24`, and 60/`10.10.60.0/24`. These are separate Layer-2 networks, not an 802.1Q trunk. See [Network Topology & IP Plan](../02-architecture/network-topology-and-ip-plan.md).

## 7. DHCP and DNS Design

OPNsense provides initial DHCP scopes and routing/firewall enforcement. Windows Server 2025 provides AD-integrated DNS after domain services are deployed. Windows DHCP is not enabled initially; selected scopes may be migrated later as a separate exercise. DNS forwarding must avoid loops between OPNsense and Windows DNS.

## 8. Constraints

- Intel Core i3-1005G1 (2 cores / 4 threads); allocate vCPU conservatively.
- 12 GB RAM; run VMs in stages and evaluate monitoring stack capacity.
- Intel UHD integrated graphics.
- ~500 GB SSD; monitor disk/snapshot growth.
- Oracle VirtualBox networking constraints.
- Student/self-funded environment; prioritize free/open-source tools.

## 9. Deliverables

- GitHub repository and MkDocs Material documentation.
- Editable diagrams.net sources and rendered diagrams.
- Sanitized configurations, scripts, SQL, tests, evidence, and reports.
- Snapshot records, independent backups, and restoration test evidence.

## 10. Success Criteria

1. Network topology, IP plan, segmentation, and OPNsense firewall policies work and pass endpoint/security-lab tests.
2. Windows Server 2025 AD DS, DNS, OUs, RBAC, auditing, and GPOs work with a domain-joined Windows 11 client.
3. Ubuntu Server delivers hardened services and MariaDB `amk_corporate` operates with least-privilege access.
4. Security monitoring and firewall/system logs support alert investigation and incident documentation.
5. Controlled penetration tests are executed, analyzed defensively, remediated, retested, and reported.
6. Independent backups and restoration are tested, with secret-free GitHub/MkDocs documentation complete.
