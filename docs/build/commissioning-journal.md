# Linux workstation Commissioning Journal
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

## Entry 001 — Build, deployment, and commissioning record

**System:** Linux workstation  
**Earlier project name:** original workstation build  
**Event period covered:** 2026-11-28 through 2026-12-05  
**Status at last recorded check:** Installed and operating at the desktop; commissioning and acceptance remain in progress.

This entry records the hardware build, Linux deployment, software configuration, successful checks, problems and fixes, and open validation. “Completed” means the described action or check was recorded; it does not mean the complete workstation passed final acceptance.

### 1. Initial hardware baseline

- AMD Ryzen 5 9600X
- MSI MAG B850 Tomahawk MAX WiFi
- MSI MAG CORELIQUID A15 360
- 32 GB DDR5 (2 × 16 GB)
- 1 TB NVMe system drive
- MSI RTX 3050 Ventus 2X 6G OC
- Corsair RM850e (2025), 850 W
- MUSETEX case

The RTX 3050 is the installed initial GPU. The MSI RTX 3060 Ventus 2X 12G OC V1 remains a staged future primary GPU. Exact NVMe model was not recorded.

### 2. Installation media and first startup

The Linux Mint ISO checksum and Rufus signature were verified before the USB was used. Early checksum commands returned “path not found” because the ISO had not finished downloading and the assumed filename/path was not yet correct. After the download, the correct file was located and verified. The installer USB was a Lexar 64 GB drive.

At first startup, the monitor showed the ViewSonic splash and then reported no input. The DRAM debug light stayed on with the memory initially in slots 1 and 3. A long power-button hold did not shut the machine down; power cycling at the PSU was also used. HDMI was moved from the motherboard output to the discrete RTX 3050. BIOS and installer output were then visible through GPU HDMI. The memory was reseated in the recommended A2/B2 slots. BIOS access was subsequently confirmed.

The record establishes that video output worked through the GPU and the system entered BIOS. It does not establish why the original memory placement or video path produced the startup symptoms.

### 3. Cooling and firmware troubleshooting

The AIO pump began connected through the fan hub. During troubleshooting, its connection was moved to CPU_FAN1, then SYS_FAN1; the last recorded arrangement has the AIO connection on the CPU header and the fan hub on a SYS_FAN header. The radiator-fan lead and ARGB/fan-hub wiring were also reviewed. The exact result of each intermediate wiring arrangement was not separately recorded, so physically recheck the final wiring before relying on it.

The GPU fans were observed spinning. A later BIOS reading showed CPU temperature 42°C and motherboard temperature 32°C; both were assessed as normal at that time. CPU temperature had earlier been noted as rising in BIOS, which prompted continued cooling checks. No sustained-load temperature, pump-speed log, burn-in, or thermal acceptance test is recorded.

The BIOS audit recorded these settings as enabled: Fan Fail Warning, CPU Over Temperature Alert, System Power Fault Protection, SVM, IOMMU, and Pre-boot DMA Protection. MSI Driver Utility Installer was disabled. The settings were reported to persist after restart. Secure Boot was initially greyed out during the review; it was later enabled. The recorded post-install state also confirms Secure Boot enabled. The Canonical Master CA and a local module-signing key were enrolled for the selected NVIDIA driver path. Key material is intentionally excluded from this record.

### 4. Linux Mint installation and verification

Linux Mint 22.3 Cinnamon was installed on the 1 TB NVMe with full-disk encryption (LUKS) and LVM. The system hostname is `WORKSTATION_HOSTNAME`.

Recorded layout:

| Partition or volume | Size | Role |
|---|---:|---|
| EFI system partition | 512 MB | FAT32, `/boot/efi` |
| `/boot` | 1.7 GB | ext4 |
| Encrypted container | 929.3 GB | LUKS container holding LVM |
| LVM root | 927.4 GB | ext4, mounted at `/` |
| LVM swap | 1.9 GB | swap |

The post-install record reports kernel `6.14.0-37-generic`, MSI firmware `2.A40` dated 2025-06-19, x86-64 architecture, and Secure Boot enabled. The recommended NVIDIA driver was installed and the desktop was reached. The system update backlog was cleared; `dpkg --audit` returned no findings, `apt check` passed, and `apt list --upgradable` showed no remaining packages at the recorded check.

