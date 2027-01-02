# Linux workstation Operations Runbooks
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

These procedures govern recurring maintenance, recovery, monitoring, and incident actions for the Linux Mint Cinnamon workstation. Linux workstation is operational; planned procedures remain unvalidated until their gates pass.

## Status model

| Status | Meaning |
|---|---|
| Planned | Procedure is documented before the platform is available |
| Draft | Platform exists and the procedure is ready for a controlled test |
| Lab Validated | Positive, failure, and recovery paths passed with sanitized evidence |
| Operational | Approved for routine Linux workstation use |
| Retired | Superseded or no longer applicable |

## Runbooks

| Procedure | Status | Validation gate |
|---|---|---|
| [Linux Mint Update and Rollback](linux-mint-update-and-rollback.md) | Planned | package, Flatpak, firmware, kernel, reboot, and rollback paths tested |
| [Backup, Encrypted Recovery, and Rebuild](backup-encrypted-recovery-and-rebuild.md) | Planned — DRP dependency | backup, isolated restore, LUKS recovery, and trusted rebuild exercised |
| [Wazuh Agent Health and Re-enrollment](wazuh-agent-health.md) | Draft — scoped onboarding and recovery verified | Controlled reboot passed; remaining failure/recovery paths pending |
| [Endpoint Isolation and Reconnection](endpoint-isolation-and-reconnection.md) | Planned | isolation and approved reconnection tested without losing evidence |
| [NVIDIA and Display Recovery](nvidia-display-recovery.md) | Planned | graphical failure recovered through a prior kernel or validated driver path |
| [Hardware Security-Key Recovery](hardware-security-key-recovery.md) | Planned | primary-key loss simulated with a tested backup factor |
| [Floci operations](floci.md) | Operational (scoped) | Four-provider storage and remote reboot tests passed |

## Operating rules

- Record a change or incident identifier, operator, start time, expected outcome, and rollback point.
- Use current official Linux Mint, Wazuh, hardware-vendor, and application documentation at execution time.
- Never publish credentials, recovery material, serial numbers, private addresses, enrollment secrets, or raw system exports.
- Stop when the target device, storage device, package transaction, or recovery point is uncertain.
- Preserve evidence before destructive repair when compromise is possible.
- Keep Linux workstation-specific commands here and link to them from the wider DARKSTAR incident playbooks.

## Engineering toolkit checkpoint

[December 19 validation and constraints](../build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19): updates to manually installed Ollama and Conftest require explicit version/provenance checks, not unattended APT assumptions. The Wazuh package hold is intentional; coordinate version changes with the manager. Keep Ollama loopback-only; cloud processing of private data and paid usage require separate approval. Revalidate services and inference following a GPU change or reboot. Formal hardening and recovery remain separate gates.

## Passive IDS

[Suricata operations and scoped acceptance](suricata-ids-acceptance-2026-12-27.md) — maintain staged updates, known-good recovery and verified rotation; review first unattended execution and reboot. Inline enforcement requires separate design and approval.

## Selective prevention

[Scoped IPS acceptance](selective-ips-acceptance-2026-12-27.md) records the subsequent controlled prevention and reboot validation; further enforcement requires separate authorization.

[December 28 central capacity and telemetry review](https://scott-renny.github.io/journal/) identified sensor-specific alert concentration for follow-up. No local rule or configuration change; verify representative local evidence before further tuning.
