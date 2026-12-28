# AMK Enterprise Cybersecurity Lab

Practical infrastructure engineering, systems administration, network security, monitoring, and controlled security testing portfolio simulating **AMK Technologies**, a fictional medium-sized organisation.

Built in Oracle VirtualBox on a laptop with an Intel Core i3-1005G1, 12 GB RAM, Intel UHD graphics, and ~500 GB SSD. The project emphasizes staged VM operation, defensive visibility, and accurate distinction between planned, configured, and verified infrastructure.

## Current Status & Environment

- **Current phase:** Phase 1 architecture and host-side OPNsense adapter mapping are documented. Phase 2 implementation starts with OPNsense guest interface assignment; the OPNsense and four endpoint VirtualBox adapter attachments have been verified.
- **Home LAN:** `192.168.1.0/24`. No lab VM should be bridged to this network.
- **Core VMs:** `opnSense-FW`, `windows-server-2025`, `ubuntu-server`, `windows-client`, and `kali-linux-2026.2-virtualbox-amd64` (documentation alias: `kali-linux`).
- **OPNsense VirtualBox adapters:** Seven NICs are reported: Adapter 1 NAT; Adapters 2–7 attached respectively to `AMK-IT-MGMT`, `AMK-EMPLOYEES`, `AMK-SERVERS`, `AMK-DMZ`, `AMK-MONITORING`, and `AMK-SECURITY-LAB`. All seven MAC addresses are recorded in the asset inventory.
- **Verification boundary:** The supplied `showvminfo` output verifies VirtualBox-side OPNsense adapter configuration. OPNsense guest interface assignment, IP configuration, DHCP, DNS, NAT and firewall policies still require Phase 2 implementation and testing.
- **DHCP/DNS target:** OPNsense provides initial DHCP; Windows Server 2025 provides AD-integrated DNS after AD deployment. Windows DHCP is deferred as a later scope-migration exercise.

> With 12 GB RAM and a 2-core / 4-thread CPU, VMs and monitoring workloads are staged rather than run simultaneously. Snapshots are paired with independent backups and restore tests.

## Planned Implementation Phases

1. **Phase 1 — Foundation & Architecture:** Charter, requirements, inventory, topology/IP plan, VirtualBox network design, baseline snapshots, and GitHub/MkDocs.
2. **Phase 2 — Network Infrastructure:** OPNsense WAN, six internal zones, interface assignment, routing, DHCP/DNS, NAT, firewall policies, and validation.
3. **Phase 3 — Windows Enterprise Infrastructure:** AD DS, DNS, OUs, users/groups, RBAC, GPOs, Windows 11 domain join, auditing, and PowerShell.
4. **Phase 4 — Linux Infrastructure & Databases:** Ubuntu SSH/SFTP, Nginx, Samba, and MariaDB `amk_corporate`.
5. **Phase 5 — Security Monitoring:** Resource evaluation and staged Wazuh deployment.
6. **Phase 6 — Security Assessment:** Authorized Kali testing against isolated targets, log analysis, remediation, and retesting.
7. **Phase 7 — Hardening & Operational Maturity:** Audits, independent backups, restore testing, incident response, and final assessment.

## Repository Structure

```text
amk-enterprise-cybersecurity-lab/
├── README.md
├── mkdocs.yml
├── docs/
│   ├── index.md
│   ├── 01-project/
│   ├── 02-architecture/
│   ├── 03-infrastructure/
│   ├── 04-active-directory/
│   ├── 05-linux-services/
│   ├── 06-databases/
│   ├── 07-security-monitoring/
│   ├── 08-security-testing/
│   └── 09-operations/
├── diagrams/
├── configs/
├── scripts/
├── database/
├── tests/
├── evidence/
└── reports/
```

## Key Architecture Documents

- [Network Topology & IP Plan](docs/02-architecture/network-topology-and-ip-plan.md)
- [VirtualBox Networking & VLAN Concepts](docs/02-architecture/virtualbox-networking.md)
- [Asset Inventory](docs/02-architecture/asset-inventory.md)
- [Phase 2 Networking Plan](docs/03-infrastructure/phase2-networking-plan.md)
- [Baseline Snapshots & Git Workflow](docs/09-operations/baseline-snapshots-and-git.md)

**Progress rule:** A topology drawing or plan is not implementation evidence. Record actual VirtualBox adapters, MAC addresses, OPNsense interface assignments, configuration, and test results before marking a network milestone complete.