### 5. Applications and developer tooling

Confirmed installed or launch-verified by the end of the recorded work:

- ChatGPT Desktop (`.deb` package; installed and pinned to the panel)
- Slack, Visual Studio Code, Git, VLC, Discord, and OBS Studio
- Flameshot
- LibreOffice
- GitHub CLI (`gh`) installed; GitHub authentication is still pending
- AWS CLI 2.43.3; the downloaded archive signature returned “Good signature.” GPG also reported that the key was not certified in the local trust database; no signature mismatch was reported.
- Azure CLI 2.94.0
- Tailscale 1.106.4; service enabled, but authentication deferred
- Virtual Machine Manager with QEMU/KVM
- Claude Desktop 18.35363.2; launch verified
- Claude Code 2.1.337; version verified after fixing PATH
- OpenRGB 1.1 AppImage
- Timeshift

Nmap and Zenmap were reported installed. Python/development tools and other reviewed utilities were part of the setup sequence, but versions and a complete package inventory were not captured.

Installation issues and unresolved package state:

- The first Slack download was an RPM package, which was not the correct package for Linux Mint. A `.deb` package was downloaded and installed.
- A Visual Studio Code `.tar.gz` download was initially selected; the official `.deb` path was then used, and VS Code was confirmed installed.
- A DBeaver search returned “no matching packages.” The official download route was discussed, but a completed DBeaver installation is not confirmed.
- Nextcloud/FileZilla and Remmina were discussed during setup; the final install state for these applications is not clear enough to claim.
- Docker was deliberately deferred for shared-services platform rather than installed on Linux workstation.
- GitHub, AWS, Azure, and Claude account authentication, plus Claude MCP/project permissions, remain pending.

### 6. KVM connection issue and correction

Virtual Machine Manager was installed and `libvirtd` was active, but the QEMU/KVM connection initially failed. The account lacked membership in the `libvirt` and `kvm` groups. The account was added to both groups and the system was restarted. The QEMU/KVM connection then succeeded.

This verifies the manager-to-hypervisor connection. Creating and booting a virtual machine, networking it, and testing snapshots or recovery remain unverified.

### 7. Backup and recovery

Timeshift was installed. Its first configuration selected the `/boot` partition by mistake, leaving no snapshot. The target was corrected to the encrypted root device (`dm-1`) with RSYNC. A first snapshot was created and verified.

This is a local system snapshot, not an independent backup. A restore test and independent backup target are still pending.

### 8. Display and desktop configuration

The system was first configured with one monitor; by the December 5 configuration session, two 1920×1080 monitors at 60 Hz were in use. The recorded X display layout places HDMI-1 at the left position and HDMI-0 at the right, with HDMI-0 primary.

The DARKSTAR desktop appearance was customized with a dual-monitor wallpaper, black/red theme, matching icons and window decorations, pointer theme, independent monitor taskbars, a digital clock/date, and a screenshot shortcut. Separate login and lock-screen images were selected. The power/display timeout was set to 15 minutes after a “Never” option was unavailable. The screenshot workflow initially failed twice; the user later obtained the screenshot, but the exact corrective step was not recorded.

A LightDM problem caused the login-screen wallpaper order to appear reversed across the monitors. Before changing configuration, `/etc/lightdm` was copied to a dated backup under `/root`. A persistent LightDM initialization script was then used to set the monitor order while preserving the NVIDIA setup. Restarting the display manager/rebooting verified the corrected order. The rollback approach was documented. The exact script contents are not reproduced here.

### 9. RGB lighting

OpenRGB 1.1 was run from its AppImage. Its udev rules were generated at `/etc/udev/rules.d/60-openrgb.rules`, then the rules were reloaded and triggered without errors. OpenRGB detected two Corsair DDR5 modules and an MSI Mystic Light controller.

The case fans were not supported as controllable devices. Several device/effect attempts made no visible change; setting a color also caused the fan lights to go out while the fan motors continued spinning. The final recorded state is a persistent red profile with autostart verified. Fan-light control remains limited; the loss of illumination did not indicate that the fans themselves stopped.

