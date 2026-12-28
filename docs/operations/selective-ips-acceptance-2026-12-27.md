# Selective intrusion prevention — scoped acceptance, December 27, 2026

**Disposition:** Owner-executed operational acceptance within the tested scope. This follows the [passive IDS commissioning](suricata-ids-acceptance-2026-12-27.md); that historical record remains unchanged.

The existing Suricata passive sensor and central event collection were preserved. A distinct, narrowly scoped prevention policy was staged with ten approved signatures; the passive production inventory remained 53,821 rules. Controlled prevention and permitted-traffic checks were used rather than enabling the entire detection inventory as blocking rules.

- One controlled local prevention event matched exactly at the central platform, with correct system attribution.
- Benign controls passed and the scoped prevention configuration survived a controlled reboot.
- Service health and firewall-policy reconciliation were checked. No failed systemd units were reported at the acceptance checkpoint.
- Daily signature review is audit-only: a signature update does not automatically authorize new blocking behavior.

## Acceptance boundary

This is selective host prevention, not full network IPS, complete traffic inspection, or guaranteed endpoint protection. Encrypted and forwarded/container traffic are outside the tested scope; fail-open behavior is an availability tradeoff, not a security guarantee. Wider visibility, changed-rule failure recovery, actual retention and independent restore remain unproven. Preserve existing recovery and review procedures; further enforcement changes require staged tests and authorization.

Raw telemetry, precise enforcement selectors, host addressing and local evidence paths are excluded. [Central acceptance](https://github.com/scott-renny/project-atlas/blob/main/docs/evidence/atlas-v1-selective-ips-2026-12-27.md) · [Program summary](https://github.com/scott-renny/darkstar-labs/blob/main/docs/security-maintenance-closeout-2026-12-28.md).
