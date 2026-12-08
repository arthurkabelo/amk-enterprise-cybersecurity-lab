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

## 2. Authoritative AMK Design

The initial deployment uses **one VirtualBox NAT adapter for OPNsense WAN plus six separate VirtualBox Internal Networks** for the six security zones.

It does **not** use a VirtualBox NAT Network for the internal zones. A NAT Network is a different VirtualBox network mode with its own shared NAT gateway and optional DHCP service; using it for the internal zones would introduce a second routing/NAT layer and weaken the clarity of the OPNsense segmentation exercise.

The six zones are separate Layer-2 broadcast domains. The VLAN IDs in the IP plan are **logical zone identifiers only** during this stage. They are not evidence that 802.1Q tagging is configured.

### OPNsense adapter mapping — target configuration

| VirtualBox adapter | VirtualBox attachment | Internal Network name | OPNsense role | IPv4 address |
|---:|---|---|---|---|
| 1 | NAT | — | WAN | DHCP from VirtualBox NAT |
| 2 | Internal Network | `AMK-IT-MGMT` | IT management | `10.10.10.1/24` |
| 3 | Internal Network | `AMK-EMPLOYEES` | Employees | `10.10.20.1/24` |
| 4 | Internal Network | `AMK-SERVERS` | Servers | `10.10.30.1/24` |
| 5 | Internal Network | `AMK-DMZ` | DMZ | `10.10.40.1/24` |
| 6 | Internal Network | `AMK-MONITORING` | Security monitoring | `10.10.50.1/24` |
| 7 | Internal Network | `AMK-SECURITY-LAB` | Isolated security lab | `10.10.60.1/24` |

VirtualBox supports up to eight network adapters per VM, so seven adapters are within the platform limit. Configure the adapters while OPNsense is powered off.

**Important interface-assignment caveat:** VirtualBox Adapter 2 does not guarantee that OPNsense will call the NIC `em1`, `vtnet1`, or another specific name. NIC naming depends on the virtual NIC model and guest enumeration. Record each adapter's MAC address in VirtualBox, then map the MAC to the interface shown by the OPNsense console before assigning WAN/OPT interfaces. Do not assume interface names from adapter numbers.

### Endpoint adapter mapping — target configuration

| VM | Adapter 1 attachment | Intended zone | Addressing |
|---|---|---|---|
| OPNsense Firewall | NAT | WAN | VirtualBox NAT DHCP |
| Windows Server 2025 | Internal Network `AMK-SERVERS` | Servers | Static `10.10.30.10/24`, gateway `10.10.30.1`, DNS itself |
| Ubuntu Server | Internal Network `AMK-SERVERS` | Servers | Static reservation or static `10.10.30.11/24`, gateway `10.10.30.1`, DNS `10.10.30.10` after AD DNS is deployed |
| Windows 11 client | Internal Network `AMK-EMPLOYEES` | Employees | DHCP from OPNsense; AD DNS `10.10.30.10` after domain services are deployed |
| Kali Linux | Internal Network `AMK-SECURITY-LAB` | Isolated Security Lab | DHCP from OPNsense or a documented static address |

These are **target attachments**, not a statement that the current VM adapters have already been changed. The current baseline configuration is recorded in the asset inventory and must be migrated deliberately.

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
