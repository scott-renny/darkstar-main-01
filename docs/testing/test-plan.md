# MAIN-01 validation and acceptance

| Area | Result as of December 19 (earlier scoped tests retained) |
|---|---|
| POST and encrypted boot | Passed observed boots; extended cold-boot/uptime assurance open |
| CPU, memory, GPU | Short tests passed; [results](benchmarks.md); extended/combined load open |
| Storage | SMART no critical warnings/media errors; performance not tested |
| Firmware | Secure Boot dbx 20260707 confirmed; live USB boot before and after passed |
| LUKS | Both slot-specific passphrase tests passed; alternate boot and independent restore open |
| Desktop | Two displays, login ordering and RGB reboot persistence passed; resume open |
| GitHub | SSH, CLI authentication and clone passed |
| Wireshark | Non-root live capture passed |
| KVM | Disposable live Mint guest boot and network passed; persistent disk untested |
| Nextcloud | Sync passed after CA trust and stale antivirus socket correction; permanent socket fix unverified |
| Docker/Floci | Four-provider storage lifecycle, persistence, restricted remote access and reboot passed |
| SSH | Authorized login and earlier scoped denial checks passed; December 19 Tailscale restart and SSH readiness recovery verified; controlled full reboot and authorized login passed; NetBird migration and fresh denied-path/off-site checks open |
| Security | UFW/AppArmor reviewed earlier; secure boot reconfirmed; Wazuh enrollment, manager-side FIM and event delivery verified; formal hardening and assurance open |
| Auditd | Installed, active and enabled; Wazuh audit collection and one fixture alert verified; 26 runtime/persistent rules validated without reload; all three actual policy-change events matched manager alerts; retention sufficiency and new-policy startup test open |
| Package/service health | apt check and dpkg audit passed; no reported upgrades or failed units; intentional Wazuh hold |
| Full post-change reboot | Passed (scoped), December 19 — SSH and readiness checks, five core services active/enabled, five Floci containers running (four providers healthy), Secure Boot enabled, zero failed units, manager FIM and 32 post-boot alerts received |
| Recovery | Timeshift snapshot created; private DRP design direction documented; independent backup/restore and approval pending |
| Peripherals | Core desktop peripherals reported working; gamepad unresolved |
| Live cloud, streaming | Not validated |
| Engineering tooling | Terraform, PowerShell integrity/version checks; local Ansible ping and Conftest positive/negative synthetic policy tests passed; GitHub intended SSH identity revalidated |
| Local AI | Ollama active/enabled and loopback-only; Qwen3:4b synthetic inference 100% GPU; cloud sign-in linked, cloud inference HTTP 402; no real data or AI SOC |
| Final service/package health | Dec 19: six core services active, zero failed units, all four Floci providers healthy and UI running, no reported upgrades or reboot requirement; root 754 GiB available; Wazuh hold intentional |
| Staged dual GPUs | Planned only: RTX 3060 primary and RTX 3050 secondary; hardware and inference placement validation pending |

Scoped engineering commissioning passed; final system acceptance remains open. See [commissioning journal](../build/commissioning-journal.md) and [Floci operations](../operations/floci.md).

## Risk-based hardening lab support (December 19)

The [DARKSTAR-LABS integrated security validation plan](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-hardening-labs.md) cross-references existing lab IDs and acceptance gates. The [Phase 1 read-only procedure](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-security-discovery.md) Steps 1–9 were observed and reviewed (scoped); [local rollback rehearsal](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-audit-rollback-preparation.md) passed within its file-level scope; [first collection change](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-wazuh-audit-collection.md) was authorized, applied and passed local checks; one transient local positive/negative audit fixture and cleanup passed after diagnostic; central positive alert correlation passed; initial [audit baseline runtime trial](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-audit-baseline.md) passed (26 runtime rules, zero lost/backlog, six active services); exact persistence passed scoped checks (generated comparison and augenrules --check, 26 unchanged, zero lost/backlog, six active services); three local actual policy-change events and volume snapshot passed; all three exact manager alerts confirmed; wider coverage and startup/retention validation pending. Independent restore remains unaccepted. Lab procedures and sanitized evidence stay in DARKSTAR-LABS; MAIN-01 owns operational configuration and acceptance, and private DARKSTAR-GRC owns governance records. Formal assurance and independent recovery remain open.

Phase 5 [ClamAV read-only compatibility preflight](https://github.com/scott-renny/darkstar-labs/blob/main/docs/main-01-clamav-preflight.md) observed (scoped); matching trusted distro candidates, exact six-package simulation, adequate resource snapshot, absent package paths and listener; no matching local syslog entry, existing journald/audit sources; archive-only staging passed (six archives matched metadata, packages and seven services unchanged), masked installation passed (six exact packages, no unrelated changes, three masks and no scanner listeners); restricted clamd/socket settings applied and initial three database verifications passed; initial guarded activation blocked before start on additional unreviewed drop-ins; masks recreated, read-only provenance and post-rollback health passed, exact vendor drop-in allowlist retry passed; live PING and restricted socket, daemon user and no TCP/on-access validated; startup disabled. Bounded clean/EICAR controls prepared. Initial update/verified CVDs and restricted runtime socket/daemon readiness passed; future reload, benign positive/negative local and manager test, cleanup, startup and sustained impact remain untested.

CV-03 initial clean control: failed (rc 2/access denied; no positive scan, exact cleanup passed); CV-03A diagnostic and confinement-aware retry prepared, no policy weakening. Do not interpret failure as an infection or an engine-detection result. Local positive/negative and central receipt remain open.

CV-03A passed (scoped) — AppArmor denial confirmed for original path; enforcing profile unchanged; shared /tmp clean rc0 and EICAR rc1, matching local detection logs, both hashes unchanged, all ten services active and exact cleanup. CV-04 manager correlation prepared; central alert, startup, sustained impact and future loaded DB reload not yet verified.

CV-04 passed (scoped) — two correlated native 52502/8 manager alert records through existing journald collector for one EICAR fixture, exact raw path and signature/time, no clean FOUND alert, structured path did not match; do not add redundant log sources. CV-05 startup enablement prepared, no actual boot test yet; dashboard/indexer, general protection coverage, future loaded signature update and steady-state impact remain open.

CV-05 blocked before any approval or change: ClamD service/socket and FreshClam disabled at startup, reviewed scanner hashes/install metadata checked. CV-05A prepared to enable three verified units together, no restart or boot; require unchanged invocations and socket/health. Actual boot pending.

CV-05A startup configuration passed (scoped) — three verified units enabled, ten active service invocations unchanged, PONG, restrictive socket/AppArmor/mask intact; 23 GiB available RAM and ~976 MiB ClamD RSS snapshot (not workload benchmark). Actual boot pending independent recovery readiness. CV-06 read-only targeted Downloads inventory/access and natural signature observations prepared; candidate scan and timer remain untested/uninstalled.

CV-06 observed — 12 files / 5280.39 MiB, ten >100 MiB, actual top-level scan limit 25 MiB, directory DAC denial; no targeted timer. FreshClam downloaded daily v28217 after last recorded daemon SelfCheck (loaded refresh not yet verified). CV-06A private descriptor-passing positive/negative test with process-only group and eligibility inventory prepared. Oversize, inner-archive limits, actual scheduled scan and attribution remain open.

CV-06A passed scoped — process-only least privilege, 1/12 eligible by size, 11 over limit, no actual download scanned; private clean/EICAR descriptor controls passed with exact local path attribution, hashes unchanged, cleanup and health. ClamD initiated natural reload after daily update; completion and central matching pending CV-06B. Oversize coverage, scheduled scan, actual boot remain open.
