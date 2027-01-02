<div align="center">

**Repository identity — December 13, 2026:** The existing Project Cerberus repository was renamed to `darkstar-main-01` to match DARKSTAR SYSTEMS. This is the same project and repository history, not a replacement build. Historical Cerberus references remain valid for their original period.


# Linux Engineering Workstation
### Linux Mint Cinnamon workstation and engineering control node

![status: commissioning](https://img.shields.io/badge/status-commissioning-d97706?style=flat-square)
![platform: Linux Mint 22.3 Cinnamon](https://img.shields.io/badge/platform-Linux%20Mint%2022.3%20Cinnamon-22d3ee?style=flat-square)

[Acceptance](docs/testing/test-plan.md) · [Architecture](docs/platform/architecture.md) · [Runbooks](docs/operations/README.md) · [Journal](docs/build/commissioning-journal.md) · [License](LICENSE)

</div>

This repository documents primary Linux engineering workstation, the Linux engineering workstation and administration/control system for the DARKSTAR environment. It continues the earlier Project Cerberus build record. The system is assembled, Linux Mint is installed with full-disk encryption, and the desktop is operating. Scoped engineering commissioning passed December 19; formal acceptance and risk-based hardening remain open.

## Current baseline

**Last user-confirmed commissioning work:** 2026-12-19. [December 18–19 checkpoint](docs/build/commissioning-journal.md#entry-006--maintenance-ssh-resilience-and-soc-onboarding-2026-12-1819): updates, SSH readiness recovery, Wazuh telemetry and initial assessment; [controlled reboot checkpoint](docs/build/commissioning-journal.md#entry-007--controlled-reboot-and-endpoint-telemetry-acceptance-2026-12-19) passed; [engineering toolkit and final health checkpoint](docs/build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19) passed; hardening and remaining acceptance open.

| Area | Recorded state |
|---|---|
| CPU | AMD Ryzen 5 9600X |
| Motherboard | MSI MAG B850 Tomahawk MAX WiFi |
| Memory | 32 GB DDR5 (2 × 16 GB) |
| System storage | Samsung 9100 PRO 1 TB NVMe |
| Initial GPU | MSI RTX 3050 Ventus 2X 6G OC |
| Future GPU | MSI RTX 3060 Ventus 2X 12G OC V1 staged as future primary; RTX 3050 6 GB planned as secondary (not yet installed as dual GPUs) |
| Operating system | Linux Mint 22.3 Cinnamon |
| Disk security | Full-disk LUKS encryption with LVM |
| Secure Boot | Enabled; Canonical Master CA and local NVIDIA module-signing key enrolled |
| Firmware | MSI BIOS/UEFI 2.A40, dated 2025-06-19 |
| Kernel | 7.0.0-44-generic (reconfirmed December 19); 6.14.0-37-generic at installation |
| NVIDIA driver | 595.112.07 (December 19) |
| Displays | Two 1920×1080 displays at 60 Hz; login-screen order fix was reboot-tested |

The user-confirmed baseline includes BIOS protections, the recommended NVIDIA driver, cleared software updates, a verified QEMU/KVM connection, a first Timeshift snapshot, and desktop customization. The snapshot is not an independent backup, a disposable live VM boot and network test passed, and short CPU, memory and GPU load tests passed; extended uptime remains open.


## Engineering role overview

```mermaid
flowchart TD
    A[Linux engineering workstation] --> B[Desktop and development]
    A --> C[Local virtualization]
    A --> D[Local cloud learning]
    A --> E[Engineering toolkit and local AI]
    A --> F[Remote administration and endpoint monitoring]
    A -. Open acceptance gate .-> G[Independent recovery]
```

Based on the documented December 19 commissioning checkpoint, not a new live audit. Source: [commissioning journal](docs/build/commissioning-journal.md).

## Engineering capability status

| Capability | Status |
|---|---|
| Daily desktop and development | Operational, scoped validation |
| Local virtualization | Live guest boot and networking verified |
| Local cloud learning | Floci storage lifecycle and restricted remote access verified |
| Remote administration | Tailscale and scoped SSH verified after service restart and controlled full reboot; NetBird migration planned |
| Endpoint monitoring | Wazuh 5.0.0 active; private-overlay telemetry and ClamAV detection centrally verified; auditd active; formal assurance remains open |
| Engineering toolkit | Terraform 1.17.3, ansible-core 2.21.7, PowerShell 7.7.1 and Conftest 0.71.1 installed and scoped checks passed |
| Local AI | Ollama 0.40.24 active, loopback only; Qwen3 4B local GPU inference passed; cloud sign-in linked, cloud inference blocked by HTTP 402 |
| Independent recovery | DRP design direction documented; storage, approved implementation and restore pending |
| Streaming and final acceptance | Open |

## Installed applications recorded

ChatGPT Desktop, Slack, VS Code, Git, VLC, Discord, OBS Studio, Flameshot, LibreOffice, GitHub CLI, AWS CLI, Azure CLI, Tailscale, Virtual Machine Manager/QEMU/KVM, Claude Desktop, Claude Code, OpenRGB, Timeshift, Nmap, and Zenmap are recorded as installed or verified. See the detailed deployment record for versions and limits.

Google Cloud CLI, native Steam, OpenSSH Server, and nvme-cli were added during the December 5–6 session. Tailscale was authenticated, and scoped SSH access and denial checks were recorded. GitHub SSH and CLI sign-in and a repository clone were verified. Claude permissions and cloud sign-ins or functional checks remain open. DBeaver, Remmina, and Nextcloud Desktop with Nemo integration were recorded installed, with Nextcloud connectivity and synchronization tested after correcting certificate trust and a stale antivirus socket bind. Docker Engine and Compose are installed for the commissioned four-provider Floci lab; shared homelab services and centralized SOC/security remain designated for planned shared-services host.

## December 19 operational checkpoint

Package integrity passed, no upgrades or failed units were reported, and Secure Boot was enabled. The SSH readiness fix was validated through a Tailscale service restart; Wazuh joined the existing Atlas manager and delivered telemetry. Auditd is active without custom rules or Wazuh collection. A subsequent controlled full reboot passed: SSH, Tailscale, Docker, Wazuh and auditd active/enabled; five Floci containers started; Secure Boot enabled, zero failed units; manager-side FIM and 32 new alerts received. Independent recovery, extended stability and formal risk-based hardening remain open. See the [commissioning journal](docs/build/commissioning-journal.md).

## Scope and next work

primary workstation is intended for daily computing, development, administration of DARKSTAR systems, dashboards, temporary labs, and later streaming. Its current role is an operator workstation; long-running household services and specialized isolated workloads belong on their designated systems.

Both LUKS passphrases passed slot-specific tests, and the NVMe SMART reading showed no critical warnings or media errors. Recovery USB boot passed before and after the Secure Boot dbx update to 20260707; short CPU, memory and GPU tests passed. The private DRP design direction is documented; independent backup requires capacity, authorization and measured restore acceptance; extended uptime, gamepad troubleshooting, live cloud authentication and final acceptance remain open. Streaming remains later work. The Windows 10 migration audit was attempted on December 12 but deferred because the source workstation produced no display; see the [commissioning checkpoint](docs/build/commissioning-journal.md#entry-003--legacy-workstation-migration-checkpoint-2026-12-12).

## Local cloud engineering

[Floci operational baseline](docs/operations/floci.md) — AWS, Azure, GCP and OCI storage lifecycle, persistence, restricted laptop access and reboot recovery verified. See [DARKSTAR-CLOUDS](https://github.com/scott-renny/darkstar-clouds) for cloud implementation and commissioning records; [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) owns the four-cloud curriculum, procedures, validation and sanitized lab evidence.

## Project records

- [Current acceptance matrix](docs/testing/test-plan.md)
- [Measured benchmarks](docs/testing/benchmarks.md)
- [Installed parts](docs/planning/parts-list.md)
- [Current architecture](docs/platform/architecture.md)
- [Operations runbooks](docs/operations/README.md)
- [December 13 journal](https://scott-renny.github.io/journal/building-a-local-multi-cloud-lab.html)


- [Commissioning journal](docs/build/commissioning-journal.md)
- [December 5–6 security, configuration, and validation](docs/build/commissioning-journal.md#entry-002--security-configuration-and-validation)
- Public portfolio journal entry (historical commissioning record)
- [Hardware assembly and first POST](docs/build/build-day.md)
- [Linux Mint deployment](docs/configuration/linux-mint.md)
- [Desktop, display, login, and RGB configuration](docs/configuration/desktop.md)
- [BIOS configuration notes](docs/configuration/bios.md)
- [System hardening plan](docs/configuration/hardening.md)
- [Milestones](docs/planning/milestones.md)
- [Version and lifecycle history](docs/history/version-history.md)
- [Changelog](CHANGELOG.md)

## Related program records

[DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs) · [Engineering dashboard](https://scott-renny.github.io/dashboard/) · [Public governance methodology](https://scott-renny.github.io/governance/)

## Security and privacy

This repository is public. Do not add passwords, recovery keys, serial numbers, order numbers, public IPs, private network details, unredacted host configuration, or unsanitized screenshots. See [SECURITY.md](SECURITY.md).

Windows endpoint counterpart: Windows endpoint — Windows administration and shared cloud learning.

## Local AI evaluation and planned integration

The [AI-assisted SOC integration plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/ai-assisted-soc.md) uses primary workstation for bounded synthetic-data evaluation only, subject to existing commissioning and model/runtime license checks. Ollama 0.40.24 is installed on the current hardware using a dedicated service account and loopback-only API; Qwen3:4b answered a synthetic prompt with 100% GPU allocation (4096 context). Hybrid capability is enabled but the cloud test returned HTTP 402; no paid access or real telemetry processing is approved. No dedicated AI SOC deployment or continuous SOC server duty is claimed. BISHOP is in owner-led development; no deployed interface has been established. [planned shared-services host](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) is the intended centralized host for the whole-environment SOC/security stack, including AI-assisted SOC; product, model, sizing and deployment remain undecided. primary workstation is an evaluation candidate, not an assigned SOC host. Independent recovery remains dependent on DRP.

## Risk-based hardening lab support (December 19)

The [DARKSTAR-LABS integrated security validation plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-hardening-labs.md) cross-references existing lab IDs and acceptance gates. The [Phase 1 read-only procedure](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-security-discovery.md) was observed within scope; later scoped passive IDS acceptance is recorded below. Lab procedures and sanitized evidence stay in DARKSTAR-LABS; primary workstation owns operational configuration and acceptance, and private DARKSTAR-GRC owns governance records. Formal assurance and independent recovery remain open.

## December 21–22 Wazuh 5 checkpoint

Agent 5.0.0 matches the Atlas manager; connected and transmitting after targeted removal of old installer, repository/key and migration files. ClamAV daemon and updater, auditd, SSH and overlay services remained active. Active configuration was validated and preserved; the Linux package hold requires coordinated signed maintenance. [Agent health runbook](docs/operations/wazuh-agent-health.md) · [Central acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-wazuh5-2026-12-21.md).

December 22: primary workstation remained one of the three agents with recent central telemetry after Atlas maintenance. No additional workstation hardening or recovery test is claimed. [Sanitized maintenance acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-production-maintenance-2026-12-22.md).

## December 26–27 passive IDS acceptance

[Sanitized production record](docs/operations/suricata-ids-acceptance-2026-12-27.md) — passive capture, targeted tuning, exact controlled detection correlation, rotation and known-good maintenance recovery passed; initial package collision and rollback were corrected. IPS, wider visibility, independent recovery and full assurance remain open. [Engineering journal](https://scott-renny.github.io/journal/main-01-passive-ids-production-acceptance.html).

## Latest security acceptance

- [Selective IPS acceptance — 2026-12-27](docs/operations/selective-ips-acceptance-2026-12-27.md) — scoped technical acceptance; broader assurance, retention and recovery remain open.
