# Wazuh Agent Health and Re-enrollment

**Status:** Draft — scoped onboarding and connection recovery validated  
**Owner:** MAIN-01 Operations  
**Version:** 0.2  
**Last reviewed:** 2026-12-19

MAIN-01 is enrolled with the interim Atlas v1 manager. Agent 4.14.11 matches the manager, is held to avoid uncoordinated upgrades, and is enabled at boot. Manual enrollment was used with automatic enrollment and manager enrollment listener disabled. Do not enable the listener for routine recovery.

## Purpose

Detect and recover a failed Linux Mint Wazuh agent while protecting enrollment access, preserving the permanent asset identity, and avoiding duplicate registrations.

## Health checks

```bash
systemctl status wazuh-agent --no-pager
sudo journalctl -u wazuh-agent --since "1 hour ago" --no-pager
sudo ss -tpn
```

Validate on the manager that the expected MAIN-01 identity is active and recent events are arriving. Do not publish manager addresses, agent keys, enrollment credentials, or unredacted logs.

## Recovery sequence

1. Confirm system time, DNS, route, firewall state, and manager reachability through the approved network.
2. Review local agent logs and manager-side status.
3. Restart the service only after collecting relevant failure evidence.
4. Verify the configured manager, protocol, port, and certificate expectations without exposing secrets.
5. If the local key or manager record is invalid, approve re-enrollment and revoke the superseded record.
6. Prefer approved manual registration and secure key import; keep the enrollment listener disabled. Do not publish or paste an enrollment key into documentation.
7. Confirm the signed repository and manager-compatible agent version before installation or upgrade; coordinate the package hold with the manager lifecycle.
8. Enroll with the permanent MAIN-01 asset identity. Verify status, OS metadata, group and new telemetry before revoking any obsolete registration.
9. If the agent connects but metadata and group database lookup are undefined, collect manager logs, storage and service status. A controlled manager restart resolved this symptom during onboarding; coordinate an interruption and verify all central services and other agents. Do not manually modify the database.
10. Validate connection, inventory, file-integrity monitoring, configuration assessment, vulnerability visibility, and relevant journal collection.

## Stop conditions

Stop for an unexpected manager identity, certificate failure, duplicate active agent, unknown enrollment request, unauthorized network path, or instructions requiring credentials in shell history or public evidence.

## Validation gate

December 19: manager metadata recovery, local scan completion, manager-side FIM timestamps and event delivery verified. Controlled full reboot subsequently passed with automatic agent startup, manager FIM timestamps and 32 new alerts observed; revoked-key recovery, vulnerability visibility, auditd ingestion and broader failure/recovery tests remain open. No new enrollment access was opened. See the [commissioning journal](../build/commissioning-journal.md).

## Official reference

- [Wazuh Linux agent deployment](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-linux.html)
