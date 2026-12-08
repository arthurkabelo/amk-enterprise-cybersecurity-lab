# Phase 2 Blueprint — Networking & Infrastructure

> **Entry condition:** Phase 1 documents the target architecture. The VirtualBox baseline is still one shared Internal Network named `intnet`; Phase 2 must implement and verify the segmented target design. Do not treat the diagram as proof of deployment.

## 1. Objective

Implement six routed network zones using OPNsense, with one VirtualBox NAT WAN adapter and six distinct VirtualBox Internal Networks.

## 2. Change 2.1 — Prepare VirtualBox networks and adapters

1. Power off all affected VMs cleanly and take/verify baseline snapshots first.
2. Create the six exact VirtualBox Internal Network names:
   - `AMK-IT-MGMT`
   - `AMK-EMPLOYEES`
   - `AMK-SERVERS`
   - `AMK-DMZ`
   - `AMK-MONITORING`
   - `AMK-SECURITY-LAB`
3. Keep OPNsense Adapter 1 attached to NAT.
4. Configure OPNsense Adapters 2–7 as Internal Network, one per name in the order in the topology/IP plan.
5. Move Windows Server 2025 and Ubuntu Server to `AMK-SERVERS`; Windows 11 to `AMK-EMPLOYEES`; Kali to `AMK-SECURITY-LAB`.
6. Do not bridge any lab VM to the physical home LAN. Do not use a VirtualBox NAT Network for these six zones.
7. Record each OPNsense adapter's MAC address.

## 3. Change 2.2 — Assign and identify OPNsense interfaces

1. Boot OPNsense and use its console interface assignment menu.
2. Identify each guest NIC by matching its MAC address to the VirtualBox adapter MAC address.
3. Assign WAN to the NAT NIC and the six internal NICs to OPT interfaces.
4. Configure the interface IPv4 addresses:
   - IT Management: `10.10.10.1/24`
   - Employees: `10.10.20.1/24`
   - Servers: `10.10.30.1/24`
   - DMZ: `10.10.40.1/24`
   - Monitoring: `10.10.50.1/24`
   - Security Lab: `10.10.60.1/24`
5. Confirm interface link state, address, subnet mask, and gateway behavior before moving to DHCP.

Do not assume a VirtualBox adapter number maps to a particular OPNsense `emX` or `vtnetX` name. Record the actual mapping.

## 4. Change 2.3 — DHCP and DNS

- Initially enable OPNsense DHCP scopes for the required internal zones. Exclude static infrastructure addresses.
- Do not enable Windows Server DHCP at this stage.
- After AD DS/DNS deployment, configure domain-joined clients to use Windows DNS at `10.10.30.10`.
- Configure Windows DNS external forwarders directly to upstream resolvers. If OPNsense Unbound uses an AD domain override to the domain controller, avoid a forwarding loop.
- DHCP must advertise the DNS server appropriate for the client zone.
- Document any later DHCP scope migration as a separate change: disable the OPNsense scope before enabling the equivalent Windows DHCP scope.

## 5. Change 2.4 — Firewall policy and segmentation

- Apply default-deny inter-zone policy and add explicit rules for required business flows.
- Employees should reach only approved services; IT management should administer infrastructure; servers should not initiate arbitrary sessions to employee workstations.
- DMZ must not freely access internal server or management networks.
- Kali may test only explicitly authorized lab targets and ports.
- Security Monitoring may receive required log/agent traffic but should not become a general transit zone.
- Deny access from lab zones to the home LAN. Keep vulnerable targets without direct exposure to the home LAN or public Internet.

## 6. Validation and evidence

For every zone, record expected and actual results:
- Client receives address, subnet mask, gateway, and DNS from the intended DHCP scope.
- Client reaches its own gateway.
- Approved inter-zone service traffic succeeds.
- Unapproved inter-zone traffic fails.
- DNS resolves internal AD names and permitted external names as designed.
- WAN access follows the intended OPNsense policy.
- No lab endpoint obtains an address from the home router.

Use `ipconfig /all`, `ip addr`, `ip route`, `nslookup`, `ping`, `traceroute` / `tracert`, `Nmap`, OPNsense firewall logs, and Wireshark as appropriate. Capture sanitized evidence and record the configuration change.

## 7. Deliverables

- Actual VirtualBox adapter-to-network mapping and MAC address inventory.
- Actual OPNsense interface names, IPs, and link state.
- DHCP/DNS configuration and test results.
- Firewall policy matrix and inter-zone validation results.
- Updated topology diagram showing actual state after deployment.
