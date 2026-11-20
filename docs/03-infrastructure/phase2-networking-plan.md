# Phase 2 Blueprint — Networking & Infrastructure

> **Current State:** Phase 2 is planned next after completing Phase 1 foundation artifacts, baseline snapshots, and the initial `diagrams.net` topology. No Phase 2 firewall rules, DHCP scopes, or DNS forwarding settings are assumed active yet.

## 1. Objective
Establish working, segmented network connectivity and core network services through **OPNsense** across VirtualBox internal networks (with 802.1Q VLANs evaluated where technically appropriate later).

## 2. Planned Tasks
1. **OPNsense Interfaces:** Assign and verify WAN (NAT for outbound/updates) and initial LAN/segment interfaces in VirtualBox and OPNsense.
2. **Segmentation & Routing:** Map planned segments (referencing the `10.10.10.0/24`–`10.10.60.0/24` design for VLANs 10–60) and verify inter-zone routing behavior.
3. **DHCP & DNS:** Configure DHCP scopes on appropriate segments and set up DNS forwarding / internal name resolution cleanly.
4. **Firewall Policies & NAT:** Configure outbound NAT and explicit stateful firewall rules between zones (default-deny / least-privilege principles rather than wide-open rules), plus firewall logging.
5. **Remote Administration (SSH):** Configure and secure SSH access where needed, keeping management access tightly restricted.
6. **Validation & Traffic Analysis:** Test reachability, routing, open ports/services, and wire behavior using `ping`, `traceroute`, `Nmap`, and `Wireshark`, inspecting OPNsense logs alongside results.

## 3. Expected Phase 2 Deliverables
- Functional segmented network topology documented in `diagrams/` and `docs/03-network-infrastructure/`
- Firewall rule documentation and change records
- Connectivity and port/service test results (with expected vs. actual outcomes and log observations)
- Sanitized packet captures / evidence demonstrating network and firewall behavior
