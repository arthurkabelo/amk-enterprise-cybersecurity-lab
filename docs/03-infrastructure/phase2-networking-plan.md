# Phase 2 — Network Infrastructure Implementation

> **Entry status:** The VirtualBox-side OPNsense adapter configuration is now recorded from the owner's `VBoxManage showvminfo` output: Adapter 1 is NAT and Adapters 2–7 are attached to the six exact Internal Network names. Their MAC addresses and cable-connected status are documented. Phase 2 now proceeds to OPNsense guest interface assignment and Layer-3 configuration. Do not treat host-side adapter configuration as proof of a working routed network.

## 1. Objective

Implement and validate six routed network zones using OPNsense, with one VirtualBox NAT WAN adapter and six distinct VirtualBox Internal Networks.

## 2. Milestone 2.1 — Verify VirtualBox Adapter-to-Network Mapping

### Current OPNsense adapter mapping

| Adapter | MAC address | Attachment | Zone / role |
|---:|---|---|---|
| 1 | `08:00:27:D9:B9:23` | NAT | WAN |
| 2 | `08:00:27:FB:A7:3F` | `AMK-IT-MGMT` | IT Management |
| 3 | `08:00:27:6B:F0:40` | `AMK-EMPLOYEES` | Employees |
| 4 | `08:00:27:A3:8E:8B` | `AMK-SERVERS` | Servers |
| 5 | `08:00:27:09:21:17` | `AMK-DMZ` | DMZ |
| 6 | `08:00:27:8D:DD:6E` | `AMK-MONITORING` | Security Monitoring |
| 7 | `08:00:27:B5:1E:D0` | `AMK-SECURITY-LAB` | Isolated Security Lab |

The owner reports that all seven OPNsense adapters use Intel PRO/1000 MT Desktop (82540EM) and have cable connected. The host-side OPNsense mapping is considered verified from the supplied command output.

### Milestone 2.1 evidence and remaining checks

1. Endpoint adapter attachments have now been verified from the supplied `VBoxManage showvminfo` output:
   - Windows Server 2025 and Ubuntu Server → `AMK-SERVERS`
   - Windows 11 → `AMK-EMPLOYEES`
   - Kali Linux (registered VM name `kali-linux-2026.2-virtualbox-amd64`) → `AMK-SECURITY-LAB`
2. The supplied output shows all four endpoint NICs attached to Internal Networks, not bridged or attached to OPNsense NAT/WAN.
3. The MAC address, adapter type, cable-connected state and exact Internal Network name are recorded in the asset inventory.
4. Save sanitized command output or screenshots under `evidence/phase2/virtualbox/`.

### Acceptance criteria

- [x] OPNsense Adapters 1–7 are configured as NAT + six separate named Internal Networks, based on supplied `showvminfo` output.
- [x] MAC addresses and attachment names are recorded for all seven OPNsense adapters.
- [x] OPNsense adapter type and cable-connected status are recorded from supplied output.
- [x] Endpoint attachments are verified against their intended Internal Networks.
- [x] No endpoint in the supplied four-VM endpoint output is bridged to the home LAN; the complete registered VM inventory should still be reviewed.
- [ ] Sanitized Phase 2 VirtualBox evidence is committed.

## 3. Milestone 2.2 — Assign and Identify OPNsense Interfaces

1. Boot OPNsense and use its console interface-assignment menu.
2. Identify each guest NIC by matching its MAC address to the VirtualBox adapter MAC address in the table above.
3. Assign WAN to the NAT NIC and the six internal NICs to their intended OPT/LAN roles.
4. Configure interface IPv4 addresses:
   - IT Management: `10.10.10.1/24`
   - Employees: `10.10.20.1/24`
   - Servers: `10.10.30.1/24`
   - DMZ: `10.10.40.1/24`
   - Monitoring: `10.10.50.1/24`
   - Security Lab: `10.10.60.1/24`
5. Record the actual OPNsense interface name (for example, `emX` if that is what the guest reports), MAC address, assigned role, IP address and link state.
6. Confirm interface link state and address assignment before moving to DHCP.

Do not assume a VirtualBox adapter number maps to a particular OPNsense interface name.

## 4. Milestone 2.3 — Configure Routing and DHCP

- Confirm connected routes for all six /24 networks.
- Keep OPNsense as the initial DHCP authority for the internal zones that need dynamic addressing.
- Exclude static infrastructure addresses such as gateway `.1` and server addresses `.10` / `.11` from dynamic pools.
- Do not enable Windows Server DHCP at this stage.
- Verify each client receives the expected subnet, gateway and DNS settings.
- Do not enable a second DHCP server on a subnet already served by OPNsense.

## 5. Milestone 2.4 — Configure DNS

- Initially use OPNsense Unbound for basic lab DNS resolution and upstream forwarding as appropriate.
- After AD DS/DNS deployment, configure domain-joined clients to use Windows DNS at `10.10.30.10`.
- Configure Windows DNS external forwarders directly to upstream resolvers.
- If OPNsense Unbound uses an AD domain override to the domain controller, avoid a forwarding loop.
- Validate internal name resolution and permitted external resolution using `nslookup` or `Resolve-DnsName`.

## 6. Milestone 2.5 — Implement Firewall Policies

- Apply default-deny inter-zone policy and add explicit rules for required business flows.
- Employees should reach only approved services; IT Management should administer infrastructure through documented protocols.
- Servers should not initiate arbitrary sessions to employee workstations.
- DMZ must not freely access internal server or management networks.
- Kali may test only explicitly authorized lab targets and ports.
- Security Monitoring may receive required log/agent traffic but should not become a general transit zone.
- Deny access from lab zones to the home LAN. Keep vulnerable targets without direct exposure to the home LAN or public Internet.

## 7. Milestone 2.6 — Validate Segmentation

For every zone, record expected and actual results:

- Client receives address, subnet mask, gateway and DNS from the intended DHCP scope.
- Client reaches its own gateway.
- Approved inter-zone service traffic succeeds.
- Unapproved inter-zone traffic fails.
- DNS resolves internal AD names and permitted external names as designed.
- WAN access follows the intended OPNsense policy.
- No lab endpoint obtains an address from the home router.

Use `ipconfig /all`, `ip addr`, `ip route`, `nslookup`, `ping`, `traceroute` / `tracert`, scoped Nmap, OPNsense firewall logs and Wireshark as appropriate. Capture sanitized evidence and record the configuration change.

## 8. Milestone 2.7 — Document the Implemented Network

Record the actual VirtualBox adapter number, attachment type, exact Internal Network name, MAC address, OPNsense interface name, IP address, link state and validation result. Store sanitized screenshots and test outputs under `evidence/phase2/`. Update the topology to show actual state only after it has been verified.

## 9. Deliverables

- Verified VirtualBox adapter-to-network mapping and MAC inventory.
- Actual OPNsense interface names, IPs and link state.
- DHCP/DNS configuration and test results.
- Firewall policy matrix and inter-zone validation results.
- Updated topology diagram showing actual state after deployment.
