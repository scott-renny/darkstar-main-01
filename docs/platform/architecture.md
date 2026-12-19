# DARKSTAR-MAIN-01 architecture

Operational Linux Mint Cinnamon engineering workstation, not a permanent household server or cluster node.

| Layer | Current baseline |
|---|---|
| Hardware | Ryzen 5 9600X, 32 GB, 1 TB NVMe, RTX 3050 |
| Trust | UEFI Secure Boot, LUKS/LVM, UFW, AppArmor baseline |
| Desktop | Two 1080p displays, Cinnamon, NVIDIA driver |
| Engineering | Git, VS Code, Python, AWS/Azure/GCP CLI, local KVM, Terraform, Ansible, PowerShell and Conftest |
| Local cloud | Docker Engine/Compose, four Floci emulators and UI |
| Local AI | Ollama 0.40.24, dedicated service account and loopback-only API; local Qwen3 4B GPU test passed; cloud linked but inference unvalidated; no SOC data routing |
| Access | Scoped OpenSSH over Tailscale; overlay readiness guard verified on service restart and full reboot; NetBird migration planned |
| Endpoint security telemetry | Wazuh Linux agent reporting to interim Atlas v1 manager via private overlay; auditd active, integration/rules pending hardening |
| Recovery | Same-disk Timeshift snapshots; independent recovery pending DRP |

LT-01 is the authorized remote client. Atlas v1 remains the legacy server. [HOST-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/host-01-scope.md) is planned for consolidated shared homelab services and centralized SOC/security (Ubuntu Server 26.04.1 LTS bare metal); [AUTO-01](https://github.com/scott-renny/darkstar-labs/blob/main/docs/automation-platform.md) is planned for dedicated orchestration (Debian 13 Stable bare metal, Kestra Core OSS selected, repository foundation established and runtime deployment pending); ARES remains deferred until training and Network+ are complete. Lab definitions, procedures and sanitized evidence are maintained in [DARKSTAR-LABS](https://github.com/scott-renny/darkstar-labs/blob/main/docs/lab-catalogue.md); this repository retains endpoint implementation and operational records. BISHOP is a separate AI workstream; no deployed integration claimed here.

[Floci operations](../operations/floci.md) · [Hardening](../configuration/hardening.md) · [Validation](../testing/test-plan.md). Keep private addressing and credentials outside this public repository.
