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

### Current repository evidence

The repository tree contains five screenshot files:
- `opnsense-fw-baseline.png`
- `windows-server-2025-baseline.png`
- `ubuntu-server-baseline.png`
- `windows-client-baseline.png`
- `kali-linux-baseline.png`

The committed `VBoxManage list VMs.txt` lists the registered names `opnSense-FW`, `windows-server-2025`, `ubunu-server`, `windows-client`, `kali-linux-2026.2-virtualbox-amd64`, and an additional `android-Client`. The owner reports that the Kali VM is now named `kali-linux`; this conflicts with the committed output. Re-run the command and replace the output file before sign-off.

The five screenshot files are present, but their filenames alone do not prove that the snapshot tree and VM name are readable in each image. Verify their visual contents and exact snapshot names before marking the records complete.

### Snapshot evidence log

| VM name from committed VBoxManage output | Screenshot file | Snapshot name/date | Status |
|---|---|---|---|
| `opnSense-FW` | `opnsense-fw-baseline.png` | Verify from image | Screenshot present; content not yet verified |
| `windows-server-2025` | `windows-server-2025-baseline.png` | Verify from image | Screenshot present; content not yet verified |
| `ubunu-server` | `ubuntu-server-baseline.png` | Verify from image | Screenshot present; content not yet verified |
| `windows-client` | `windows-client-baseline.png` | Verify from image | Screenshot present; content not yet verified |
| Kali name conflict | `kali-linux-baseline.png` | Verify from image | Re-run VBoxManage and reconcile registered name |

Do not claim the snapshot names or creation dates from filenames. If an image does not show the snapshot tree and snapshot name, recapture it. The extra `android-Client` VM is not one of the five core Phase 1 assets; document its purpose separately.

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
