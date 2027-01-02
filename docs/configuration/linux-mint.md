# Linux Mint Cinnamon Deployment Record
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**System:** Linux workstation  
**Install period:** 2026-11-29  
**Current recorded state:** Linux Mint desktop installed and operating; commissioning remains incomplete.

## Installation media

The Linux Mint 22.3 Cinnamon ISO checksum and Rufus 4.16 signature were verified before installation. Early checksum commands returned “path not found” because the ISO was not yet downloaded and the assumed path/filename did not match the completed download. The correct downloaded image was later located and checksum-verified. Installer media was created on a Lexar 64 GB USB drive.

## Installation and storage

Linux Mint 22.3 Cinnamon was installed on the 1 TB NVMe with full-disk encryption (LUKS) and LVM. The system hostname is `WORKSTATION_HOSTNAME`.

| Partition or volume | Recorded size | Format or role |
|---|---:|---|
| EFI system partition | 512 MB | FAT32, mounted at `/boot/efi` |
| `/boot` | 1.7 GB | ext4 |
| LUKS container | 929.3 GB | Contains LVM volume group |
| LVM root | 927.4 GB | ext4, mounted at `/` |
| LVM swap | 1.9 GB | swap |

No encryption secret, recovery key, or module-signing key belongs in this public repository.

## BIOS, Secure Boot, MOK, and driver setup

- MSI MAG B850 Tomahawk MAX WiFi (MS-7E62)
- BIOS/UEFI 2.A40, dated 2025-06-19
- Kernel recorded after installation: `6.14.0-37-generic`
- Architecture: x86-64
- Secure Boot: enabled
- Canonical Master CA and a local module-signing key were enrolled for the NVIDIA driver path.
- Recommended NVIDIA driver was installed.

The BIOS audit also recorded Fan Fail Warning, CPU Over Temperature Alert, System Power Fault Protection, SVM, IOMMU, and Pre-boot DMA Protection enabled; MSI Driver Utility Installer disabled. These settings were reported to persist after restart.

## Updates and package checks

The recorded update pass cleared the pending update list. `dpkg --audit` produced no findings, `apt check` passed, and `apt list --upgradable` returned no pending packages at the time of the check. The installed kernel was confirmed as `6.14.0-37-generic`.

## Applications and utilities

This inventory describes the initial deployment. See the [December 5–6 commissioning follow-up](../build/commissioning-journal.md#entry-002--security-configuration-and-validation) for later cloud and Steam additions, Tailscale authentication, and scoped remote access.

Confirmed installed or verified in the available record:

- ChatGPT Desktop, installed from a `.deb` package and pinned to the panel
- Slack, VS Code, Git, VLC, Discord, and OBS Studio
- Flameshot and LibreOffice
- AWS CLI 2.43.3; downloaded archive signature verification reported a good signature
- Azure CLI 2.94.0
- Tailscale 1.106.4; service enabled, authentication deferred
- Virtual Machine Manager with QEMU/KVM
- Claude Desktop 18.35363.2 and Claude Code 2.1.337
- OpenRGB 1.1 AppImage
- Timeshift
- Nmap and Zenmap

GitHub CLI was installed. At initial deployment, GitHub, AWS, Azure, Tailscale, and Claude authentication/MCP permissions were pending.

Setup issues: the first Slack download was an RPM and was not suitable for Mint; it was replaced with the `.deb` package and installed. VS Code was first downloaded as a tarball; the official `.deb` package path was then used and VS Code was confirmed installed. DBeaver search returned “no matching packages”; no DBeaver installation was confirmed in that initial pass. Docker was intentionally deferred for shared-services platform. Final status for Nextcloud/FileZilla, Remmina, and several reviewed utilities was unresolved at that cutoff.

## KVM and recovery snapshot

Virtual Machine Manager was present and `libvirtd` was active, but the QEMU/KVM connection initially failed because the account lacked `libvirt` and `kvm` group membership. The account was added to both groups and the system restarted. The connection then succeeded. VM creation and guest recovery are not tested.

Timeshift's first setup selected `/boot` and produced no snapshot. The target was corrected to the encrypted root device using RSYNC; the first snapshot was then created and verified. Timeshift is not an independent backup, and restoration has not been tested.

## Thermal observation

A later BIOS reading showed CPU 42°C and motherboard 32°C, assessed as normal at that time. Earlier CPU temperature rise in BIOS prompted cooling checks. No sustained-load thermal test is recorded.

See [hardware assembly and first POST](../build/build-day.md) and [desktop/display configuration](desktop.md) for the troubleshooting and customization history.

## December 13 follow-up

The initial deployment observations above are historical. [Current acceptance](../testing/test-plan.md) records successful disposable live VM, Wireshark, Nextcloud, recovery USB/dbx and short-load tests. [Floci](../operations/floci.md) is now operational on Docker Engine/Compose. Independent recovery remains open.

## December 18–19 follow-up

The latest inventory confirmed the existing Linux Mint 22.3 baseline, kernel 7.0.0-44-generic, NVIDIA 595.112.07, Secure Boot, LUKS/LVM layout, no reported pending upgrades or failed units, and active core services. Tailscale was updated to 1.106.6; Wazuh and auditd were added. SSH readiness recovery passed a deliberate Tailscale restart and a controlled full reboot. Authorized laptop access, core service startup, Floci health and Wazuh receipt passed. Git, gh, code, Python 3, AWS/Azure/GCP CLI, Docker and virsh were detected; the recorded Flatpaks are Bitwarden, Flatseal, OBS Studio and Mission Center. Additional tools are only installed when a defined lab or workload requires them. See [the commissioning journal](../build/commissioning-journal.md) for evidence and limits.

## December 19 engineering toolkit follow-up

Terraform 1.17.3 and PowerShell 7.7.1 installed through signed scoped APT sources; package integrity and runtime checks passed. Ansible core 2.21.7 installed in an isolated pipx environment and a local ping succeeded without changes. Conftest 0.71.1 installed from the verified release archive (upstream provenance verified on Windows endpoint); synthetic positive and negative policy tests passed. Ollama 0.40.24 installed from checksum-verified release archive as a dedicated enabled service, bound to loopback; local Qwen3 4B inference passed on GPU. Cloud sign-in linked, inference returned HTTP 402. Final package/service checks passed. See [Entry 009](../build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19). This does not complete formal hardening, independent recovery or broader acceptance.
