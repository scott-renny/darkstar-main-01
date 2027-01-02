# Selective intrusion prevention — scoped acceptance, December 27, 2026
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**Disposition:** Owner-executed operational acceptance within the tested scope. This follows the [passive IDS commissioning](suricata-ids-acceptance-2026-12-27.md); that historical record remains unchanged.

The existing Suricata passive sensor and central event collection were preserved. A distinct, narrowly scoped prevention policy was staged with ten approved signatures; the passive production inventory remained 53,821 rules. Controlled prevention and permitted-traffic checks were used rather than enabling the entire detection inventory as blocking rules.

- One controlled local prevention event matched exactly at the central platform, with correct system attribution.
- Benign controls passed and the scoped prevention configuration survived a controlled reboot.
- Service health and firewall-policy reconciliation were checked. No failed systemd units were reported at the acceptance checkpoint.
- Daily signature review is audit-only: a signature update does not automatically authorize new blocking behavior.

## Acceptance boundary

This is selective host prevention, not full network IPS, complete traffic inspection, or guaranteed endpoint protection. Encrypted and forwarded/container traffic are outside the tested scope; fail-open behavior is an availability tradeoff, not a security guarantee. Wider visibility, changed-rule failure recovery, actual retention and independent restore remain unproven. Preserve existing recovery and review procedures; further enforcement changes require staged tests and authorization.

Raw telemetry, precise enforcement selectors, host addressing and local evidence paths are excluded. [Central acceptance](https://scott-renny.github.io/journal/scoped-security-hardening-and-validation.html) · [Program summary](https://github.com/scott-renny/darkstar-labs/blob/main/docs/security-maintenance-closeout-2026-12-28.md).