### 10. State at the December 5 cutoff

The [December 5–6 follow-up](#entry-002--security-configuration-and-validation) records later changes to this baseline.

The system has a working, encrypted Linux Mint desktop; BIOS protections and Secure Boot/MOK setup were recorded; two-monitor use, the LightDM order correction, KVM connection, a first Timeshift snapshot, and the red RGB profile were verified.

The following are not complete in the available record:

- Full hardware stability and sustained-load thermal validation
- Memory and storage stress/health testing
- Backup restoration and an independent backup
- Final peripheral integration and full application inventory
- Authentication for GitHub, AWS, Azure, Tailscale, and Claude
- VM creation and workload validation
- Key-based SSH on Windows endpoint → Linux workstation, Linux workstation → legacy server, and Windows endpoint → legacy server
- The temporary Wi-Fi/Ethernet handoff to Windows endpoint
- Firewall policy review, full system hardening, and final acceptance
- The later Windows 10 file audit/migration
- Streaming setup and broader DARKSTAR ecosystem work

The host firewall is enabled, but its rules and the connections they allow or block have not been fully validated. The SSH routes and temporary network change are planned, not configured or tested. Linux workstation is not yet documented as fully hardened or accepted for primary-workstation cutover.

### Related GitHub records

- [Hardware assembly and first POST](build-day.md)
- [Linux Mint deployment](../configuration/linux-mint.md)
- [Desktop, display, login, and RGB configuration](../configuration/desktop.md)
- [Portfolio journal entry](https://scott-renny.github.io/journal/building-linux-workstation.html)

## Entry 002 — Security, configuration, and validation

**Event period covered:** 2026-12-05 to 2026-12-06  
**Status:** Operational workstation. Final commissioning and acceptance remain open.

This entry records changes and checks since [Entry 001](#entry-001--build-deployment-and-commissioning-record). **Verified** refers to command or test output in the session record. **Reported** refers to operator confirmation or the session's description of a screenshot. **Deferred** means work was explicitly left for later. Where a cause or broader result could only be inferred, the record leaves it unconfirmed.

### Desktop and software

The existing [desktop record](../configuration/desktop.md) covers the Cinnamon theme and panels, the reboot-tested LightDM display-order fix, and the persistent OpenRGB red profile. The follow-up clarified that the case fans did not appear as independent devices. The MSI controller’s ARGB zone could light the fans, AIO, and RAM together with the red preset. The operator confirmed the revised red profile after restart. Resume was configured and remains untested. See the [Linux Mint deployment record](../configuration/linux-mint.md) for the original application inventory, packaging fixes, KVM group-membership fix, and first Timeshift snapshot.

- **Reported:** DBeaver Community 26.3.0 was installed through the vendor DEB after Software Manager did not find it. Remmina and Nextcloud Desktop with Nemo integration were installed. Database connections, Remmina sessions, and Nextcloud sync remain untested. Nemo over SSH/SFTP was selected instead of FileZilla.
- **Recorded:** draw.io Desktop 32.8.0, Bruno 4.4.0, Flatseal 2.4.1, and Wireshark were installed. The operator reported configuring non-root Wireshark permissions. Capture and authenticated API workflows remain untested. GIMP, Kdenlive, Chrome, Mission Center, and Psensor were reported installed or opened. Fan and pump readings were unavailable in Psensor.
- **Verified:** The Claude Code installer placed the binary outside the shell PATH. After the PATH change, the version check returned 2.1.337. Claude authentication and MCP permissions remain open.
- **Verified:** GitHub SSH and CLI authentication worked with a dedicated vault identity, and a repository was cloned by SSH in VS Code. VS Code sign-in and a Copilot Chat response also worked after Copilot Free activation. A write from this workstation was not exercised.
- **Recorded:** AWS CLI version output identified kernel 7.0.0-44-generic during the follow-up. The earlier deployment record's 6.14.0-37-generic remains the installation baseline.
- **Recorded:** Native Steam was installed and launched. The operator confirmed mobile Steam Guard. The screenshot review identified Proton Experimental as the selected compatibility tool and Steam Cloud, background recording, and autostart as off. Final game-details and playtime visibility settings are unconfirmed. Game compatibility, performance, and streaming remain to be tested.
- **Verified:** Google Cloud CLI 594.0.1 was added through a dedicated APT signing keyring. The cloud tooling record also lists AWS CLI 2.43.3 and Azure CLI 2.94.0. AWS and Azure tooling and the existing Google Cloud Code integration were recorded in VS Code. Cloud sign-ins and provider operations were deferred.
- **Verified:** APT showed no upgradable packages at the final check. The Claude Desktop repository still emitted an i386 index notice. Suggested cleanup involving old NVIDIA firmware was left for review.

### Restricted remote administration

Tailscale was authenticated. The broad default policy was replaced with an interim grant allowing only the designated laptop to reach the workstation on TCP/22, alongside deliberately broader compatibility for traffic to the legacy server. The original policy backup was operator-confirmed. Tailscale SSH was disabled in the policy. NetBird is planned and remains undeployed for this access path.

OpenSSH Server 9.6p1-3ubuntu13.20 was staged with its service and socket masked during installation. Syntax and effective configuration checks passed. The service was enabled with a Tailscale dependency and the socket stayed masked. The listener was observed on the Tailscale IPv4 interface only. The configuration required a dedicated, source-restricted Ed25519 identity and public-key authentication. Root login, password and keyboard-interactive authentication, and forwarding were disabled. Strict permissions, an authentication attempt limit, a short login grace period, and verbose logging were configured.

UFW was enabled with an inbound default of deny and no custom SSH opening. The recorded firewall chain order put Tailscale ahead of UFW. The tailnet grant, listener binding, and OpenSSH authentication controls were therefore each relevant to the access decision. Full firewall and legacy policy review remain open.

The Linux desktop initially selected GNOME Keyring as the default SSH agent. Bitwarden's Flatpak socket was tested and selected per host, keeping the desktop session default in place. The first workstation-to-server attempt failed because OpenSSH had no usable identity. Selecting the Bitwarden agent socket and the separate legacy-server identity restored access. On the Windows laptop, the running native OpenSSH agent conflicted with Bitwarden's agent. The legacy key path was checked first. Only the native agent service was then stopped and disabled, preserving the Windows SSH client and existing keys. After Bitwarden restarted and the vault was unlocked, the intended identity was visible. Per-host identity selection and fingerprint comparison were used. The first workstation connection aborted after host trust. Its cause remains unconfirmed, and a verbose retry succeeded with the controls in place.

| Check | Recorded outcome |
|---|---|
| Designated laptop → workstation with intended identity | **Verified:** public-key login succeeded. |
| Same laptop with agent disabled | **Verified:** server returned `Permission denied (publickey)`. |
| Legacy server → workstation over Tailscale | **Verified:** connection timed out on this test. |
| Physical LAN → workstation | **Verified:** ping responded and TCP/22 failed. |
| Laptop → legacy server and workstation → legacy server | **Verified:** both legacy SSH paths worked after the policy change. |
| Laptop → workstation after workstation reboot and vault unlock | **Reported:** screenshot review recorded a successful reconnect. |

These outcomes apply to the tested routes and conditions. The interim compatibility grant for the legacy server remains broader than the workstation rule. AppArmor profile counts were recorded, with a mix of modes; full workload confinement was not established. Automatic APT and Flatpak updates were reported configured. Their first scheduled run was not verified.

### Encryption and recovery

- **Verified:** Secure Boot was enabled. The LUKS container backs root and swap through LVM. The EFI and separate boot partitions are outside that container.
- **Verified:** The original LUKS passphrase was retained in slot 0 and a second one added in slot 1. A separate cryptsetup test-passphrase check succeeded for each slot. Bitwarden storage was **reported** by the operator. Booting with the alternate passphrase and performing a restore remain untested.
- **Reported:** The Linux Mint installer USB was detected and mounted. The live USB boot test under Secure Boot was deferred.
- **Verified:** The firmware scan offered Secure Boot dbx 20241101 → 20260707, which requires a restart. The scan offered no BIOS or SSD firmware updates via LVFS. Signed shim and GRUB packages and fwupd were present. The dbx update was deferred before application. Recovery media compatibility after the update remains untested.
- **Deferred:** Independent encrypted recovery backup, offline recovery credential copy, LUKS header backup, final Timeshift snapshot, and representative restore testing.

### NVMe SMART and remaining acceptance

GNOME Disks was reported to show no SMART view for the drive, so `nvme-cli` (package version `2.8-1ubuntu0.1`) was installed and used. The Samsung 9100 PRO 1 TB returned 31 °C, 100% available spare (10% threshold), 0% percentage used, zero critical warnings, zero media/data-integrity errors, and zero error-log entries. The controller logged four unsafe shutdowns. The record does not establish their cause. This was a point-in-time health read. System stability under sustained load and a drive self-test were not established.

Remaining work includes memory and thermal stability, NVIDIA driver and firmware package review, recovery media boot before the dbx change and validation afterward, independent backup and restore, final application and peripheral checks, a VM workload test, and the remaining acceptance review.


## Entry 003 — Legacy workstation migration checkpoint (2026-12-12; follow-up 2027-01-01)

On 2026-12-12, the legacy Windows 10 desktop was reconnected after approximately two weeks without AC power. Fans and lights operated and faint startup activity was audible, but the monitor reported no input. POST was not confirmed. A 30-minute AC standby trial produced no improvement. A depleted CMOS battery was suspected, not diagnosed; the migration audit was deferred and no data was transferred or sanitized.

**Follow-up — 2027-01-01:** The CMOS battery was replaced. The desktop subsequently reached POST and ASUS BIOS setup, and the existing Windows installation booted successfully. Initial hardware enumeration and drive reliability counters were collected. This demonstrates functional startup recovery after the intervention, but does not conclusively establish the original root cause or qualify the system for handover. A non-working chassis fan, memory and extended storage diagnostics, data preservation, repeat cold-boot/settings-retention tests and Linux Mint compatibility remain outstanding. No drive was erased and no operating system was installed.

The independent personal-system case study is the authoritative technical record: [ITC-2026-002 — Legacy Desktop Recovery, Linux Migration & Asset Repurposing](https://github.com/scott-renny/it-technical-case-studies/tree/main/cases/2026/ITC-2026-002-legacy-desktop-recovery). This commissioning journal records the migration dependency and outcome without duplicating that case's diagnostic evidence. Preserve original storage until recovery, migration and disposition gates are satisfied.

## Entry 004 — Laptop remote-access follow-up (2026-12-12)

The designated Windows laptop was renamed Windows endpoint; overlay identity was retained and legacy server access passed. Linux workstation was offline, so its SSH path was not retested. The laptop configuration still selects a public identity file, consistent with the previously documented Bitwarden agent arrangement in Entry 002. The native Windows OpenSSH agent was intentionally disabled during that commissioning session. Verify the Bitwarden agent, vault unlock and intended identity before changing credentials; repeat the authorized login and relevant denial tests when Linux workstation is available. No workstation-side changes were made.

## Entry 005 — December 13 commissioning and Floci

Short CPU, memory and GPU tests passed; see [benchmark evidence](../testing/benchmarks.md). Recovery USB boot passed before and after dbx 20260707; fwupd initially reported expected version versus null, but subsequent device inventory confirmed the target version. Cause of the historical verification error is unconfirmed. Disposable Mint VM boot and networking passed; no persistent guest disk tested. Non-root Wireshark capture passed. A failed casper-md5check unit referenced missing live-media files; disabling the obsolete check and resetting failure returned zero failed units. Package checks passed.

Nextcloud certificate trust was corrected using the verified internal CA rather than bypassing TLS. Upload then failed closed because the antivirus socket bind pointed to an obsolete inode. Restarting the application container restored sync; permanent directory-bind correction remains unverified. Core peripherals were moved; Bluetooth gamepad bonding/connectivity remains unresolved. Overnight black-screen cause remains unconfirmed; extended uptime testing open.

[Floci operations](../operations/floci.md) records Docker installation, digest-pinned four-provider stack, restricted SSH forwarding, transient authentication failure, persistence and reboot tests, and cleanup. Independent recovery is deferred by owner until DRP decisions. See [current acceptance](../testing/test-plan.md).

## Entry 006 — Maintenance, SSH resilience and SOC onboarding (2026-12-18/19)

**Scope:** Operational commissioning of the Linux Mint engineering workstation. This retrospective record is based on owner-supplied terminal results, not an independent live audit. Prior December 13 test results remain valid at their recorded scope.

### Package maintenance and remote access

- The package update pass completed, package dependency and dpkg integrity checks passed, and Tailscale was upgraded to 1.106.6. The existing Wazuh version hold is intentional (manager compatibility).
- After the Tailscale upgrade, OpenSSH failed to bind its configured overlay address while the interface was not yet ready. Local console diagnosis showed the service failed with a bind error rather than an SSH credential failure. Starting SSH after interface readiness restored access.
- A separate systemd SSH drop-in now waits for the configured overlay address before starting the daemon, with a bounded 60-second check. Existing service dependency and restricted binding were retained; no broader listener was introduced.
- Systemd configuration verification, SSH syntax validation and an SSH service restart passed. A deliberate Tailscale service restart then exercised the original failure path: the readiness check waited about two seconds and succeeded; SSH and Tailscale were active, the listener remained restricted to the overlay, and the authorized laptop successfully authenticated remotely. No failed units were reported. **Full reboot with the new drop-in remains pending.**

### Endpoint monitoring and triage

- A Wazuh agent matching the current legacy server manager (4.14.11) was installed using the signed vendor repository after signing-key fingerprint verification. The package is held against uncoordinated upgrades. Manual enrollment used a newly issued identity/key without opening the disabled enrollment listener; automatic enrollment was disabled, and private-overlay transport was verified.
- The agent connected, but the manager initially displayed undefined status, missing OS/group metadata and database errors. After evidence review, a controlled manager restart resolved the registration issue without manual database edits. Manager, indexer and dashboard reported active; both workstation and laptop agents reported active. The agent database and default group were present.
- The Linux workstation agent was enabled at boot and restarted. Locally, file integrity scanning, configuration assessment and system inventory completed; manager-side FIM start/end times and 207 alerts after the restart cutoff were observed, including SSH/PAM and sudo events. This verifies scoped telemetry delivery, not coverage of every source or vulnerability detection.
- Repeated rootcheck warnings were investigated: OpenRGB was running from a user-owned FUSE AppImage mount; the user could stat the mount while root received permission denied. That observation supports a likely false positive for this specific mount anomaly, not proof of a compromise-free host. Detection remains enabled and no broad exclusion was applied.
- The distro-independent CIS assessment ran and established a pre-hardening baseline. Detailed check results, applicability decisions and remediation priorities belong in private GRC records. The scan is not a certification or compliance determination.
- Auditd was installed, enabled and active; the kernel audit status showed no lost records or backlog at the check. No custom audit rules or Wazuh audit-log collection were present. Targeted configuration and validation are reserved for the post-commissioning hardening phase.

### End-of-session baseline

| Check | Observed result |
|---|---|
| OS / kernel | Linux Mint 22.3 Cinnamon, 7.0.0-44-generic |
| Package integrity / remaining upgrades | apt check and dpkg audit passed; no upgrades reported; intentional Wazuh hold |
| Services | SSH, Tailscale, Docker, Wazuh and auditd active; zero failed units |
| Storage / memory | 762 GiB available on root; 26 GiB available memory |
| Graphics | RTX 3050 6 GB; NVIDIA 595.112.07; idle point-in-time temperature 24°C |
| Boot / encryption | Secure Boot enabled; existing LUKS/LVM layout observed |
| Connectivity | Windows endpoint SSH after Tailscale restart passed; Wazuh private-overlay telemetry received |
| Reboot | No package-triggered reboot requirement reported; controlled reboot acceptance still pending |

Development inventory: Git, GitHub CLI, VS Code, Python 3, AWS/Azure/Google Cloud CLIs, Docker and virsh detected. Bitwarden, Flatseal, OBS Studio and Mission Center listed as Flatpaks. PowerShell, Terraform, Ansible and Ollama were not installed on Linux workstation at the inventory check; none is an unconditional commissioning requirement. Docker's non-elevated socket permission denial was consistent with the existing sudo-managed model; no permission expansion made. Previous Floci and KVM test evidence is retained rather than repeated.

### Acceptance boundary and next steps

Finish a controlled full reboot with console unlock available, validate restricted SSH from Windows endpoint, Wazuh agent/manager receipt, service startup, and relevant workload health. Extended uptime, sleep/resume, combined-load and hardware acceptance remain open; independent backup/restore awaits the DRP. The owner directed that full risk-based hardening of all systems follows commissioning, with benchmark applicability reviewed for a daily workstation; no blanket changes were applied. No production centralized SOC, automation or AI SOC is being moved to Linux workstation; legacy server remains the interim manager and shared-services platform is the intended consolidated hosting/security system. No complete acceptance, off-site validation or formal control effectiveness is claimed.

Related: [acceptance matrix](../testing/test-plan.md), [Wazuh runbook](../operations/wazuh-agent-health.md), [security baseline](../configuration/hardening.md) and [maintenance log](../operations/maintenance.md). Public evidence excludes connection addresses, keys, enrollment identifiers and raw logs.

## Entry 007 — Controlled reboot and endpoint telemetry acceptance (2026-12-19)

The owner completed a controlled full reboot after the SSH readiness and Wazuh changes. Before restart, five Floci containers were running (four provider health checks healthy; UI running), the desktop session was idle, and systemd reported no active jobs. After the encrypted workstation restarted, authorized SSH from Windows endpoint succeeded without a manual service recovery in the supplied record. The remote uptime was ten minutes.

| Post-reboot check | Result |
|---|---|
| SSH and Tailscale | Active and enabled; authorized Windows endpoint login passed |
| SSH readiness | Both pre-start validation and bounded interface readiness check exited successfully |
| Docker | Active and enabled; all five existing Floci containers running; four provider containers healthy |
| Wazuh Agent | Active and enabled, manager-compatible version 4.14.11 |
| Auditd | Active and enabled |
| Failed systemd units | Zero |
| Secure Boot | Enabled |
| legacy server monitoring | Manager, indexer, dashboard active; both Windows endpoint and Linux workstation registered agents active |
| Linux workstation manager-side FIM | Post-boot start and completion observed |
| Security alerts | 32 alerts after boot cutoff at the validation time; included successful SSH authentications, PAM sessions, sudo activity and agent startup |

The local service journal confirms agent startup. Manager-side FIM timestamps and recent alerts demonstrate end-to-end monitoring recovery rather than just process health. Container health proves startup, not a new full storage lifecycle test; the prior Floci acceptance evidence remains applicable at its original scope. Auditd installation and service availability are validated, not complete audit-rule coverage. Reported assessment changes require independent applicability and effective-setting review in private GRC.

**Disposition:** Scoped operational commissioning checkpoint passed, including the previously outstanding reboot gate. Final system acceptance remains open for extended stability/combined-load and sleep/resume, remaining peripherals, applicable hardening, fresh denied-path/off-site checks and independent recovery. No formal control effectiveness or ISO/IEC 27001 conformity is claimed. No future shared-services platform or automation platform implementation is implied.

## Entry 008 — legacy server remote administration (2026-12-19)

Used Linux workstation's existing SSH client and authorized private-overlay access to commission legacy server USB Gigabit Ethernet. SSH stayed available through the controlled Ethernet-to-Wi-Fi fallback and timed Ethernet restoration. legacy server storage and Suricata recovery were separately validated on the server; [owning legacy server evidence](https://scott-renny.github.io/journal/legacy-server-wired-network-and-storage-recovery.html) records the results. No Linux workstation configuration changes or new workstation acceptance tests were implied.

## Entry 009 — Engineering toolkit and final commissioning health checkpoint (2026-12-19)

The owner completed the scoped engineering-tool commissioning on the existing Linux Mint workstation. No new production services or lab completion are implied.

| Tool / check | Recorded evidence |
|---|---|
| GitHub SSH | Bitwarden's locked vault initially refused identity enumeration; unlocking it restored the intended workstation-specific key and private repository access. No private key was copied or access policy weakened. |
| Terraform | 1.17.3, signed HashiCorp APT package; version and package integrity check passed. Learning use only; no provider apply or live cloud spend. |
| Ansible | ansible-core 2.21.7, isolated pipx environment, Python 3.12.3; local ping returned pong without changes. |
| PowerShell | 7.7.1, signed Microsoft Ubuntu-compatible APT package; version, package integrity and runtime checks passed. |
| Ollama | 0.40.24, SHA-256 verified release archive; dedicated non-login service user, GPU access, active and enabled, API bound to loopback only. |
| Local inference | Qwen3:4b (2.5 GB downloaded; 3.2 GB runtime, 4096 context, 100% GPU in ollama ps); synthetic least-privilege prompt answered. RTX 3050 6 GB observed at 44°C and 3730/6144 MiB total usage during the test. No real SOC data used. |
| Hybrid inference | Cloud capability enabled per owner direction; device sign-in linked successfully. gpt-oss:20b-cloud returned HTTP 402; cloud inference is not validated and no subscription or spending is approved. |
| Conftest | 0.71.1 with OPA 1.21.1; SHA-256 matched on both systems, upstream GitHub artifact provenance verified on Windows endpoint against the release tag and workflow, then the same digest checked on Linux workstation. Temporary synthetic policy accepted explicitly unprivileged JSON and rejected privileged or missing configuration. No production enforcement or container deployment. |

Warnings during the isolated Ansible test were non-blocking (deprecated DSA support and interpreter discovery); no legacy key or configuration change was required. Conftest is a reusable policy-as-code prerequisite, not a completed compliance audit. Keep Terraform as the approved learning exception, with OpenTofu preferred for future production use.

### Final health snapshot

- APT dependency check and dpkg audit clear; no pending upgrades reported; intentional Wazuh agent hold for manager-version coordination.
- Zero failed systemd units; SSH, Tailscale, Docker, Wazuh, auditd and Ollama active.
- Four Floci provider containers healthy and UI running for 14 hours; existing ports remain loopback-bound. Ollama API remains on loopback only.
- Root filesystem: 912 GiB size, 112 GiB used, 754 GiB available, 13% utilization. No reboot requirement reported.
- Earlier controlled full reboot (Entry 007) passed before the newer tools were installed. Ollama enabled at boot, but its own post-install reboot behavior has not separately been exercised.

**Disposition:** Scoped engineering commissioning passed. Begin a distinct risk-based hardening phase after preserving evidence; the initial CIS scan remains a pre-hardening baseline, not proof of compliance. Auditd rules and ingestion, SSH/firewall review, extended hardware/stability and sleep/resume tests, independent recovery and formal acceptance remain open. The staged dual-GPU plan retains the RTX 3050 6 GB as secondary when the RTX 3060 12 GB becomes primary; validate physical fit, motherboard lanes, power, cooling and model placement before changing hardware. VRAM totals are not interchangeable unified memory. Do not expose the Ollama API or route sensitive telemetry to cloud models without separate review. BISHOP remains owner-led; no AI SOC or deployed BISHOP integration established by this checkpoint.

## December 20 scoped validation

Native FIDO2 tooling was installed from the configured distribution repositories; package integrity passed. Three physical authenticators were discovered and PIN-protected credential metadata verified without resets. Phishing-resistant two-step login was enrolled and independently validated with all three devices for a supported service, including safe migration of a legacy registration. A separate resident-passkey enrollment failed on Linux with two authenticators; cross-platform validation is deferred. Existing access was preserved. Local OS login, SSH integration, mobile use, and simulated loss/revocation/replacement are not yet verified. Private account and inventory details are retained in the GRC source of record.

See [hardware authentication and recovery](../operations/hardware-security-key-recovery.md).

## December 26–27 — Passive IDS scoped production acceptance

[Sanitized operational acceptance](../operations/suricata-ids-acceptance-2026-12-27.md): Suricata 8.0.9, passive Wi-Fi capture, 53,821 baseline rules (zero failed/skipped), zero negative and three positive local/central events, exact agent attribution, temporary signature removed and original configuration restored. Protected services 10/10, zero failed units; startup and timer enabled without sensor restart. Natural rotation and known-good maintenance recovery passed. Actual reboot/first unattended maintenance, changed-rule failure, broader coverage, IPS, retention and independent recovery remain open. This supersedes earlier passive IDS planning, not the broader hardening/assurance gates.
