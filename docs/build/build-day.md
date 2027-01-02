# Hardware Assembly and First-POST Record
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**System:** Linux workstation  
**Project record:** original workstation build build  
**Assembly period:** 2026-11-28 to 2026-11-29  
**Status:** Initial assembly and encrypted operating-system deployment completed; commissioning continues.

## Installed initial configuration

| Component | Recorded configuration |
|---|---|
| CPU | AMD Ryzen 5 9600X |
| Motherboard | MSI MAG B850 Tomahawk MAX WiFi |
| Cooler | MSI MAG CORELIQUID A15 360 |
| Memory | 32 GB DDR5 (2 × 16 GB) |
| System drive | 1 TB NVMe |
| Initial GPU | MSI RTX 3050 Ventus 2X 6G OC |
| Power supply | Corsair RM850e (2025), 850 W |
| Case | MUSETEX |

The RTX 3050 is installed. The MSI RTX 3060 Ventus 2X 12G OC V1 is a staged future primary GPU.

## Pre-start and installation media

The Linux Mint SHA-256 value and Rufus signature were verified before use. Several initial checksum commands returned “path not found”; the ISO had not completed downloading and the assumed filename/path did not yet match the downloaded file. After locating the finished download, its checksum was verified. A Lexar 64 GB USB drive was used for the installer.

## Startup sequence and troubleshooting record

The full ordering of each small action was not preserved in the contemporaneous notes. The following symptoms, actions, and results are all recorded:

| Symptom or check | Steps taken | Result and remaining limit |
|---|---|---|
| Monitor showed the ViewSonic splash, then “no input” | HDMI was moved from the motherboard output to the discrete RTX 3050; further startup attempts followed | BIOS and Linux installer output were confirmed through GPU HDMI. The original cause was not established. |
| DRAM debug light stayed on; RAM was initially in slots 1 and 3 | RAM was reseated in the recommended A2/B2 slots | BIOS entry was later confirmed. No memory stress-test result is recorded. |
| Long power-button hold did not shut the system down | PSU power cycling was used during troubleshooting | Startup later reached BIOS and the installer. The unsuccessful hold's cause is unknown. |
| AIO/fan/ARGB hub connections needed review | The AIO pump was moved from the fan hub to CPU_FAN1, then SYS_FAN1, and later to the CPU header; hub was moved to SYS_FAN. The radiator-fan connection was also reviewed. | Last recorded arrangement is AIO on CPU header and fan hub on SYS_FAN. Recheck the physical wiring. The effect of every intermediate connection was not independently logged. |
| CPU temperature was seen rising in BIOS | Cooling connections and BIOS hardware readings were reviewed | A later BIOS reading showed CPU 42°C and motherboard 32°C, assessed normal at that time. Sustained-load thermal validation is still open. |

The GPU fans were observed spinning. A later BIOS inventory showed the Ryzen CPU at about 3.90 GHz, 32 GB memory at 4800 MT/s, and firmware dated 2025-06-19.

## Subsequent reconciliation

The first two attempts had CPU and DRAM debug LEDs lit. Both CPU power sockets were found empty; the supplied EPS cable was connected to CPU_PWR1. Cooling was separated into pump on PUMP_SYS1, radiator fans on CPU_FAN1 and case hub on SYS_FAN1. POST succeeded after these changes and GPU HDMI connection. Missing EPS power is the strongest explanation, not an isolated causal test. This supersedes the intermediate wiring account above. See [December 13 tests](../testing/benchmarks.md) for later thermal and memory results.

## BIOS and firmware

The recorded BIOS configuration audit enabled Fan Fail Warning, CPU Over Temperature Alert, System Power Fault Protection, SVM, IOMMU, and Pre-boot DMA Protection. MSI Driver Utility Installer was disabled. The settings were reported to persist after restart.

Secure Boot was initially greyed out during the review and was later enabled. The installed system record confirms Secure Boot enabled. Canonical Master CA and a local module-signing key were enrolled for the NVIDIA driver path. No key material is recorded here.

## Operating-system deployment

Linux Mint 22.3 Cinnamon was installed with LUKS full-disk encryption and LVM. The hostname, encrypted storage layout, kernel, and Secure Boot state are recorded in [Linux Mint deployment](../configuration/linux-mint.md).

## Acceptance still required

- Recheck AIO, radiator fans, case fans, and hub connections physically.
- Record idle and sustained-load temperatures with duration and workload.
- Run and record a memory validation and storage-health check.
- Confirm repeated cold boot and GPU/driver behavior.
- Complete backup/restore and broader system validation.

See the [Linux workstation commissioning journal](commissioning-journal.md) for the application, desktop, KVM, snapshot, and remaining access/hardening history.
