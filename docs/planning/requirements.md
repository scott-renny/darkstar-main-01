# Current requirements — December 13, 2026
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

The Linux Mint Cinnamon workstation serves as the daily engineering workstation for DARKSTAR SYSTEMS: development, administration, cloud labs, documentation, creative work and later streaming. Right-size now, expand only for demonstrated need. No Kubernetes cluster or permanent household hosting on this workstation.

Installed baseline: Ryzen 5 9600X, MSI MAG B850 Tomahawk MAX WiFi, 32 GB DDR5, Samsung 9100 PRO 1 TB, RTX 3050 6 GB, MSI A15 360 cooler, RM850e and MUSETEX case. RTX 3060 12 GB is a staged future upgrade. Two 1080p displays are operational; further displays are optional.

Require LUKS, Secure Boot, least-privilege access, UFW, AppArmor review, verified media, documented changes and independent recovery under DARKSTAR-GRC. Require free and open-source software for new infrastructure selections; proprietary exceptions require explicit owner approval. Existing proprietary desktop applications and cloud learning tools are separately scoped. Use local Docker for Floci and disposable KVM guests as needed. shared-services platform owns planned consolidated homelab hosting and centralized SOC/security; Windows endpoint is the Windows education and remote administration client; ARES is a separate future isolated lab. No additional hardware or orchestration without need.

See [acceptance tests](../testing/test-plan.md) and [architecture](../platform/architecture.md).
