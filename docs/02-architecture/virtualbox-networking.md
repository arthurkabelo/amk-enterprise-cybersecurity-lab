# VirtualBox Networking & VLAN Concepts

## 1. VirtualBox Network Modes

Oracle VirtualBox provides several adapter modes with different Layer 2 and Layer 3 behavior:

| Mode | Connectivity & Scope | AMK Lab Role |
|---|---|---|
| **NAT** | Per-VM outbound connectivity through the host; separate VMs using ordinary NAT are not directly connected by default. | OPNsense WAN only. |
| **NAT Network** | Shared VirtualBox-managed network; attached VMs can communicate and use VirtualBox NAT/DHCP for outbound connectivity. | Not used for the initial AMK internal zones. |
| **Bridged** | Connects a VM NIC to a physical host NIC and places it on the physical network. | Not used for lab interfaces. Never bridge Kali/vulnerable targets to the home LAN. |
| **Host-Only** | Connects the host and attached VMs on a host-only virtual network. | Optional future host-management path; not part of the initial routed topology. |
| **Internal Network** | A named Layer-2 network shared only by VMs configured with the same exact name. It has no direct host or Internet connection. | Authoritative initial method for the six AMK zones; OPNsense provides routing between them. |

## 2. Authoritative AMK Design and Current Host-Side Evidence

The initial deployment uses **one VirtualBox NAT adapter for OPNsense WAN plus six separate VirtualBox Internal Networks** for the six security zones.

It does **not** use a VirtualBox NAT Network for the internal zones. A NAT Network is a different VirtualBox network mode with its own shared NAT gateway and optional DHCP service; using it for the internal zones would introduce a second routing/NAT layer and weaken the clarity of the OPNsense segmentation exercise.

The six zones are separate Layer-2 broadcast domains. The zone IDs 10–60 are **logical zone identifiers only** during this stage. They are not evidence that 802.1Q tagging is configured.

### OPNsense adapter mapping — VirtualBox configuration reported and verified

The owner supplied the output of:

```powershell
& "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" showvminfo "opnSense-FW" | Select-String "NIC [1-7]"
```

| VirtualBox adapter | MAC address | VirtualBox attachment | OPNsense target role | Planned IPv4 |
|---:|---|---|---|---|
| 1 | `08:00:27:D9:B9:23` | NAT | WAN | DHCP from VirtualBox NAT |
| 2 | `08:00:27:FB:A7:3F` | Internal Network `AMK-IT-MGMT` | IT Management | `10.10.10.1/24` |
| 3 | `08:00:27:6B:F0:40` | Internal Network `AMK-EMPLOYEES` | Employees | `10.10.20.1/24` |
| 4 | `08:00:27:A3:8E:8B` | Internal Network `AMK-SERVERS` | Servers | `10.10.30.1/24` |
| 5 | `08:00:27:09:21:17` | Internal Network `AMK-DMZ` | DMZ | `10.10.40.1/24` |
| 6 | `08:00:27:8D:DD:6E` | Internal Network `AMK-MONITORING` | Security Monitoring | `10.10.50.1/24` |
| 7 | `08:00:27:B5:1E:D0` | Internal Network `AMK-SECURITY-LAB` | Isolated Security Lab | `10.10.60.1/24` |

All seven adapters were reported with cable connected and type 82540EM (Intel PRO/1000 MT Desktop). This is host-side VirtualBox evidence. OPNsense console output confirms guest interfaces em0–em6 match these MACs and are assigned WAN/LAN/OPT1–OPT5 respectively. WAN currently receives 10.0.2.15/24 by DHCP; LAN em1 still has 192.168.1.1/24 and OPT1–OPT5 are not yet addressed. The six target gateway addresses remain pending.

**Interface-assignment caveat:** VirtualBox Adapter 2 does not guarantee that OPNsense will call the NIC `em1`, `vtnet1`, or another specific name. NIC naming depends on guest enumeration and driver/model. Match each guest interface to the MAC address shown in OPNsense before assigning WAN/OPT roles. Do not assume interface names from adapter numbers.

### Endpoint adapter mapping — verified

| VM | MAC address | Target Internal Network | Intended zone | Addressing |
|---|---|---|---|---|
| Windows Server 2025 | `08:00:27:EB:9C:CD` | `AMK-SERVERS` | Servers | Static `10.10.30.10/24`, gateway `10.10.30.1`, DNS itself |
| Ubuntu Server | `08:00:27:C4:76:FC` | `AMK-SERVERS` | Servers | Static/reservation `10.10.30.11/24`, gateway `10.10.30.1` |
| Windows 11 client | `08:00:27:D3:61:78` | `AMK-EMPLOYEES` | Employees | DHCP from OPNsense |
| Kali Linux (`kali-linux-2026.2-virtualbox-amd64`) | `08:00:27:5A:87:BC` | `AMK-SECURITY-LAB` | Isolated Security Lab | DHCP or documented static address |

All four endpoint attachments were verified from owner-supplied `VBoxManage showvminfo` output. The shorter `kali-linux` name is a documentation alias; use the full registered name in VirtualBox commands.

## 3. VLAN Tagging, Access Ports, and Trunk Ports

- **802.1Q VLAN tagging:** Inserts a VLAN tag into Ethernet frames so multiple logical Layer-2 networks can share a link.
- **Access port:** Carries one VLAN for an endpoint, usually untagged at the endpoint.
- **Trunk port:** Carries multiple VLANs over one link using 802.1Q tags.
- **AMK initial stage:** Uses six separate VirtualBox Internal Networks and six OPNsense interfaces. No VLAN trunk is configured.
- **Later learning exercise:** Replace the six-interface design with one or more 802.1Q trunks and OPNsense VLAN sub-interfaces where supported. Document the virtual switch/NIC limitations and compare with a physical managed switch.

## 4. Security Boundaries

1. No internal AMK network adapter is bridged to `192.168.1.0/24`.
2. Kali and vulnerable targets remain on `AMK-SECURITY-LAB`; any access to other zones is explicitly authorized and controlled by OPNsense policy.
3. Inter-zone traffic is denied by default and opened only for documented business requirements.
4. Do not enable VirtualBox DHCP on the six Internal Networks. OPNsense is the intended DHCP authority.
5. Keep VirtualBox NAT on OPNsense WAN only; do not attach internal endpoints directly to the NAT adapter.
