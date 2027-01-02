# Desktop, Display, Login, and RGB Configuration
> **Public sanitization notice:** Internal hostnames, SSH aliases and retired system codenames have been replaced with role descriptions or placeholders such as `WORKSTATION_HOSTNAME`, `WINDOWS_ENDPOINT_HOSTNAME`, `LEGACY_SERVER_HOSTNAME` and `LEGACY_SERVER_SSH_ALIAS`. Command examples containing placeholders are illustrative and are **not executable as published**. Use private operational records for live actions and verify the target, scope, rollback and authorization first.

**System:** Linux workstation  
**Configuration period:** 2026-11-29 to 2026-12-05  
**Status:** Two-monitor desktop and login-display order configured; some peripheral and RGB support remains limited.

## Display setup

The system initially used one monitor during early application setup. The December 5 configuration used two 1920×1080 monitors at 60 Hz. The recorded X display layout places HDMI-1 on the left and HDMI-0 on the right, with HDMI-0 marked primary.

The installed desktop was styled with a dual-monitor DARKSTAR wallpaper, black/red application theme, matching icons and window decorations, pointer theme, independent monitor taskbars, a digital clock/date, and a screenshot shortcut. Separate login-screen and lock-screen images were selected. The selected timeout was 15 minutes because a “Never” option was unavailable.

A screenshot attempt initially failed twice; the user later obtained the screenshot. The exact correction is not recorded.

## LightDM monitor-order problem and fix

The dual-monitor login wallpaper appeared in the reverse order from the intended desktop arrangement. Before changing configuration, `/etc/lightdm` was backed up to a dated directory under `/root`. A persistent LightDM initialization script was added to establish monitor ordering while preserving the existing NVIDIA setup. Restarting/rebooting verified the corrected login-screen order. Backup and rollback instructions were recorded.

The script was validated by the observed restart result; this document does not publish its local contents or user-specific paths.

## OpenRGB and fan-light troubleshooting

OpenRGB 1.1 was run from its AppImage. Its udev rules were generated at `/etc/udev/rules.d/60-openrgb.rules`; udev rules were reloaded and triggered without errors. The application detected two Corsair DDR5 modules and an MSI Mystic Light controller.

The case fans were reported as unsupported. Several device/effect attempts produced no visible change. Setting a color caused the fan lights to go out while the fan motors continued spinning. A persistent red profile with autostart was subsequently configured and verified. Fan motor operation continued. The [December 5–6 follow-up](../build/commissioning-journal.md#entry-002--security-configuration-and-validation) clarified that the shared MSI controller zone can drive the red effect while the individual case fans do not appear as separate devices.

## Remaining desktop work

- Finish the selected Cinnamon application menu/favourites and any remaining workflow settings.
- Recheck the display arrangement after all intended peripherals and displays are integrated.
- Confirm the selected login/lock screen behavior at normal boot and after updates.
- Verify OpenRGB behavior after resume and recheck device support if independent fan control is needed.
- Keep streaming/audio/peripheral configuration for the later setup phase.

See [the commissioning journal](../build/commissioning-journal.md) for the full troubleshooting chronology and other setup issues.
