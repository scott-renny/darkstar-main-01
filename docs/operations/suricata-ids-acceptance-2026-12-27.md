# Linux workstation — Passive IDS deployment and scoped production acceptance
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Change window:** December 26–27, 2026 (Toronto). **Disposition:** owner-executed, scoped technical production acceptance of passive IDS passed December 27. Broader workstation hardening, formal assurance and independent recovery remain open.

## Implementation and safeguards

- Installed Suricata 8.0.9 from the version-specific OISF package repository on Linux Mint; the standalone updater conflicted with the engine's bundled updater, so the bundled version was retained. Installation was staged with service activation inhibited. Validated candidate configuration before live capture.
- Passive AF_PACKET capture on the active Wi-Fi interface with two workers; no inline forwarding or blocking. Restricted logs/configuration and corrected an octal file-mode configuration error. Native EVE JSON collection integrated with the existing Wazuh 5 platform on legacy server.
- Investigated repetitive session-traversal alerts and applied bounded per-source/destination-pair thresholds to two informational signatures. Preserved the underlying detections and did not suppress checksum, decoder or potential denial-of-service alerts. A separate 60-second header observation found 1,159 IPv4 frames with valid version nibbles, but the earlier intermittent decoder anomaly remains unresolved. No measured sustained Linux workstation telemetry reduction is claimed.
- First tuning deployment hit an evidence-script error, invoked rollback, and prior configuration hashes were verified before a successful retry. Normalized firewall comparison later matched both IPv4 and IPv6 policy; raw counters had differed. No policy changes or IPS activation.
- Transactional ET Open maintenance stages and validates candidates, compares classification metadata, keeps previous rules and a persistent interrupted-deployment marker, and uses blocking live reload. Manual identical-rule update, live reload and known-good interrupted-transaction recovery passed; changed-rule failure and actual interruption are not established. Timer and sensor boot enablement are active, with first unattended run and actual boot observation pending.
- Scheduled size-aware rotation reopened EVE and stats; the diagnostic engine log uses copytruncate (small loss window possible). Wazuh and Suricata held the current EVE file across three follow-up samples. Event data grew 111,713 bytes during the initial post-rotation observation. Logs retained mode 0640. Retention expiry and disk capacity over time still require review.

## Measured acceptance

| Check | Observed |
|---|---:|
| Active production rules after temporary test removal | 53,821 |
| Failed or skipped rules | 0 / 0 |
| Negative controlled requests producing test alerts | 0 of 3 |
| Positive controlled requests producing local alerts | 3 of 3 |
| Exact corresponding central alerts and attributed events | 3 of 3 |
| Unexpected test alerts | 0 |
| Interface packet counter at final activation checkpoint | 117,058 |
| Interface capture drops / invalid checksums at that checkpoint | 0 / 0 |
| Protected services active / failed units | 10 of 10 / 0 |

A benign test from legacy server used an exact payload, explicit Ethernet socket binding and a temporary workstation signature. Route checks stopped an unexpected default LAN path before transmission. Local events and centrally indexed events matched original timestamps, packet attributes, signature and sensor identity. Initial central query used the wrong timestamp field; the Wazuh 5 schema uses `@timestamp` and nested Wazuh agent identity. The corrected query returned exactly three correlated documents. Temporary signature removed; original hashes and rule count restored by live reload without changing the sensor process. Final startup and maintenance activation also preserved the process. These are point-in-time scoped checks, not universal detection accuracy or loss-free operation.

## Residual risks and next steps

- First unattended Linux workstation maintenance and actual reboot verification; changed-ruleset failure rollback, classification metadata changes, repeated rotation/retention expiry, longer-term performance, capacity and update/advisory checks.
- Visibility limited to the monitored Wi-Fi interface; overlay encryption, container/virtual interfaces, alternate link and wider network coverage not established. Decoder and multicast checksum anomalies require investigation; do not indiscriminately suppress. Selective IPS requires a separate reviewed design, local recovery access, safe rule selection, connectivity tests and rollback; no IPS, Windows endpoint IDS or WAF deployed by this change.
- legacy server Ethernet remained operational and preferred for internet traffic, but local traffic selected Wi-Fi due to the connected-route preference; Ethernet adapter reported gigabit half duplex. These are open findings, not proof of link failure. legacy server first unattended maintenance returned success in 19 seconds; no distinct-rule deployment claim.
- ClamAV on-access remains masked at the discovery checkpoint; scheduled scan evidence, broader firewall/container boundary and other endpoint hardening remain separate. Independent backup hardware deferred for months; local rollback is not independent backup or measured restore. All existing systems remain production until accepted successor commissioning.

Public record is sanitized; live addresses, interface names, private paths, raw test payloads, agent/document IDs, credentials and exact operational schedules are excluded. [Engineering journal](https://scott-renny.github.io/journal/linux-workstation-passive-ids-acceptance.html). No full compliance, formal risk acceptance or independent audit claimed.
