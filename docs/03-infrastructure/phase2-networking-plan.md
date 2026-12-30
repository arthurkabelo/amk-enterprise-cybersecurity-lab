# Phase 2 — Network Infrastructure Implementation

> **Current status:** Milestone 2.1 and OPNsense interface assignment are verified. Guest interfaces em0–em6 are matched to VirtualBox adapters by MAC address and assigned to WAN/LAN/OPT1–OPT5. WAN has DHCP address 10.0.2.15/24. LAN (em1) still has 192.168.1.1/24; the six target internal gateway addresses are not yet configured. Next action: configure interface IPv4 addresses from the OPNsense console.

## 1. Objective

Implement and validate six routed network zones using OPNsense, with one VirtualBox NAT WAN adapter and six distinct VirtualBox Internal Networks.

## 2. Milestone 2.1 — VirtualBox Adapter Mapping

| Adapter | Guest interface | MAC address | Attachment | Intended role |
|---:|---|---|---|---|
| 1 | em0 | 08:00:27:D9:B9:23 | NAT | WAN |
| 2 | em1 | 08:00:27:FB:A7:3F | AMK-IT-MGMT | IT Management |
| 3 | em2 | 08:00:27:6B:F0:40 | AMK-EMPLOYEES | Employees |
| 4 | em3 | 08:00:27:A3:8E:8B | AMK-SERVERS | Servers |
| 5 | em4 | 08:00:27:09:21:17 | AMK-DMZ | DMZ |
| 6 | em5 | 08:00:27:8D:DD:6E | AMK-MONITORING | Security Monitoring |
| 7 | em6 | 08:00:27:B5:1E:D0 | AMK-SECURITY-LAB | Isolated Security Lab |

The owner supplied VirtualBox adapter output showing all seven adapters use Intel PRO/1000 MT Desktop (82540EM), with cable connected. OPNsense console output then reported the seven guest interfaces and matching MAC addresses. This establishes the guest-interface-to-adapter mapping; it does not prove that interface roles or IP addresses have been configured.

Endpoint attachments verified from supplied VirtualBox output:
- Windows Server 2025 and Ubuntu Server → AMK-SERVERS.
- Windows 11 → AMK-EMPLOYEES.
- Kali Linux (registered name: kali-linux-2026.2-virtualbox-amd64) → AMK-SECURITY-LAB.

The supplied four endpoint NICs are attached to Internal Networks, not bridged. The auxiliary android-Client VM remains outside the core topology until its role and attachment are documented.

### Acceptance criteria

- [x] OPNsense Adapters 1–7 configured as NAT plus six named Internal Networks.
- [x] MAC addresses, attachment names, adapter type and cable-connected status recorded.
- [x] Guest interface names em0–em6 identified and matched by MAC address.
- [x] Four core endpoint attachments verified.
- [x] Snapshot-list output confirms baseline snapshots for all five core VMs.
- [ ] Sanitized Phase 2 VirtualBox and OPNsense console evidence committed under evidence/phase2/.
- [x] OPNsense interface roles assigned (WAN em0, LAN em1, OPT1–OPT5 em2–em6).\n- [ ] Six target gateway addresses configured and verified.
- [ ] Auxiliary android-Client role/attachment documented or explicitly excluded.

## 3. Milestone 2.2 — OPNsense Interface Assignment

### 3.1 Guest interface identification — complete

| Guest interface | MAC address | Intended role |
|---|---|---|
| em0 | 08:00:27:D9:B9:23 | WAN |
| em1 | 08:00:27:FB:A7:3F | IT Management |
| em2 | 08:00:27:6B:F0:40 | Employees |
| em3 | 08:00:27:A3:8E:8B | Servers |
| em4 | 08:00:27:09:21:17 | DMZ |
| em5 | 08:00:27:8D:DD:6E | Security Monitoring |
| em6 | 08:00:27:B5:1E:D0 | Isolated Security Lab |

### 3.2 Current guest configuration observed

- WAN (em0): DHCPv4 10.0.2.15/24, consistent with VirtualBox NAT.
- LAN (em1): 192.168.1.1/24. This is the existing configuration and is not the target Management subnet.

