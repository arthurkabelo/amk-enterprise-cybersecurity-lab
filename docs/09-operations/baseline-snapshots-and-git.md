# Baseline Snapshots & Git Workflow

## 1. Pre-Configuration Snapshot Procedure
Before modifying virtual network adapters or applying OS/service configurations:
1. Shut down target VMs cleanly (avoid saving dirty state when establishing a clean baseline).
2. Take a clearly named baseline snapshot in VirtualBox (for example: `snap-00-clean-baseline`).
3. Take a pre-change snapshot before risky changes (such as firewall rule changes or AD promotion), and remove obsolete snapshots once verified so SSD space stays healthy.
4. Remember: **snapshots are not backups**—they do not replace independent config/database/system backups or restore tests.

## 2. Repository & MkDocs Structure
Maintain the project in GitHub (`amk-enterprise-cybersecurity-lab`) with:
- `README.md` and `mkdocs.yml`
- `docs/` (`index.md`, `01-project/`, `02-architecture/`, `03-network-infrastructure/`, `04-active-directory/`, `05-linux-services/`, `06-databases/`, `07-security-monitoring/`, `08-security-testing/`, `09-operations/`)
- `diagrams/`, `configs/`, `scripts/`, `database/`, `tests/`, `evidence/`, and `reports/`

## 3. Git & Secret Hygiene Rules
- Use `.gitignore` to exclude VM disk images, VirtualBox state files, build output (`site/`), and temporary artifacts.
- **Never commit secrets:** No passwords, private keys, certificates/keys, API tokens, or raw credential files.
- Commit in focused increments with clear messages and tag completed milestones (e.g., `v0.1-phase1`).

## Baseline Snapshot Log (`snap-00-clean-baseline`)

| VM Name | Snapshot Name | VM State at Capture | Date (YYYY-MM-DD) | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- |
| OPNsense-FW | `snap-00-clean-baseline` | Powered Off | 2026-11-27 | Clean install before VirtualBox NIC/interface setup |
| Windows-Server-2025 | `snap-00-clean-baseline` | Powered Off | 2026-11-27 | Clean install before AD DS / DNS / GPO configuration |
| Ubuntu-Server | `snap-00-clean-baseline` | Powered Off | 2026-11-27 | Clean install before hardening and services |
| Kali-Linux | `snap-00-clean-baseline` | Powered Off | 2026-11-27 | Clean install before network/testing setup |
| Windows-client | `snap-00-clean-baseline` | Powered Off | 2026-11-27 | Clean install before domain join and client testing |
