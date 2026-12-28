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
4. Expand the snapshot tree so the actual baseline snapshot name is visible.
5. Ensure the VM name and snapshot name are visible in the same screenshot where possible.
6. Repeat for all five core VMs. If the screen cannot show all five clearly, capture one screenshot per VM.
7. Save unaltered screenshots under `evidence/phase1/snapshots/`.
8. Record capture date, actual VM name, snapshot name, VM state and screenshot filename in the evidence log.
9. Do not fabricate or edit screenshots to imply a snapshot exists. Redact unrelated personal information only on a separate copy and retain the original privately.

### Stronger verification

Run these commands on the host in PowerShell. They use the current registered VM names shown in the committed `VBoxManage list VMs.txt` evidence:

```powershell
$VBox = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"

& $VBox list vms
& $VBox snapshot "opnSense-FW" list
& $VBox snapshot "windows-server-2025" list
& $VBox snapshot "ubuntu-server" list
& $VBox snapshot "windows-client" list
& $VBox snapshot "kali-linux-2026.2-virtualbox-amd64" list
```

Save the command output as text under `evidence/phase1/snapshots/`. The snapshot-list output is stronger machine-readable evidence than a VM registration list, but it complements rather than replaces screenshots of the VirtualBox snapshot tree.

### Verified snapshot-list results

| VM | Snapshot | Description | Current |
|---|---|---|---|
| `opnSense-FW` | `snap-00-clean-baseline` | clean installation | Yes |
| `windows-server-2025` | `snap-00-clean-baseline` | clean installation | Yes |
| `ubuntu-server` | `snap-00-clean-baseline` | clean state after installation | No; parent snapshot |
| `ubuntu-server` | `snap-01-ssh-tailscale` | ssh and tailscale installed | Yes |
| `windows-client` | `snap-00-clean-baseline` | a clean state after installation | Yes |
| `kali-linux-2026.2-virtualbox-amd64` | `snap-00-clean-baseline` | clean state | Yes |

The asterisk in the supplied output marks the current snapshot state. Ubuntu's `snap-01-ssh-tailscale` is current. Snapshot existence is verified; successful restoration has not been tested.

### Current repository evidence

The committed `VBoxManage list VMs.txt` records these registered VMs:

- `windows-client`
- `ubuntu-server`
- `android-Client` (auxiliary VM)
- `opnSense-FW`
- `kali-linux-2026.2-virtualbox-amd64` (documentation alias: `kali-linux`)
- `windows-server-2025`

The registered Kali VM name is `kali-linux-2026.2-virtualbox-amd64`; `kali-linux` is the owner's shorter documentation alias. Use the full registered name in VBoxManage commands unless the VM is renamed.

Five screenshot files are present in the repository, but their filenames alone do not prove that the snapshot tree and snapshot names are readable in each image. The actual image contents have not been verified, and the latest terminal excerpt did not include the snapshot-list command results. Snapshot existence is verified by the supplied command output. Restore testing and visual screenshot-content verification remain separate evidence tasks.

### Snapshot evidence log

| VM name | Screenshot file | Snapshot name/date | Status |
|---|---|---|---|
| `opnSense-FW` | `opnsense-fw-baseline.png` | Verify from image / snapshot-list output | Screenshot present; contents not verified; snapshot existence separately verified |
| `windows-server-2025` | `windows-server-2025-baseline.png` | Verify from image / snapshot-list output | Screenshot present; contents not verified |
| `ubuntu-server` | `ubuntu-server-baseline.png` | Verify from image / snapshot-list output | Screenshot present; contents not verified |
| `windows-client` | `windows-client-baseline.png` | Verify from image / snapshot-list output | Screenshot present; contents not verified |
| `kali-linux-2026.2-virtualbox-amd64` | `kali-linux-baseline.png` | Verify from image / snapshot-list output | Screenshot present; contents not verified |

Do not claim snapshot names or creation dates from filenames. If an image does not show the snapshot tree and snapshot name, recapture it. The extra `android-Client` VM is not one of the five core Phase 1 assets; document its purpose separately.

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
