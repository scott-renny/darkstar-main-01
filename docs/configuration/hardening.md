# MAIN-01 security baseline

| Control | Evidence and limit |
|---|---|
| Media and boot | ISO checksum and Rufus signature checked; Secure Boot enabled; dbx updated and USB boot tested |
| Encryption | LUKS/LVM root and swap; both passphrase slots tested; offline recovery and independent restore pending |
| Firewall | UFW active, incoming deny/outgoing allow/routed deny; libvirt and Tailscale rules require separate review |
| AppArmor | Active with mixed enforce/complain/unconfined profiles; not full endpoint coverage |
| SSH | Tailnet-only listener, authorized laptop source and key, no password/root login; Floci local forwarding narrowly allowed |
| Containers | sudo-managed Docker; no docker group grant or socket mount in Floci; loopback-only publication |
| Updates | Package integrity checks passed; automatic package/Flatpak updates configured, scheduled execution not verified |
| Isolation | Default KVM NAT is not an isolated adversary lab |
| Identity | Bitwarden agent and GitHub authentication tested; shared vault keys not hardware-bound |

NetBird migration planned. Wazuh enrollment, manager-side FIM and scoped event receipt verified December 19. The distro-independent CIS scan established a baseline for private GRC review. Auditd is active; custom audit rules and Wazuh audit ingestion are deferred. Complete risk-based hardening only after commissioning; tailor controls to the workstation role, document exceptions and retest. Broader formal assurance remains unverified. Keep secrets and private addressing outside public Git. [Floci access details](../operations/floci.md).

December 19 controlled reboot follow-up: Secure Boot remained enabled, Wazuh and auditd started automatically, and manager-side FIM and post-boot alerts were received. This is scoped operational recovery evidence, not verification of audit rules, immutable audit configuration, all applicable controls or formal conformity.

## Risk-based hardening lab support (December 19)

The [DARKSTAR-LABS integrated security validation plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-hardening-labs.md) cross-references existing lab IDs and acceptance gates. Steps 1–9 of the [Phase 1 read-only procedure](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-security-discovery.md) were observed and reviewed on December 19; the separate local configuration rollback rehearsal passed (scoped); the first workstation-local log collection change passed local checks; central receipt remains pending. Lab procedures and sanitized evidence stay in DARKSTAR-LABS; MAIN-01 owns operational configuration and acceptance, and private DARKSTAR-GRC owns governance records. Formal assurance and independent recovery remain open.

## Post-commissioning observation — December 19

The owner returned the initial status capture; intended host and recorded platform matched, Secure Boot enabled, zero failed units, six core services active/enabled, five authorized containers running (four provider health checks healthy), security service state and scoped listener inventory recorded. No configuration change or new service deployment. This verifies the initial observation only; effective network policy, detection coverage and formal acceptance remain open. See the linked DARKSTAR-LABS procedure and private governance evidence.

The subsequent read-only SSH policy inspection was consistent with intended restricted administration and scoped local forwarding for the inspected connection context. No access-policy change, fresh denial test or new recovery acceptance took place. More detailed configuration analysis is retained privately; effective firewall and workload access validation remain outstanding.

The compatibility firewall rule inventory and interface/forwarding state were observed on December 19. Host and workload-managed filtering layers were reviewed; the observed bindings and ingress restrictions were consistent with the scoped workstation design. Full native-hook, overlay-policy and active reachability validation remain separate. Exact rule matrix and observations are retained privately; no changes were made.

The subsequent native base-hook and workload/overlay status observation was consistent with the prior inventory and intended local scope. No new public sharing was reported. Current admin-policy validation and active authorized/denied path tests are distinct outstanding checks. No system or network change was made.

The subsequent audit subsystem and Wazuh agent status review captured the existing configuration and service health for risk-based detection engineering. Coverage and log-collection limitations are tracked in existing private governance findings, with no changes to service configuration or formal control acceptance.

Platform and patch-readiness discovery recorded AppArmor's mixed profile state, selected security package and PATH inventory, package-database integrity, intentional agent hold, timer scheduling and synchronized clock. No pending reboot marker was reported. Cached package metadata and timer activation are not patch-compliance evidence; verify Linux Mint's actual configured update mechanism separately. Scoped workloads must be reviewed before changing confinement. No installation, upgrade, profile change, hold change or formal assurance claim.

The Atlas v1 central monitoring status inspection confirmed version alignment, all three central services active, the existing MAIN-01 agent active and shared configuration synchronized. This is connection and configuration-distribution evidence, not new event delivery or full detection/response acceptance. Review shared policy scope before any workstation-specific collection changes; do not modify default-group policy for unrelated endpoints.

