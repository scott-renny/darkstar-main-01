# Floci local multi-cloud lab — operational baseline
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Commissioned:** 2026-12-13 · Linux workstation

This environment supports local learning, lab work and experimentation, not production cloud equivalence.

One Docker Engine 29.10.2 / Compose 5.8.1 deployment serves AWS, Azure, GCP, OCI and the unified UI. The consolidated Compose file lives at `/opt/stacks/floci/compose.yaml`; prior fragments are retained locally in config-backup. All images are digest-pinned, four named data volumes are persistent, restart policy is unless-stopped, and no Docker socket is mounted.

| Service | Loopback port |
|---|---:|
| UI | 4500 |
| AWS | 4566 |
| Azure | 4577 |
| GCP | 4588 |
| OCI | 4599 |

## Operation

On the Linux workstation, run `cd /opt/stacks/floci && sudo docker compose ps`. Start with `sudo docker compose up -d`; inspect logs with `sudo docker compose logs --tail=100`. Do not remove volumes during routine maintenance. Review image digests and release notes before deliberate upgrades.

On the authorized laptop, run `ssh floci` and keep the tunnel open. Open http://127.0.0.1:4500 locally; APIs use the same loopback ports as the host. Close the tunnel with Ctrl+C. No LAN or public port publication is required.

## Security and troubleshooting

The prior SSH baseline prohibited forwarding. Local TCP forwarding was enabled narrowly for the five loopback destinations; source and key restrictions remain, and remote, agent, X11 and Unix socket forwarding remain disabled. An unauthorized forwarding destination was denied. The restriction applies to SSH forwarding, not arbitrary actions by an interactive shell user. Emulator requests accepted unsigned calls, so the host and tunnel boundary is essential.

The first tunnel attempt reported invalid public-key format and authentication failure. Key fingerprint and agent checks matched; verbose SSH later accepted the existing identity. Retrying succeeded without replacing keys; root cause unconfirmed. Preserve pre-change SSH backups and validate configuration before any reload. Roll back by restoring the previous forwarding restrictions if needed; rollback was not exercised.

## Acceptance

All four storage APIs passed creation, upload, retrieval/content comparison, container recreation persistence, remote retrieval after host reboot and deletion (HTTP 404). Docker, containerd, tailscaled and ssh were active after reboot; zero failed units. Four emulator health checks passed and browser UI access was confirmed; UI has no health check. Idle container memory was approximately 268 MiB at one observation, not a capacity benchmark.

Manual LUKS unlock is required after reboot. Independent backup and restore remain pending the disaster recovery plan. NetBird migration requires retesting. Advanced cloud services and production IAM behavior are not validated.

[Cloud engineering commissioning case study](https://github.com/scott-renny/darkstar-clouds/blob/main/multi-cloud/floci/README.md) · [Four-cloud curriculum](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/LAB-CURRICULUM.md) · [CLD-01 procedure](https://github.com/scott-renny/darkstar-labs/blob/main/docs/cloud/labs/CLD-01/README.md). Lab definitions and sanitized lab evidence are maintained in DARKSTAR-LABS; the Linux workstation record remains the operational baseline.
