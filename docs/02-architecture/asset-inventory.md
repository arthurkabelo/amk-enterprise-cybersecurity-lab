# Lab Asset Inventory (Phase 1 Baseline)

> **Status Note:** This inventory reflects the initial baseline environment before full service rollout. Do not mark components as configured or tested until verified with evidence.

## 1. Host System
| Asset ID | Name | Specification / Role | Status |
| :--- | :--- | :--- | :--- |
| `HOST-01` | Primary Laptop | Intel Core i3-1005G1, 12 GB RAM, Intel UHD, ~500 GB SSD, Oracle VirtualBox; home LAN `192.168.1.0/24` | Active Host |

## 2. Prepared Virtual Machines (Clean Installs)
| Asset ID | VM Name | Intended Role | Resource & Network Notes | Status |
| :--- | :--- | :--- | :--- | :--- |
| `VM-FW-01` | OPNsense Firewall | Routing, NAT, DHCP/DNS, segmentation, stateful firewalling, VPN, logging | Allocate modest RAM/vCPU; WAN via NAT, internal segments via Internal Networks | Clean Install (Pending Config) |
| `VM-AD-01` | Windows Server 2025 | AD DS, AD-integrated DNS, DHCP, OUs, RBAC, GPOs, Windows Firewall, auditing | Power on in stages with sufficient RAM headroom; connect to planned server/management segment | Clean Install (Pending Config) |
| `VM-LNX-01` | Ubuntu Server | OpenSSH/SSH keys, SFTP, Nginx, Samba, UFW, logging, MariaDB (`amk_corporate`), backups | Size RAM/vCPU conservatively; connect to planned server segment | Clean Install (Pending Config) |
| `VM-CL-01` | Windows 11 | Domain-joined enterprise client workstation for testing auth, GPOs, RBAC, internal services | Power on during client/AD/service testing; keep RAM allocation realistic on 12 GB host | Clean Install (Pending Config) |
| `VM-ATK-01` | Kali Linux | Controlled recon, scanning, enumeration, vulnerability validation, exploitation, packet analysis | Keep strictly isolated on authorized lab segments; never bridge to `192.168.1.0/24` | Clean Install (Pending Config) |

## 3. Staged / Future Assets (Not Yet Deployed)
- **Isolated Vulnerable Targets** (e.g., Metasploitable 2, OWASP Juice Shop): Deployed only when needed inside an isolated testing network.
- **Wazuh Monitoring Stack**: Evaluated against remaining RAM/CPU budget before deployment.
- **Optional Second Domain Controller / Security Onion**: Deferred unless hardware headroom and project milestones justify them.
