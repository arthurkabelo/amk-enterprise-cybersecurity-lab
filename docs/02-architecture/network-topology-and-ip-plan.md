# Network Topology & IP Addressing Plan

## 1. Host & Home Network Baseline

- Physical host/home LAN: `192.168.1.0/24` (`255.255.255.0`).
- The proposed lab space `10.10.0.0/16` does not overlap the home LAN.
- No AMK lab VM is to be bridged to the home LAN. OPNsense WAN uses VirtualBox NAT.

## 2. Authoritative Initial VirtualBox Design

The initial design is **one OPNsense WAN adapter on VirtualBox NAT plus six OPNsense internal-facing adapters**, each attached to a distinct named VirtualBox Internal Network. Internal zones are not attached to a VirtualBox NAT Network.

| VirtualBox adapter | OPNsense role | Internal Network | Zone ID | Subnet | OPNsense gateway |
|---:|---|---|---:|---|---|
| 1 | WAN | NAT | — | VirtualBox-managed | DHCP |
| 2 | IT Management | `AMK-IT-MGMT` | 10 | `10.10.10.0/24` | `10.10.10.1` |
| 3 | Employees | `AMK-EMPLOYEES` | 20 | `10.10.20.0/24` | `10.10.20.1` |
| 4 | Servers | `AMK-SERVERS` | 30 | `10.10.30.0/24` | `10.10.30.1` |
| 5 | DMZ | `AMK-DMZ` | 40 | `10.10.40.0/24` | `10.10.40.1` |
| 6 | Security Monitoring | `AMK-MONITORING` | 50 | `10.10.50.0/24` | `10.10.50.1` |
| 7 | Isolated Security Lab | `AMK-SECURITY-LAB` | 60 | `10.10.60.0/24` | `10.10.60.1` |

The IDs 10–60 are logical zone identifiers at this stage. Because each zone has its own VirtualBox Internal Network and OPNsense interface, 802.1Q VLAN tagging is not currently required or implied.

## 3. Zone Purpose & Planned Workloads

| Zone | Subnet / gateway | Intended workloads |
|---|---|---|
| IT Management (10) | `10.10.10.0/24` / `.1` | Future dedicated admin endpoint/jump host. No current VM assigned. |
| Employees (20) | `10.10.20.0/24` / `.1` | Windows 11 client. |
| Servers (30) | `10.10.30.0/24` / `.1` | Windows Server 2025 and Ubuntu Server. |
| DMZ (40) | `10.10.40.0/24` / `.1` | Future externally-facing test service; no current workload. |
| Security Monitoring (50) | `10.10.50.0/24` / `.1` | Future monitoring/log collector; Wazuh deployment is deferred pending hardware review. |
| Isolated Security Lab (60) | `10.10.60.0/24` / `.1` | Kali Linux and explicitly authorized vulnerable targets. |

### Suggested static addresses

| Device | Address | Notes |
|---|---|---|
| OPNsense zone gateways | `10.10.x.1/24` | One gateway per zone as listed above. |
| Windows Server 2025 | `10.10.30.10/24` | Static; default gateway `10.10.30.1`; DNS points to itself once AD DNS is installed. |
| Ubuntu Server | `10.10.30.11/24` | Static or DHCP reservation; gateway `10.10.30.1`; use AD DNS `10.10.30.10` after deployment if domain-integrated. |
| Windows 11 | DHCP | Employee scope; use AD DNS `10.10.30.10` after AD DNS is operational. |
| Kali Linux | DHCP or documented static | Security-lab scope only. |

The address assignments above are planned values. Confirm that they are unused before configuring them.

## 4. DHCP and DNS Authority

### DHCP

- OPNsense is the **initial DHCP authority** for the six internal zones.
- Windows Server 2025 DHCP Server is not enabled during the initial network rollout.
- Do not run two independent DHCP servers on the same subnet.
- Exclude static infrastructure addresses (for example, gateway `.1` and server addresses `.10` / `.11`) from dynamic pools.
- A later, separately documented learning milestone may migrate selected scopes to Windows Server DHCP. Disable the corresponding OPNsense scope before enabling the Windows scope on that same subnet.

### DNS

- Windows Server 2025 provides AD-integrated DNS for the AD domain and domain-joined clients.
- Domain-joined Windows clients use the domain controller's DNS address (`10.10.30.10`), not public DNS directly.
- Configure the Windows DNS server's external forwarders to trusted upstream resolvers. Do not create a forwarding loop by making Windows DNS forward to OPNsense while OPNsense conditionally forwards the AD zone back to Windows DNS.
- OPNsense Unbound can resolve/forward DNS for non-domain zones. If OPNsense must resolve the internal AD namespace, configure a one-way domain override to the Windows DNS server and keep the Windows DNS external forwarders pointed upstream.
- DHCP options must advertise the DNS server appropriate to each zone's role.

## 5. Current Adapter Evidence vs Target State

The owner supplied these virtual NIC MAC addresses:

| VM / adapter | MAC address | Attachment type supplied | Intended zone |
|---|---|---|---|
| OPNsense Adapter 1 | `08:00:27:D9:B9:23` | NAT | WAN |
| OPNsense Adapter 2 | `08:00:27:FB:A7:3F` | Internal Network | IT Management (10), target |
| Windows Server 2025 Adapter 1 | `08:00:27:EB:9C:CD` | Internal Network | Servers (30) |
| Ubuntu Server Adapter 1 | `08:00:27:C4:76:FC` | Internal Network | Servers (30) |
| Windows 11 Adapter 1 | `08:00:27:D3:61:78` | Internal Network | Employees (20) |
| Kali Linux Adapter 1 | `08:00:27:5A:87:BC` | Internal Network | Isolated Security Lab (60) |

The exact Internal Network names currently attached to endpoint NICs were not included with the MAC list. The intended zones above are target placements, not verified attachment names.

Only two OPNsense adapters have been reported. The six-zone routed design requires six internal-facing OPNsense adapters (Adapters 2–7). MAC addresses for Adapters 3–7 remain pending. One internal OPNsense NIC cannot route six separate Layer-2 zones. Capture all OPNsense adapter MACs and exact Internal Network names before treating the six-zone topology as deployed.

The VBoxManage inventory also lists an auxiliary `android-Client` VM. Its MAC and intended zone have not been supplied; leave it unassigned until its role is documented.

## 6. Diagram & Change Control

- Editable source: [AMK Enterprise Network Topology](../../diagrams/amk-enterprise-network-topology.drawio).
- Rendered diagram: [AMK Enterprise Network Topology (SVG)](amk-enterprise-network-topology.drawio.svg).

![AMK Technologies target network topology](amk-enterprise-network-topology.svg)
- Diagram is a target-state design; do not interpret it as proof that the adapters or interfaces have been configured.
- The older `diagrams/network topology (simplified).drawio` artifact is a previous simplified draft; use the new `amk-enterprise-network-topology.drawio` as the authoritative editable source.
- Record actual adapter attachment, MAC address, OPNsense interface name, assigned IP, and validation evidence during Phase 2.
- Keep vulnerable targets isolated from `192.168.1.0/24`.
