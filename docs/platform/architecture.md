# DARKSTAR-MAIN-01 architecture

Operational Linux Mint Cinnamon engineering workstation, not a permanent household server or cluster node.

| Layer | Current baseline |
|---|---|
| Hardware | Ryzen 5 9600X, 32 GB, 1 TB NVMe, RTX 3050 |
| Trust | UEFI Secure Boot, LUKS/LVM, UFW, AppArmor baseline |
| Desktop | Two 1080p displays, Cinnamon, NVIDIA driver |
| Engineering | Git, VS Code, Python, AWS/Azure/GCP CLI, local KVM |
| Local cloud | Docker Engine/Compose, four Floci emulators and UI |
| Access | Scoped OpenSSH over Tailscale; NetBird migration planned |
| Recovery | Same-disk Timeshift snapshots; independent recovery pending DRP |

LT-01 is the authorized remote client. Atlas v1 remains the legacy server. HOST-01 is planned for consolidated shared homelab services and centralized SOC/security, AUTO-01 for dedicated orchestration (repository foundation established, deployment pending), and ARES for isolated cybersecurity exercises after training. BISHOP is a separate AI workstream; no deployed integration claimed here.

[Floci operations](../operations/floci.md) · [Hardening](../configuration/hardening.md) · [Validation](../testing/test-plan.md). Keep private addressing and credentials outside this public repository.
