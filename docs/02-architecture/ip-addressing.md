# Network Topology & IP Addressing Plan

## 1. Host & Home Network Baseline
- **Physical / Home Network:** `192.168.1.0/24` (`255.255.255.0`)
- **Collision Check:** The proposed lab address space (`10.10.0.0/16`) does **not** overlap with `192.168.1.0/24`.

## 2. Proposed Network Segmentation & Subnet Plan
These subnets represent the **target logical segmentation design** for **AMK Technologies** and are implemented incrementally as phases progress (not all active on day one):

| VLAN ID | Zone / Department | Proposed Subnet | Gateway (Planned) | Notes / Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **10** | IT Management | `10.10.10.0/24` | `10.10.10.1` | Administrative and infrastructure management zone |
| **20** | Employees | `10.10.20.0/24` | `10.10.20.1` | Standard corporate workstations (e.g., Windows 11) |
| **30** | Servers | `10.10.30.0/24` | `10.10.30.1` | Core internal servers (e.g., Windows Server 2025, Ubuntu Server/MariaDB) |
| **40** | DMZ | `10.10.40.0/24` | `10.10.40.1` | Externally/edge-facing simulated services (strictly firewalled) |
| **50** | Security Monitoring | `10.10.50.0/24` | `10.10.50.1` | Monitoring/logging infrastructure (e.g., Wazuh when deployed) |
| **60** | Isolated Security Lab | `10.10.60.0/24` | `10.10.60.1` | Controlled offensive testing / vulnerable targets (e.g., Kali Linux, isolated targets) |

## 3. Topology & Diagramming Workflow
- **Source Diagram:** Maintain the editable topology file in `diagrams/` (created in **diagrams.net**), and export a clean image into `docs/02-architecture/` for MkDocs.
- **Current State vs. Planned State:** Clearly distinguish between **prepared VMs / proposed segments** and **configured, tested segments** in diagrams and tables so documentation never overstates actual deployment progress.
- **Isolation Rule:** Vulnerable targets and offensive testing must stay confined to isolated lab segments and never be bridged to `192.168.1.0/24`.
