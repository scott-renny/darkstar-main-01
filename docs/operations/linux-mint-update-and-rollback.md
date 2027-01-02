# Linux Mint Update and Rollback
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Status:** Planned — routine updates have passed scoped checks; full rollback and independent recovery remain unvalidated.

## Purpose

Apply Linux Mint, Ubuntu-base, kernel, Flatpak, firmware, and approved third-party updates with a verified backup, an explicit recovery path, and post-reboot security validation.

## Preconditions

- The installed Linux Mint release is supported.
- For material changes, confirm a verified recovery point and independent backup where required. Independent backup implementation awaits the DRP; do not treat Timeshift as an independent copy. Urgent security updates require a scoped risk and rollback decision rather than indefinite deferral.
- Encryption recovery material is available offline.
- The recommended NVIDIA driver and current kernel are recorded.
- No unresolved storage, package-manager, or security-control failure exists.

## Update procedure

1. Record the Linux Mint release, Ubuntu base, kernel, free space, failed services, AppArmor state, UFW state, and graphics health.
2. Review available updates in Update Manager.
3. Apply normal package updates through Update Manager or the supported `apt` workflow.
4. Apply Flatpak and firmware updates separately so failures remain attributable.
5. Reboot when the kernel, NVIDIA driver, firmware, or security updates require it.
6. Validate login, all displays, networking, audio, encryption, AppArmor, UFW, Wazuh if enrolled, Docker, available recovery points, and representative engineering tools.
7. Record the update and validation result.

## Recovery

- Use an earlier kernel from GRUB when a new kernel prevents a normal boot.
- Use a text console or recovery mode when the graphical session fails.
- Re-select the recommended NVIDIA driver through Driver Manager if driver packaging is the confirmed cause.
- Restore configuration or data only from the verified backup.
- For an unsuccessful major Linux Mint upgrade, stop and follow current official Linux Mint recovery guidance; do not improvise destructive package removal.

## References

- [Linux Mint documentation](https://linuxmint.com/documentation.php)
- [Ubuntu security notices](https://ubuntu.com/security/notices)

## December 19 observed recovery

A Tailscale package update exposed an SSH bind race when the configured overlay address was not ready. The SSH service now has a bounded overlay-address readiness check. After a deliberate Tailscale restart, the check completed and restricted SSH recovered; authorized Windows endpoint login passed. A subsequent controlled full reboot passed: authorized SSH, all core services and Wazuh telemetry recovered. Rollback remains untested. Before future network or remote-access changes, retain console access, confirm the intended listener and rerun the scoped remote connection and denied-path tests. See the [commissioning journal](../build/commissioning-journal.md).
