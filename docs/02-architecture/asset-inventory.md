# Lab Asset Inventory (Phase 1 Baseline)

> **Status note:** This inventory distinguishes the observed baseline configuration from the intended target design. Do not mark planned network attachments as implemented until verified in VirtualBox and OPNsense.

## 1. Host System

| Asset ID | Name | Specification / Role | Status |
|---|---|---|---|
| `HOST-01` | Primary Laptop | Intel Core i3-1005G1, 12 GB RAM, Intel UHD, ~500 GB SSD, Oracle VirtualBox; home LAN `192.168.1.0/24` | Active host |

## 2. Prepared Virtual Machines — observed baseline

All listed adapters use Intel PRO/1000 MT Desktop virtual NICs.

| VM name (as supplied) | Adapter | Observed attachment | Current meaning |
|---|---:|---|---|
| `opnSense-FW` | 1 | NAT | Candidate WAN adapter |
| `opnSense-FW` | 2 | Internal Network: `intnet` | Only current OPNsense internal-facing network adapter |
| `windows-server-2025` | 1 | Internal Network: `intnet` | Shares one Layer-2 segment with other VMs |
| `ubunu-server` (reported spelling) | 1 | Internal Network: `intnet` | Shares one Layer-2 segment with other VMs; verify actual VM name spelling |
| `windows-client` | 1 | Internal Network: `intnet` | Shares one Layer-2 segment with other VMs |
| `kali-Linux` | 1 | Internal Network: `intnet` | Shares one Layer-2 segment with other VMs |

**Baseline finding:** The four endpoint VMs and OPNsense Adapter 2 currently share the same Internal Network name `intnet`. This is one common Layer-2 segment. It is not the six-zone target design.

## 3. Target VM Placement

| VM | Target attachment | Target zone |
|---|---|---|
| OPNsense Adapter 1 | NAT | WAN |
| OPNsense Adapter 2 | Internal Network `AMK-IT-MGMT` | IT Management |
| OPNsense Adapter 3 | Internal Network `AMK-EMPLOYEES` | Employees |
| OPNsense Adapter 4 | Internal Network `AMK-SERVERS` | Servers |
| OPNsense Adapter 5 | Internal Network `AMK-DMZ` | DMZ |
| OPNsense Adapter 6 | Internal Network `AMK-MONITORING` | Security Monitoring |
| OPNsense Adapter 7 | Internal Network `AMK-SECURITY-LAB` | Isolated Security Lab |
| Windows Server 2025 Adapter 1 | `AMK-SERVERS` | Servers |
| Ubuntu Server Adapter 1 | `AMK-SERVERS` | Servers |
| Windows 11 Adapter 1 | `AMK-EMPLOYEES` | Employees |
| Kali Linux Adapter 1 | `AMK-SECURITY-LAB` | Isolated Security Lab |

No current VM is assigned to the DMZ or monitoring zone. The IT Management zone is reserved for a future management endpoint or jump host. Do not attach an endpoint to an OPNsense zone until the corresponding firewall policy and purpose are documented.

## 4. Staged / Future Assets

- Isolated vulnerable targets (e.g., Metasploitable 2, OWASP Juice Shop): deploy only when needed inside `AMK-SECURITY-LAB`.
- Wazuh monitoring stack: evaluate against available RAM/CPU before deployment.
- Optional second domain controller / Security Onion: deferred unless hardware headroom and project milestones justify them.
