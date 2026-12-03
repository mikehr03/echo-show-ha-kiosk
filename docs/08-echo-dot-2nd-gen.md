# 8. Echo Dot (2nd gen) – headless voice satellite

The same project also has an image for the **Echo Dot 2nd gen** (codename `biscuit`).
The Dot has no screen, so Kiosk Satellite runs **headless** as a voice satellite, intercom
and speaker. I flashed mine this way and it works great as a small Assist satellite.

Upstream guide: [docs/echo-dot.md](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/blob/main/docs/echo-dot.md)

## Differences to the Echo Show

| | Echo Show | Echo Dot 2nd gen |
|---|---|---|
| Codename | `checkers` / `crown` / `cronos` | `biscuit` |
| Device tool | `echo_service` | `biscuit_service` |
| Setup | on the display or remote admin | **remote admin only** (`:2324`) |
| TWRP without adb | – | unplug, hold **+**, plug back in |
| Install | one slot | install to **both slots** (recommended) |

## Prerequisites

- Dot unlocked with **amonet 2** and TWRP **`3.7.0_9-0`** (unlocking: see the Echo Dot
  section of the upstream [unlocking guide](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/blob/main/docs/unlocking.md))
- ADB and a micro-USB **data** cable ([step 1](01-prerequisites.md))
- A **WPA2** or WPA2/WPA3 network – the Dot can't join WPA3-only networks

## 1. Into TWRP and check

```bash
adb reboot recovery
adb devices -l                       # wait for "recovery" (~30 s)
adb shell getprop ro.twrp.version    # must be 3.7.0_9-0
adb shell bcbtool get_active         # must be "a" for the first install
```

If it printed `b`:
```bash
adb shell bcbtool set_active a
adb reboot recovery
```

Stuck with no adb? Unplug the Dot, hold **+**, plug it back in → TWRP.

## 2. Wipe and install

Download the newest release titled **"Echo Dot (2nd gen)"** from the
[releases page](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/releases).

```bash
cd ~/Downloads                 # Windows: cd $HOME\Downloads
adb shell twrp wipe cache
adb shell twrp wipe data
adb push <image>.zip /sdcard/update.zip
adb shell twrp install /sdcard/update.zip
adb reboot
```

Error or `assert failed` → **don't reboot**, TWRP is still running.

## 3. First boot

The Dot disconnects and reconnects from USB several times – give it **at least three
minutes** before assuming something is wrong.

```bash
adb shell getprop sys.boot_completed    # 1 = booted
```

## 4. Install to the second slot (recommended)

This gives both slots a bootable copy. **No** `wipe data` here, so settings are kept:

```bash
adb reboot recovery
adb devices -l
adb shell bcbtool get_active
adb shell bcbtool set_active b    # "a" if get_active printed b
adb reboot recovery
adb devices -l
adb shell bcbtool get_active      # must show the slot you switched to
adb shell twrp install /sdcard/update.zip
adb shell rm /sdcard/update.zip
adb reboot
```

If `get_active` doesn't show the new slot or the install fails: **don't reboot**, set the
original slot back with `bcbtool set_active`, then reboot.

## 5. Wi-Fi

```bash
adb shell "biscuit_service wifi connect 'YOUR_SSID' 'YOUR_PASSWORD'"
adb shell ip -4 addr show wlan0          # shows the IP
```

Keep the outer double quotes, otherwise spaces split the command. Same PowerShell `$` caveat
as on the Show ([troubleshooting](troubleshooting.md#wi-fi-on-not-connected)).

Kiosk Satellite then installs itself and becomes device owner:

```bash
adb logcat -s ks-install
# look for: downloading → installed Kiosk Satellite → Kiosk Satellite is the device owner
```

## 6. Set up Kiosk Satellite (headless)

Open `http://<dot-ip>:2324` and run the wizard: admin password, Home Assistant connection,
wake word engine.

**Tip:** choose **Amazon** as wake word engine – it uses the Dot's built-in, local wake
word engine (runs on the device, no cloud). With it, saying "stop" also
stops a timer or a reply.

In HA: Settings → Devices & services → the Dot is discovered (named `echo-dot-ks-…`).

## Buttons, light ring & audio

- **Action button** → sent to Kiosk Satellite (usable in automations), even while asleep
- **Volume buttons** → can control a Music Assistant player/group
- **Light ring** → Kiosk Satellite animations
- **Line out** → plug in a speaker, the internal speaker turns off

## Updates & handy commands

Updates come via the **Firmware** entity in HA (the Dot reboots twice, ~1 min offline each).

```bash
adb shell biscuit_service status
adb shell biscuit_service update check
adb shell biscuit_service volume set '<0..15>'
adb shell biscuit_service mic mute|unmute|toggle
```

## Good to know

- **ADB over Wi-Fi** (port 5555) has no password – keep the Dot in a network you trust and
  block 5555 from other VLANs.
- **Bluetooth** works one direction at a time (phone → Dot *or* Dot → speaker).
- Speaker gain above 3 dB distorts at full volume.
