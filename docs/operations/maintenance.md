# Maintenance Log
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

| Date | Change or maintenance | Reason | Verification | Rollback notes |
|---|---|---|---|---|
| 2026-12-13 | Firmware, hardware checks and Floci | Commissioning | [Acceptance](../testing/test-plan.md) | Independent restore pending |
| 2026-12-18/19 | Package updates, SSH readiness guard, Wazuh onboarding and auditd | Commissioning / remote-access resilience and telemetry | Package checks, service restart, authorized SSH, FIM and manager alerts passed; [journal](../build/commissioning-journal.md) | Controlled reboot passed; rollback untested; preserve console access and known-good configuration |
| 2026-12-19 | Controlled full reboot | Validate change recovery | SSH, core services, Floci startup, Secure Boot, zero failed units, manager FIM and alerts passed | No rollback required during test; independent restore untested |

## Routine schedule

- Weekly: verify Wazuh connectivity and recent manager-side telemetry, backup completion where implemented, failed services, storage alerts, and unexpected listening services.
- Monthly: review storage health, representative restore evidence, Linux Mint package and kernel updates, Flatpak updates, firmware availability, and NVIDIA-driver compatibility.
- Quarterly: inspect dust, filters, fans, temperatures, cable condition, UPS health if installed, recovery media, and offline recovery-material access.
- Before package, kernel, driver, or firmware changes: confirm a current backup, record the current state, review the transaction, and identify the rollback path.
- After every material change: rerun the relevant validation-plan section and update this log.

## Procedures

Use the [Linux workstation Operations Runbooks](README.md) for governed update, recovery, monitoring, containment, graphics, and identity procedures. Planned procedures remain unvalidated until their stated gates pass; Floci is operational within its documented scope.
