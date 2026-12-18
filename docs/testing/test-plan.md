# MAIN-01 validation and acceptance

| Area | Result as of December 13 |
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
| SSH | Authorized login and scoped denial checks passed; NetBird migration open |
| Security | UFW/AppArmor reviewed; broader assurance and Wazuh enrollment unverified |
| Recovery | Timeshift snapshot created; private DRP design direction documented; independent backup/restore and approval pending |
| Peripherals | Core desktop peripherals reported working; gamepad unresolved |
| Live cloud, streaming | Not validated |

Final acceptance remains open. See [commissioning journal](../build/commissioning-journal.md) and [Floci operations](../operations/floci.md).
