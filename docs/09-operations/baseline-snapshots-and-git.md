# Baseline Snapshots & Git Workflow

## 1. Pre-Configuration Snapshot Procedure

Before modifying virtual network adapters or applying OS/service configurations:

1. Shut down target VMs cleanly; avoid saved state when establishing a clean baseline.
2. In VirtualBox Manager, select each VM and open **Snapshots**. Create a snapshot named `snap-00-clean-baseline` only after confirming the VM is in the intended clean-install state.
3. Before risky changes (firewall policies, AD promotion, partitioning, etc.), take a clearly named pre-change snapshot.
4. Snapshots are not backups. They depend on the base virtual disk and snapshot chain; maintain independent backups and test restoration.
5. Do not delete snapshots until the VM's current state and independent backup are verified.

## 2. Snapshot Evidence — required proof

A Markdown table is a record of a claim, not proof that the snapshot exists. Capture screenshots from the actual VirtualBox Manager:

### Evidence capture procedure

1. Open VirtualBox Manager.
2. Select a VM in the left-hand VM list.
3. Open its **Snapshots** view (not only the Details view).
4. Expand the snapshot tree so `snap-00-clean-baseline` is visible.
5. Ensure the VM name and snapshot name are visible in the same screenshot where possible.
6. Repeat for all five VMs. If the screen cannot show all five clearly, capture one screenshot per VM.
7. Save unaltered screenshots under `evidence/phase1/snapshots/`, for example:
   - `evidence/phase1/snapshots/opnsense-baseline.png`
   - `evidence/phase1/snapshots/windows-server-baseline.png`
   - `evidence/phase1/snapshots/ubuntu-server-baseline.png`
   - `evidence/phase1/snapshots/windows-client-baseline.png`
   - `evidence/phase1/snapshots/kali-baseline.png`
8. Record capture date, actual VM name, snapshot name, VM state, and screenshot filename in the evidence log.
9. Do not fabricate or edit screenshots to imply a snapshot exists. Redact unrelated personal information only on a separate copy and retain the original privately.

### Stronger verification (optional)

Run the following on the host in Command Prompt or PowerShell:

```powershell
VBoxManage list vms
VBoxManage snapshot "opnSense-FW" list
VBoxManage snapshot "windows-server-2025" list
VBoxManage snapshot "ubunu-server" list
VBoxManage snapshot "windows-client" list
VBoxManage snapshot "kali-Linux" list
```

Use the exact VM names returned by `VBoxManage list vms`; the examples above reproduce names reported in the initial inventory and may need correction. Save the command output as text in the evidence folder. This complements, but does not replace, screenshots of the VirtualBox snapshot tree.

### Snapshot evidence log

| Actual VM name (verify) | Snapshot name | VM state at capture | Capture date | Evidence file | Verified |
|---|---|---|---|---|---|
| Pending verification | `snap-00-clean-baseline` | Pending | Pending | Pending | No |
| Pending verification | `snap-00-clean-baseline` | Pending | Pending | Pending | No |
| Pending verification | `snap-00-clean-baseline` | Pending | Pending | Pending | No |
| Pending verification | `snap-00-clean-baseline` | Pending | Pending | Pending | No |
| Pending verification | `snap-00-clean-baseline` | Pending | Pending | Pending | No |

Do not retain the old 2026-11-27 entries as verified evidence until you have checked the actual VirtualBox snapshot trees and exact VM names. If the snapshots are present, replace the pending rows with verified facts. If absent, create them and record the actual creation date.

## 3. Repository & MkDocs Structure

Maintain the project in GitHub with:
- `README.md` and `mkdocs.yml`
- `docs/` including `01-project/`, `02-architecture/`, `03-infrastructure/`, and later implementation phases
- `diagrams/`, `configs/`, `scripts/`, `database/`, `tests/`, `evidence/`, and `reports/`

## 4. Git & Secret Hygiene

- Use `.gitignore` to exclude VM disk images, VirtualBox state files, build output (`site/`), and temporary artifacts.
- Never commit passwords, private keys, certificates/keys, API tokens, or raw credential files.
- Commit in focused increments with clear messages and tag completed milestones (e.g., `v0.1-phase1`).
- Store only sanitized screenshots and evidence in the public repository.
