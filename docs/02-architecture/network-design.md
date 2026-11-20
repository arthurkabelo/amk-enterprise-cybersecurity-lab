# VirtualBox Networking & VLAN Concepts

## 1. VirtualBox Network Modes
Oracle VirtualBox provides several adapter modes that behave differently at Layers 2 and 3 and carry distinct security implications:

| Mode | Connectivity & Scope | Typical Lab Role & Security Notes |
| :--- | :--- | :--- |
| **NAT** | Per-VM isolated virtual NAT behind the host; VMs can reach external/internet networks via host outbound connections but **cannot directly reach other NAT VMs** by default. | Suitable for an **OPNsense WAN interface** to pull updates/packages while keeping internal lab VMs off the home LAN. |
| **NAT Network** | Shared virtual network with a VirtualBox NAT gateway/DHCP; multiple VMs on the same NAT Network can communicate with each other and reach external networks via NAT. | Useful if multiple VMs need shared NAT internet without bridging to `192.168.1.0/24`, though less flexible for multi-subnet firewalling than OPNsense-routed segments. |
| **Bridged Networking** | Connects a VM NIC directly to a physical host NIC (such as Wi-Fi or Ethernet), placing the VM on the external/home network (`192.168.1.0/24`). | **Use with caution.** Exposes VMs to the home LAN; **never** bridge intentionally vulnerable VMs or untrusted test targets onto `192.168.1.0/24`. |
| **Host-Only Networking** | Creates a virtual network connecting the **host OS and VMs** on that Host-Only network, isolated from the external/home network unless routed/shared. | Useful for controlled host-to-lab management/access when needed, while keeping traffic away from the home router. |
| **Internal Networking** | Purely virtual Layer-2 broadcast domain between VMs sharing the **same named Internal Network**; no direct connection to the host OS or external network unless routed (e.g., through OPNsense). | **Primary choice for isolated lab segments** (LAN, servers, security lab, isolated targets) routed through OPNsense. |

## 2. VLAN Tagging, Access Ports, and Trunk Ports
- **VLAN Tagging (IEEE 802.1Q):** Adds a 4-byte VLAN header (containing a VLAN ID, such as `10` or `20`) to Ethernet frames so multiple logical networks can share a physical link while remaining separated at Layer 2.
- **Access Ports:** Switch ports assigned to a **single VLAN**; frames leaving an access port to an end device are typically untagged, and untagged frames entering the port are assigned to that port's VLAN.
- **Trunk Ports:** Links between switches or between a switch and a router/firewall that carry traffic for **multiple VLANs** simultaneously using 802.1Q tags (often with one native/untagged VLAN).

## 3. Phased Approach in This Lab
1. **Initial Implementation:** Use separate **VirtualBox Internal Networks** to model distinct network zones cleanly and predictably through OPNsense.
2. **Later Evaluation:** Introduce **802.1Q VLAN** configurations where technically appropriate to test tagged sub-interfaces/VLANs, while documenting how VirtualBox virtual NICs/switches behave compared to physical managed switches.
