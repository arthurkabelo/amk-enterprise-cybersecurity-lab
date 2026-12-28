# Lab Asset Inventory (Phase 1 Baseline)

> **Status:** The OPNsense VirtualBox adapter-to-network mapping below is verified against the owner's supplied `VBoxManage showvminfo` output. This verifies VirtualBox attachment settings and MAC addresses, not OPNsense guest interface assignment or Layer-3 configuration.

## 1. Host System

| Asset ID | Name | Specification / Role | Status |
|---|---|---|---|
| HOST-01 | Primary Laptop | Intel Core i3-1005G1, 12 GB RAM, Intel UHD, ~500 GB SSD, Oracle VirtualBox; home LAN `192.168.1.0/24` | Active host |

## 2. Core Virtual Machines

| VM name | Primary purpose |
|---|---|
| `opnSense-FW` | WAN edge, routing, DHCP, NAT and inter-zone firewall |
| `windows-server-2025` | AD DS, DNS and Windows enterprise services |
| `ubuntu-server` | Linux infrastructure and application services |
| `windows-client` | Employee endpoint and domain/GPO validation |
| `kali-linux` | Authorized security testing in the isolated security lab |

## 3. Verified OPNsense VirtualBox Adapter Inventory

Virtual NIC model: Intel PRO/1000 MT Desktop (82540EM). The adapter numbers, MAC addresses, attachment types and exact Internal Network names below were supplied from `VBoxManage showvminfo "opnSense-FW"`.

| Adapter | MAC address | VirtualBox attachment | Zone / role | Planned IPv4 |
|---:|---|---|---|---|
| 1 | `08:00:27:D9:B9:23` | NAT | WAN | DHCP from VirtualBox NAT |
| 2 | `08:00:27:FB:A7:3F` | Internal Network `AMK-IT-MGMT` | IT Management (10) | `10.10.10.1/24` |
| 3 | `08:00:27:6B:F0:40` | Internal Network `AMK-EMPLOYEES` | Employees (20) | `10.10.20.1/24` |
| 4 | `08:00:27:A3:8E:8B` | Internal Network `AMK-SERVERS` | Servers (30) | `10.10.30.1/24` |
| 5 | `08:00:27:09:21:17` | Internal Network `AMK-DMZ` | DMZ (40) | `10.10.40.1/24` |
| 6 | `08:00:27:8D:DD:6E` | Internal Network `AMK-MONITORING` | Security Monitoring (50) | `10.10.50.1/24` |
| 7 | `08:00:27:B5:1E:D0` | Internal Network `AMK-SECURITY-LAB` | Isolated Security Lab (60) | `10.10.60.1/24` |

All seven OPNsense adapters were reported with cable connected. The MAC addresses are formatted with colons for readability; the original VirtualBox output omits the colons.

## 4. Endpoint Virtual NIC Inventory

The following endpoint MAC addresses were supplied earlier. Their intended zones are documented, but the latest OPNsense output does not prove each endpoint's actual Internal Network attachment. Verify each endpoint with `VBoxManage showvminfo "<VM name>"` before recording its attachment as verified.

| VM | Adapter | MAC address | Intended Internal Network | Status |
|---|---:|---|---|---|
| `windows-server-2025` | 1 | `08:00:27:EB:9C:CD` | `AMK-SERVERS` | Intended; endpoint attachment requires verification |
| `ubuntu-server` | 1 | `08:00:27:C4:76:FC` | `AMK-SERVERS` | Intended; endpoint attachment requires verification |
| `windows-client` | 1 | `08:00:27:D3:61:78` | `AMK-EMPLOYEES` | Intended; endpoint attachment requires verification |
| `kali-linux` | 1 | `08:00:27:5A:87:BC` | `AMK-SECURITY-LAB` | Intended; endpoint attachment requires verification |

No endpoint is currently assigned to the IT Management, DMZ or Security Monitoring zones. These zones remain available for future dedicated management, DMZ and monitoring workloads.

## 5. Additional VM

The committed `VBoxManage list VMs.txt` also lists `android-Client`. It is an auxiliary VM, not one of the five core Phase 1 VMs. Its MAC address, purpose and zone assignment are not documented. Keep it disconnected from the lab until a role and zone are deliberately approved.

The current committed VM inventory lists `ubuntu-server` and `kali-linux`. These names supersede older references to `ubunu-server` and `kali-linux-2026.2-virtualbox-amd64`.

## 6. Phase 1 / Phase 2 Boundary

**Verified in Phase 1 from supplied host-side evidence:**
- OPNsense has seven configured VirtualBox NICs.
- Adapter 1 is NAT.
- Adapters 2–7 are attached to the six exact named Internal Networks.
- MAC addresses and cable-connected status are recorded for all seven OPNsense NICs.

**Still to be implemented and verified in Phase 2:**
- Map each VirtualBox NIC MAC to its actual OPNsense guest interface name.
- Assign WAN and the six OPT/LAN interface roles.
- Configure the six gateway IP addresses.
- Configure DHCP, DNS, NAT and firewall policy.
- Verify endpoint attachments and end-to-end segmentation.

A VirtualBox attachment is not proof of a configured OPNsense interface or working routed network.
