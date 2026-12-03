# Troubleshooting

## `adb devices` shows nothing

- Charge-only cable → use a data cable.
- Windows: driver missing → see [prerequisites](01-prerequisites.md#usb-driver).
- Android debugging not enabled on the Echo.

## device unauthorized

The Echo sees the PC but hasn't trusted it yet.

1. Wake the display – a prompt *"Allow USB debugging?"* should be there. Tick **Always
   allow** → **Allow**.
2. No prompt? Restart ADB and replug the cable:
   ```bash
   adb kill-server
   adb start-server
   adb devices -l
   ```
3. Still nothing? On the Echo: Developer options → **Revoke USB debugging
   authorizations**, toggle *Android debugging* off and on, replug.

## TWRP says `3.2.3-0`

You're on amonet 1 → [upgrade to amonet 2](03-amonet-upgrade.md) first.

## `twrp install` fails / `assert failed`

**Don't reboot.** TWRP is still running. Usually the ZIP is for the wrong codename or TWRP
is too old. Re-check [step 2](02-identify-device.md).

## Wi-Fi: on, not connected

The radio is on but no network joined – the connect command usually didn't apply.

- Run the command inside `adb shell` (see [step 4](04-flash-image.md#wi-fi)), with
  single quotes.
- Windows PowerShell: a `$` inside double quotes gets replaced – escape it as `` `$ `` or
  use the in-device shell.
- Check the SSID settings in [network tips](06-network.md#wi-fi-settings-the-old-chips-like).
- Run `echo_service` without arguments to list all available commands.

## Kiosk Satellite: `download failed`

`adb reboot` and watch `adb logcat -s ks-install` again. Still failing → download the APK
manually from the URL in the log and `adb install -r <file>.apk`.

## Screensaver "not connected"

If the screensaver (e.g. Immich) was started before the connection was configured, it keeps
showing "not connected". Restart the screensaver (tap the screen or trigger it again from
HA). If it persists, check that the source is actually configured on *this* device – a
freshly flashed Echo has none of your previous settings.

## Can't find cameras / intercom in the menu

Those entries only appear once configured – see
[setup](05-kiosk-satellite-setup.md#cameras).