The current LAN address must be changed to 10.10.10.1/24. Perform the change from the OPNsense VM console; the old web GUI address will stop working after the change. Do not bridge a lab VM to the home LAN as a workaround.

### 3.3 Target interface configuration

| Role | Guest interface | Target IPv4 |
|---|---|---|
| WAN | em0 | DHCP from VirtualBox NAT |
| IT Management | em1 | 10.10.10.1/24 |
| Employees | em2 | 10.10.20.1/24 |
| Servers | em3 | 10.10.30.1/24 |
| DMZ | em4 | 10.10.40.1/24 |
| Security Monitoring | em5 | 10.10.50.1/24 |
| Isolated Security Lab | em6 | 10.10.60.1/24 |

Implementation sequence:

1. Use the OPNsense console interface-assignment menu to map WAN to em0 and the six internal interfaces to their intended roles. Preserve the MAC mapping above.
2. Configure the six internal IPv4 addresses in the table. Keep WAN on DHCP.
3. Verify all six interfaces show the intended address and link state.
4. Connect a management-zone client to AMK-IT-MGMT and verify OPNsense GUI access at https://10.10.10.1.
5. Record actual interface labels, IPs and status. Capture sanitized console and GUI evidence.

Do not proceed to DHCP until interface assignment, addressing and link state have been verified.

## 4. Milestone 2.3 — Routing and DHCP

- Confirm connected routes for all six /24 networks.
- Keep OPNsense as the initial DHCP authority for internal zones that need dynamic addressing.
- Exclude static infrastructure addresses such as gateway .1 and server addresses .10/.11 from dynamic pools.
- Do not enable Windows Server DHCP at this stage.
- Verify each client receives the expected subnet, gateway and DNS settings.
- Never enable a second independent DHCP server on a subnet already served by OPNsense.
- Initially configure DHCP only on zones with an attached client or clear test requirement.

## 5. Milestone 2.4 — DNS

- Initially use OPNsense Unbound for basic lab DNS resolution and upstream forwarding as appropriate.
- After AD DS/DNS deployment, configure domain-joined clients to use Windows DNS at 10.10.30.10.
- Configure Windows DNS external forwarders directly to upstream resolvers.
- If OPNsense Unbound uses an AD domain override to the domain controller, avoid a forwarding loop.
- Validate internal and permitted external name resolution using nslookup or Resolve-DnsName.

## 6. Milestone 2.5 — Firewall Policies

- Apply default-deny inter-zone policy and add explicit rules for required business flows.
- Employees should reach only approved services; IT Management should administer infrastructure through documented protocols.
- Servers should not initiate arbitrary sessions to employee workstations.
- DMZ must not freely access internal server or management networks.
- Kali may test only explicitly authorized lab targets and ports.
- Security Monitoring may receive required log/agent traffic but should not become a general transit zone.
- Deny access from lab zones to the home LAN. Keep vulnerable targets without direct exposure to the home LAN or public Internet.
- OPNsense rules are evaluated on the interface where traffic enters. Document rule direction and stateful return traffic.

## 7. Milestone 2.6 — Segmentation Validation

For every zone, record expected and actual results:
- Client receives address, subnet mask, gateway and DNS from the intended DHCP scope.
- Client reaches its own gateway.
- Approved inter-zone service traffic succeeds.
- Unapproved inter-zone traffic fails.
- DNS resolves internal AD names and permitted external names as designed.
- WAN access follows the intended OPNsense policy.
- No lab endpoint obtains an address from the home router.

Use ipconfig /all, ip addr, ip route, nslookup, ping, traceroute/tracert, scoped Nmap, OPNsense firewall logs and Wireshark as appropriate. Capture sanitized evidence and record configuration changes.

## 8. Milestone 2.7 — Documentation

Record VirtualBox adapter number, attachment type, exact Internal Network name, MAC address, OPNsense interface name, assigned role, IP address, link state and validation result. Store sanitized screenshots and test outputs under evidence/phase2/. Update the topology to show actual state only after it has been verified.

## 9. Deliverables

- Verified VirtualBox adapter-to-network mapping and MAC inventory.
- Actual OPNsense interface names, roles, IPs and link state.
- DHCP/DNS configuration and test results.
- Firewall policy matrix and inter-zone validation results.
- Updated topology diagram showing actual state after deployment.
