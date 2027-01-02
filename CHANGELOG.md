# Changelog
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

## 2026-12-27 — Selective IPS acceptance

- Preserved passive IDS, verified scoped selective prevention, benign controls and controlled reboot; broader coverage and independent recovery remain open. [Record](docs/operations/selective-ips-acceptance-2026-12-27.md).

## 2026-12-27 — Scoped passive IDS production acceptance

- Suricata 8.0.9 passive capture, 53,821 restored production rules, controlled local/central 0 negative and 3 positive with exact sensor attribution, native log reopening and transactional known-good recovery validated. Boot and maintenance activation passed; actual reboot and first unattended MAIN run pending. [Record](docs/operations/suricata-ids-acceptance-2026-12-27.md).


## 2026-12-21 — Wazuh 5 production acceptance

- Coordinated Wazuh 5 agent migration, ClamAV telemetry and package hold verified; retired legacy package source and identified rollback/installer files. Active configuration and service health preserved.

**Repository identity — December 13, 2026:** The existing original workstation build repository was renamed to `WORKSTATION_HOSTNAME` to match DARKSTAR SYSTEMS. This is the same project and repository history, not a replacement build. Historical original workstation project references remain valid for their original period.


All notable changes to the Linux workstation build and commissioning record are documented here.

## [Unreleased]

### Added
- December 19 scoped engineering-tool commissioning: Terraform, isolated Ansible, PowerShell, attested Conftest, loopback Ollama and local GPU inference; final package/service health passed. Cloud inference remains blocked by HTTP 402, and dual-GPU upgrade/hardening/recovery remain planned.
- December 19 controlled reboot checkpoint: restricted SSH recovery, core services, five Floci containers, Secure Boot, manager-side FIM and 32 post-reboot alerts validated.
- December 18–19 maintenance, SSH readiness incident/recovery, Wazuh onboarding and alert triage, pre-hardening assessment, auditd installation, current inventory and acceptance limits.
- Updated monitoring and update runbooks with the scoped recovery evidence; controlled full reboot passed, formal hardening remains pending.
- December 13 repository audit: corrected hardware, architecture, cost, security and acceptance baselines; recorded benchmarks, firmware, VM, sync and Floci evidence.
- Added Floci operational record and December 13 commissioning checkpoint.

- Recorded the December 5–6 SSH validation, Bitwarden agent troubleshooting, interim Tailscale policy, LUKS slot tests, cloud/Steam additions, and NVMe SMART results.
- Added a detailed Linux workstation commissioning journal covering the build through December 5, including symptoms, troubleshooting actions, fixes, verification, and unresolved tests.
- Added desktop/display documentation for the LightDM monitor-order fix and OpenRGB limitations.

### Changed
- Modernized navigation and capability status, reconciled DARKSTAR-CLOUDS links, and aligned recovery and monitoring procedures with current dependencies.
- Repository integrity review: 43 current files checked for relative file targets and limited credential patterns; no findings. Five recent guardrail runs succeeded before these final edits. External URLs, anchors, Git history and live acceptance were not comprehensively tested.
- Reconciled the hardware, Linux Mint, Secure Boot/MOK, BIOS, application, KVM, Timeshift, and desktop records with the user-confirmed installation and commissioning history.
- Updated the acceptance scope to reflect the specific SSH and LUKS passes. At the December 5–6 cutoff, recovery media, dbx, VM and load testing remained open; December 13 scoped checks subsequently passed. Independent recovery and broader assurance remain open.
- Replaced the superseded Ryzen 9/64 GB/2 TB/Fedora plan with the installed Ryzen 5 9600X/32 GB/1 TB/RTX 3050/Linux Mint 22.3 baseline.

## [0.2.0] — Superseded Fedora planning baseline

The repository previously documented Fedora KDE and different hardware proposals. Those decisions were superseded before the currently recorded deployment.

## [0.1.0]

### Added
- Initial repository structure and early workstation hardware planning.
