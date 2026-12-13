# Version and Lifecycle History

**Repository identity — December 13, 2026:** The existing Project Cerberus repository was renamed to `darkstar-main-01` to match DARKSTAR SYSTEMS. This is the same project and repository history, not a replacement build. Historical Cerberus references remain valid for their original period.


## DARKSTAR-MAIN-01 — initial deployed and commissioning baseline

The former Project Cerberus workstation project now documents DARKSTAR-MAIN-01, the Linux engineering workstation and administration/control node for the DARKSTAR ecosystem.

### Installed initial hardware

- AMD Ryzen 5 9600X
- MSI MAG B850 Tomahawk MAX WiFi
- MSI MAG CORELIQUID A15 360
- 32 GB DDR5 memory (2 × 16 GB)
- 1 TB NVMe system drive
- MSI RTX 3050 Ventus 2X 6G OC
- Corsair RM850e (2025), 850 W
- MUSETEX case

The MSI RTX 3060 Ventus 2X 12G OC V1 remains a staged future primary GPU.

### Installed operating-system baseline

- Linux Mint 22.3 Cinnamon
- LUKS full-disk encryption with LVM
- MSI firmware 2.A40
- Secure Boot enabled; the recorded CA/module-signing enrollment supports the NVIDIA driver path
- Kernel 6.14.0-37-generic
- Recommended NVIDIA driver installed
- Updates cleared and package integrity checks passed at the recorded check

### Recorded commissioning work through 2026-12-05

- BIOS protections, SVM, IOMMU, and Pre-boot DMA Protection configured and restart-persisted
- Two 1920×1080 displays at 60 Hz configured
- LightDM display ordering corrected with a persistent initialization script and reboot-tested
- QEMU/KVM connection fixed by adding the account to `libvirt` and `kvm` groups, then restarting
- First Timeshift RSYNC snapshot created on the encrypted root after correcting an initial `/boot` selection
- OpenRGB red profile/autostart verified; fan lighting support remains limited

### December 5–6 commissioning follow-up

The [commissioning record](../build/commissioning-journal.md#entry-002--security-configuration-and-validation) adds scoped SSH tests, LUKS slot verification, cloud tooling, and the first NVMe SMART reading.

### December 13 follow-up

See [validation](../testing/test-plan.md) and [Floci operations](../operations/floci.md) for short hardware tests, recovery USB/dbx, disposable VM, Nextcloud, Wireshark and four-provider lab results.

### Acceptance state

The workstation reaches the Linux Mint desktop and has several core applications installed. It is not yet documented as fully hardened or accepted. Extended uptime, independent backup/restore, live cloud authentication, remaining peripherals, broader security assurance and final acceptance remain open.

## Superseded planning

Earlier versions described Fedora KDE, Ryzen 9 9900X, 64 GB RAM, 2 TB NVMe, and an RTX 5060 Ti. Those plans were superseded before the current installed configuration. Linux Mint 22.3, Ryzen 5 9600X, 32 GB RAM, 1 TB NVMe, and the RTX 3050 are the recorded initial deployment baseline.

## Future work

The staged RTX 3060 upgrade, broader display plan, ecosystem administration, secure access, independent recovery, and streaming remain future work. Docker is installed on MAIN-01 for Floci; household hosting remains planned for HOST-01.
