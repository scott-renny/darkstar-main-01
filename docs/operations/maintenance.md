# Maintenance Log

| Date | Change or maintenance | Reason | Verification | Rollback notes |
|---|---|---|---|---|
| 2026-12-13 | Firmware, hardware checks and Floci | Commissioning | [Acceptance](../testing/test-plan.md) | Independent restore pending |

## Routine schedule

- Weekly: verify Wazuh connectivity if enrolled, backup completion where implemented, failed services, storage alerts, and unexpected listening services.
- Monthly: review storage health, representative restore evidence, Linux Mint package and kernel updates, Flatpak updates, firmware availability, and NVIDIA-driver compatibility.
- Quarterly: inspect dust, filters, fans, temperatures, cable condition, UPS health if installed, recovery media, and offline recovery-material access.
- Before package, kernel, driver, or firmware changes: confirm a current backup, record the current state, review the transaction, and identify the rollback path.
- After every material change: rerun the relevant validation-plan section and update this log.

## Procedures

Use the [MAIN-01 Operations Runbooks](README.md) for governed update, recovery, monitoring, containment, graphics, and identity procedures. Planned procedures remain unvalidated until their stated gates pass; Floci is operational within its documented scope.