The shared group scope and configured response review confirmed that a broad group policy edit would be inappropriate for this workstation-specific collection gap. The inspected configuration files did not demonstrate the target audit source or configured active responses; effective collection and response validation remain separate. Prefer a narrowly scoped local validation and maintain the existing network and access configuration. No live change; require owner-approved recovery and tested change-specific rollback first, with independent recovery remaining distinct.

The pre-change technical inspection returned healthy services, adequate filesystem headroom and successful SSH/logcollector tests. Candidate audit and agent file metadata and kernel audit state were captured. Reuse commissioning console, unlock and boot-media tests at owner direction; independent backup/restore remains deferred. [Rollback preparation](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-audit-rollback-preparation.md) defines fresh protected before-state copies and scratch restoration, distinct from disaster recovery. No live configuration change or new restore performed yet.

The protected local before-state copy and scratch restoration of all four candidate audit/agent files passed byte and selected metadata checks; no live settings were overwritten. First scoped implementation is [local Wazuh audit log collection](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-wazuh-audit-collection.md), scoped to the workstation and agent-only restart with explicit owner approval and conditional reversal. The local collection change passed its candidate/installed configuration tests and agent-only restart health checks. Manager policy was not modified; independent backup remains deferred.

Owner authorized local Wazuh audit log collection; candidate/installed syntax, selected file metadata checks and restart of Wazuh agent passed, all six core services active and five agent processes running. Central receipt, audit rule coverage and sustained resource impact still unverified. [Temporary benign audit fixture and follow-up receipt validation](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-wazuh-audit-collection.md) prepared; no persistent audit rules authorized yet.

Initial one-file temporary audit validation loaded the intended rule and restored the no-rule runtime baseline with zero reported lost/backlogged events. Positive event was not confirmed by the inspection; no detection acceptance. Diagnose bounded log evidence first and conditionally repeat once with a new external write process. No persistent rule or service change; local Wazuh collection configuration remains installed.

A bounded read-only log recheck confirmed the original successful keyed audit write and zero keyed negative-control matches. No retest was required, and initial cleanup already restored the no-rule runtime baseline without reported loss. Local fixture accepted scoped; central alert correlation next. Initial query no-match retained as an observation, cause unverified; no new system configuration changes or persistent audit rule.

Central verification correlated the original benign audit write to the exact manager alert, rule 80781 level 3, with intended agent active and synchronized. Scoped local generation and central alert are verified; dashboard ingestion, sustained loss/volume, full detection coverage and independent recovery remain distinct. [Initial risk-based audit baseline](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-audit-baseline.md) is authorized and loaded as narrowly scoped runtime-only write/attribute rules; no permanent rules applied yet.

Initial audit runtime baseline passed: 26 b64/b32 rules across 13 scoped configuration targets, audit mutable with zero reported lost/backlogged events and all six core services active. Rule-load interval log growth recorded privately; not a sustained rate. Next persist exact validated audit candidate without reloading kernel rules or restarting services. Boot persistence, operational receipt, retention and broader assurance remain separate.

Owner approved persistence of the exact 26 validated rules. New 50-darkstar-security.rules root:root 0600; generated rule comparison passed and augenrules --check returned No change. Active rules unchanged, audit enabled=1 and lost/backlog=0, six core services active; auditd enabled with post-start rule load configured (ignore_errors=yes, so service health alone does not prove startup success). No runtime reload or restart. Read-only actual policy-event receipt and log-volume observation prepared; retention sufficiency, boot verification and independent recovery remain outstanding.

Read-only post-persistence check found three successful keyed audit events for the authorized rule files, zero lost/backlogged events, and one current log with ample filesystem headroom. Existing 8 MiB rotation setting, five-file count and suspend-on-critical-space/disk-error actions were observed, not changed; sampled span includes pre-policy activity, so no guaranteed retention or steady-state rate. Actual event manager correlation is prepared; no new synthetic events or configuration change.

Atlas v1 correlated all three actual authorized audit policy-change events (one rule 80790, two rule 80781; all level 3) with intended agent active/synchronized, exact timestamp/serial/path/key/source and no partial/malformed entries. Scoped operational local-to-manager audit monitoring accepted; retention sufficiency, wider target coverage, startup and independent recovery remain open. Next [ClamAV endpoint protection preflight](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-clamav-preflight.md): distro packages, Wazuh 4.14 syslog route, compatibility/rollback and bounded detection validation; no ClamAV installed yet.
