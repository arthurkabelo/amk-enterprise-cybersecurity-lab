# Lab Asset Inventory (Phase 1 Baseline)

> **Status:** This inventory records the supplied VirtualBox MAC addresses and distinguishes observed adapter facts from the six-zone target design. MAC addresses identify virtual NICs; they do not prove which named Internal Network is attached. Confirm the attachment names in VirtualBox before treating the mapping as verified.

## 1. Host System

| Asset ID | Name | Specification / Role | Status |
|---|---|---|---|
| HOST-01 | Primary Laptop | Intel Core i3-1005G1, 12 GB RAM, Intel UHD, ~500 GB SSD, Oracle VirtualBox; home LAN `192.168.1.0/24` | Active host |

## 2. Core Virtual Machines — supplied adapter inventory

Virtual NIC model reported: Intel PRO/1000 MT Desktop.

| VM name (reported) | Adapter | MAC address | Attachment reported | Intended target zone |
|---|---:|---|---|---|
| `opnSense-FW` | 1 | `08:00:27:D9:B9:23` | NAT | WAN |
| `opnSense-FW` | 2 | `08:00:27:FB:A7:3F` | Internal Network | IT Management / zone 10 (target mapping) |
| `windows-server-2025` | 1 | `08:00:27:EB:9C:CD` | Internal Network | Servers / zone 30 |
| `ubunu-server` | 1 | `08:00:27:C4:76:FC` | Internal Network | Servers / zone 30 |
| `windows-client` | 1 | `08:00:27:D3:61:78` | Internal Network | Employees / zone 20 |
| `kali-linux` (user-reported current name) | 1 | `08:00:27:5A:87:BC` | Internal Network | Isolated Security Lab / zone 60 |

**MAC address handling:** The colon-separated values above are the same six-byte MAC addresses supplied by the project owner, reformatted for readability. Match them against the VirtualBox Adapter > Advanced > MAC Address field.

**Important outstanding verification:** The supplied data does not include the exact Internal Network name attached to each endpoint, nor the MAC addresses for OPNsense Adapters 3–7. It therefore does not yet prove that all six target zones are connected to OPNsense. The supplied OPNsense inventory identifies only Adapter 1 (NAT) and Adapter 2 (Internal Network).

## 3. Additional VM Found in VBoxManage Evidence

The committed `VBoxManage list VMs.txt` also lists `android-Client`. This VM is not currently one of the five core project VMs and has no supplied MAC address or approved zone assignment.

Do not connect it to the IT Management zone or any other zone by assumption. Either document it as an auxiliary test endpoint with a deliberate zone assignment, or leave it powered off/disconnected from the lab until its role is defined.

The same committed VBoxManage output lists Kali as `kali-linux-2026.2-virtualbox-amd64`, while the project owner now reports the chosen VM name as `kali-linux`. Re-run `VBoxManage list vms` and replace the evidence file with current output to resolve this discrepancy.

## 4. Target OPNsense Adapter Mapping

| VirtualBox adapter | MAC address | Target Internal Network | Zone | Gateway |
|---:|---|---|---|---|
| 1 | `08:00:27:D9:B9:23` | NAT | WAN | DHCP from VirtualBox NAT |
| 2 | `08:00:27:FB:A7:3F` | `AMK-IT-MGMT` | IT Management (10) | `10.10.10.1/24` |
| 3 | Pending | `AMK-EMPLOYEES` | Employees (20) | `10.10.20.1/24` |
| 4 | Pending | `AMK-SERVERS` | Servers (30) | `10.10.30.1/24` |
| 5 | Pending | `AMK-DMZ` | DMZ (40) | `10.10.40.1/24` |
| 6 | Pending | `AMK-MONITORING` | Security Monitoring (50) | `10.10.50.1/24` |
| 7 | Pending | `AMK-SECURITY-LAB` | Isolated Security Lab (60) | `10.10.60.1/24` |

Adapters 3–7 and their MAC addresses must be added in VirtualBox while OPNsense is powered off. The target endpoint attachments are:

| Endpoint | Target Internal Network | Zone |
|---|---|---|
| Windows Server 2025 | `AMK-SERVERS` | Servers |
| Ubuntu Server | `AMK-SERVERS` | Servers |
| Windows 11 | `AMK-EMPLOYEES` | Employees |
| Kali Linux | `AMK-SECURITY-LAB` | Isolated Security Lab |

No current endpoint is assigned to DMZ or Security Monitoring. IT Management is reserved until a management endpoint is deliberately assigned.

## 5. Staged / Future Assets

- Android client: auxiliary VM; role, MAC, and zone assignment pending.
- Isolated vulnerable targets (e.g., Metasploitable 2, OWASP Juice Shop): deploy only when needed inside `AMK-SECURITY-LAB`.
- Wazuh monitoring stack: evaluate against available RAM/CPU before deployment.
- Optional second domain controller / Security Onion: deferred unless hardware headroom and project milestones justify them.
