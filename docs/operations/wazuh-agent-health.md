# Wazuh Agent Health and Re-enrollment
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Status:** Draft — scoped onboarding and connection recovery validated  
**Owner:** Linux workstation Operations  
**Version:** 0.3  
**Last reviewed:** 2026-12-21

The Linux workstation is enrolled with the Wazuh 5 manager running on the legacy server. Agent 5.0.0 matches the manager and is held to avoid uncoordinated upgrades. The approved native HTTPS agent path replaces legacy agent transport; legacy 4.x repository/key removed. Use only verified vendor-signed manager-compatible packages and coordinated maintenance; do not enable the retired listener or follow the historical 4.x enrollment procedure.

## Purpose

Detect and recover a failed Linux Mint Wazuh agent while protecting enrollment access, preserving the permanent asset identity, and avoiding duplicate registrations.

## Health checks

```bash
systemctl status wazuh-agent --no-pager
sudo journalctl -u wazuh-agent --since "1 hour ago" --no-pager
sudo ss -tpn
```

Validate on the manager that the expected Linux workstation identity is active and recent events are arriving. Do not publish manager addresses, agent keys, enrollment credentials, or unredacted logs.

## Recovery sequence

1. Confirm system time, DNS, route, firewall state, and manager reachability through the approved network.
2. Review local agent logs and manager-side status.
3. Restart the service only after collecting relevant failure evidence.
4. Verify the configured manager, protocol, port, and certificate expectations without exposing secrets.
5. If the local key or manager record is invalid, approve re-enrollment and revoke the superseded record.
6. Prefer approved manual registration and secure key import; keep the enrollment listener disabled. Do not publish or paste an enrollment key into documentation.
7. Verify vendor signature and manager-compatible agent version using the approved maintenance path; no Wazuh 5 APT feed was confirmed at acceptance. Coordinate and review the hold with the manager lifecycle.
8. Enroll with the permanent Linux workstation asset identity. Verify status, OS metadata, group and new telemetry before revoking any obsolete registration.
9. If the agent connects but metadata and group database lookup are undefined, collect manager logs, storage and service status. A controlled manager restart resolved this symptom during onboarding; coordinate an interruption and verify all central services and other agents. Do not manually modify the database.
10. Validate connection, inventory, file-integrity monitoring, configuration assessment, vulnerability visibility, and relevant journal collection.

## Stop conditions

Stop for an unexpected manager identity, certificate failure, duplicate active agent, unknown enrollment request, unauthorized network path, or instructions requiring credentials in shell history or public evidence.

## Validation gate

December 19: manager metadata recovery, local scan completion, manager-side FIM timestamps and event delivery verified. Controlled full reboot subsequently passed with automatic agent startup, manager FIM timestamps and 32 new alerts observed; revoked-key recovery, vulnerability visibility, auditd ingestion and broader failure/recovery tests remain open. No new enrollment access was opened. See the [commissioning journal](../build/commissioning-journal.md).

## Official reference

- [Wazuh Linux agent deployment](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)

December 21–22: agent connected, new telemetry and scoped ClamAV test confirmed centrally; configuration validity and health preserved during cleanup. Do not use historical agent IDs or Wazuh 4 tooling without version-specific validation. [Central acceptance](https://scott-renny.github.io/journal/wazuh5-production-acceptance.html).
