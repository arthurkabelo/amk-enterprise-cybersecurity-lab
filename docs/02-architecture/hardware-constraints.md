# Hardware Constraints & Capacity Strategy

## 1. Host Machine Specifications
The **AMK Enterprise Cybersecurity Lab** runs on a single laptop with constrained resources:
- **CPU:** Intel Core i3-1005G1 (2 physical cores / 4 threads)
- **RAM:** 12 GB total system memory
- **GPU:** Intel UHD integrated graphics
- **Storage:** ~500 GB SSD
- **Virtualization Platform:** Oracle VirtualBox (hosting Windows/Linux guest VMs)
- **Host / Home Network:** `192.168.1.0/24` (`255.255.255.0`)

## 2. Resource Realities & Operational Limits
- **Memory Budget (~12 GB Total):** The host OS and VirtualBox typically consume roughly **2.5–3.5 GB** of RAM, leaving around **8.5–9.5 GB** for running VMs. Windows Server 2025, Windows 11, and security monitoring stacks can easily exhaust available RAM if over-allocated or booted together.
- **CPU Contention:** With 2 cores / 4 threads, assigning high vCPU counts to multiple VMs causes context-switching overhead and host sluggishness. Keep allocations modest (typically **1–2 vCPUs** per active VM).
- **Storage Footprint (~500 GB SSD):** VM virtual disks, snapshots, ISOs, logs, and packet captures compete for SSD space. Running out of free SSD space can stall or corrupt VMs.
- **Monitoring Stack Sizing:** Platforms like **Wazuh** (especially full Indexer + Manager + Dashboard stacks) have non-trivial memory and CPU requirements. Resource feasibility must be verified before running Wazuh alongside Active Directory, Windows 11, Ubuntu Server, and Kali Linux. Tools like **Security Onion** are resource-heavy and treated only as optional later additions if justified and feasible.

## 3. Mandatory Capacity & Safety Rules
1. **Staged VM Operation:** Never power on every VM at once. Run only the VMs required for the active phase or test scenario (for example, OPNsense + Kali for network verification, or OPNsense + Windows Server + Windows 11 for AD/GPO testing).
2. **Baseline & Pre-Change Snapshots:** Take clean baseline snapshots of prepared VMs before altering network interfaces or core configurations, and delete stale snapshots once changes are verified.
3. **Snapshots Are Not Backups:** VM snapshots depend on base disk chains and VM state; maintain independent configuration/data backups and test restoration procedures.
4. **Strict Lab Isolation:** Keep lab subnets (`10.10.10.0/24`–`10.10.60.0/24` as proposed) isolated from `192.168.1.0/24`, and never place vulnerable test VMs on the home network.
