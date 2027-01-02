# Milestones
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**System:** Linux workstation  
**Status:** Installed desktop; scoped engineering commissioning passed; final acceptance and hardening open.  
**Evidence baseline:** User-confirmed work through 2026-12-19. See the [December 5–6 commissioning follow-up](../build/commissioning-journal.md#entry-002--security-configuration-and-validation).

## 1. Hardware, firmware, and first POST

- [x] Assemble the initial Ryzen 5 9600X / 32 GB / 1 TB NVMe / RTX 3050 configuration.
- [x] Reach BIOS and installer video through the discrete GPU.
- [x] Correct initial RAM placement to the recommended A2/B2 slots and reach BIOS.
- [x] Record BIOS 2.A40 and the BIOS-protection settings.
- [x] Enable Secure Boot and enroll the needed CA/module-signing keys for the NVIDIA driver path.
- [x] Capture a point-in-time NVMe SMART health reading.
- [x] Complete short CPU, memory and GPU load tests.
- [ ] Extended uptime and combined-load assurance.
- [x] Record short-load thermal results.
- [ ] Individually verify cooler/fan operation.

## 2. Linux Mint deployment

- [x] Verify Linux Mint 22.3 installation media and Rufus signature.
- [x] Install Linux Mint 22.3 Cinnamon with LUKS encryption and LVM.
- [x] Record the hostname, kernel, encrypted layout, firmware, and Secure Boot state.
- [x] Install the recommended NVIDIA driver and reach the desktop.
- [x] Clear the recorded package updates; `dpkg --audit`, `apt check`, and `apt list --upgradable` checks passed.
- [x] Validate each LUKS passphrase in its assigned slot.
- [ ] Test alternate-passphrase boot and the recovery procedure.

## 3. Applications and development environment

- [x] Install core desktop tools, including ChatGPT Desktop, Slack, VS Code, Git, VLC, Discord, and OBS Studio.
- [x] Install or verify recorded cloud/engineering tools, including GitHub CLI, AWS CLI 2.43.3, Azure CLI 2.94.0, and Claude Desktop/Code.
- [x] Install Virtual Machine Manager and verify QEMU/KVM connection after correcting group membership.
- [x] Install Tailscale and enable its service; upgraded to 1.106.6 on December 18.
- [x] Authenticate Tailscale and apply the interim access policy.
- [x] Record AWS, Azure, and Google Cloud CLI installations.
- [x] Install Terraform, isolated Ansible, PowerShell and Conftest; validate versions, local Ansible ping and synthetic policy checks.
- [x] Commission loopback-only Ollama and validate synthetic local GPU inference.
- [x] Link Ollama cloud device; record cloud inference blocked by payment requirement.
- [x] Pass final package, storage, service and local workload health checks.
- [ ] Validate Ollama post-install reboot startup; cloud inference remains optional and unvalidated.
- [ ] Validate staged dual-GPU hardware and placement when upgraded (3060 primary, 3050 secondary).
- [ ] Complete Claude authentication/MCP permissions and cloud sign-in/functional checks.
- [x] Boot disposable live VM and verify networking.
- [x] Verify GitHub SSH and CLI authentication and clone a repository from the workstation.
- [x] Verify Nextcloud sync and non-root Wireshark capture.
- [ ] Validate DBeaver and Remmina workflows.
- [x] Install Docker and commission Floci; shared homelab hosting and centralized SOC/security remain planned for shared-services platform.

## 4. Recovery and system protection

- [x] Correct Timeshift's initial `/boot` target selection to RSYNC on the encrypted root and create a first snapshot.
- [x] Create commissioning Timeshift snapshot.
- [ ] Test restore under DRP.
- [x] Boot recovery media before and after Secure Boot dbx update.
- [ ] Configure and test an independent backup target.
- [x] Complete Wazuh agent installation, manual enrollment, private-overlay telemetry and manager-side FIM verification.
- [x] Install and enable auditd; record initial configuration assessment.
- [x] Validate SSH readiness repair through a Tailscale restart and successful laptop login.
- [x] Perform full controlled reboot after SSH and Wazuh changes; core services, authorized SSH, Floci startup and manager-side FIM/alerts verified.
- [ ] Review firewall policy, assess benchmark applicability, configure auditd collection and complete risk-based hardening after commissioning.
- [ ] Complete thermal, memory, and broader system acceptance tests.

## 5. Displays and desktop

- [x] Configure two 1920×1080 displays at 60 Hz.
- [x] Apply DARKSTAR wallpaper/theme, matching icons and pointer, independent panels, clock/date, and screenshot shortcut.
- [x] Select different login and lock-screen images.
- [x] Fix reversed LightDM display order with a persistent initialization script and verify after restart/reboot.
- [x] Configure and verify a persistent red OpenRGB profile with autostart; the controller zone can drive the shared red effect, and resume remains untested.
- [ ] Complete remaining Cinnamon workflow preferences and full peripheral integration.

## 6. Connectivity and broader deployment

- [x] Verify key-based access from the designated laptop to the workstation and record the scoped denial tests.
- [x] Verify direct key-based access to the legacy server from the workstation and laptop.
- [ ] Revisit the legacy compatibility grant and evaluate the planned NetBird migration.
- [x] Linux workstation Wi-Fi and legacy server connectivity verified; Ethernet reassigned to legacy server pending shared-services platform.
- [ ] Complete the Windows 10 data audit and migration after Linux workstation commissioning.
- [ ] Configure streaming after core stability and security acceptance.
- [ ] Complete acceptance review and document cutover readiness.

A checked item records a completed action or check. It does not imply that every related system acceptance criterion has passed.
