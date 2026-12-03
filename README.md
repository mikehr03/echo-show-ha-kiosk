# echo-show-ha-kiosk

Turn old **Amazon Echo Show** and **Echo Dot** devices into local **Home Assistant** wall panels and voice
satellites – no Amazon cloud, no Alexa.

This is a practical, step-by-step guide based on converting my own Echo Show 5 (1st gen),
Echo Show 8 (1st gen) and Echo Dot (2nd gen) with the
[LineageOS Kiosk Satellite image](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite).
It collects every command I needed (Windows **and** macOS), the pitfalls I hit, and how I
set up the devices afterwards.

> **Credit where it's due:** the image is built by
> [jxlarrea](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite), the unlock
> (amonet / TWRP) is by R0rt1z2 (see the XDA threads linked in
> [step 3](docs/03-amonet-upgrade.md)) and the app is
> [Kiosk Satellite](https://kiosksatellite.com). This repo is only a walkthrough – always
> check their docs for the latest instructions.

## What you get

- Full-screen Home Assistant dashboard (kiosk mode)
- Wake word + Assist voice satellite
- Intercom between devices, camera views, timers, alarms, calendar
- Photo screensaver (e.g. from Immich)
- Music via Music Assistant

## Supported devices

| Device | Codename | Status in this guide |
|---|---|---|
| Echo Show 5 (1st gen, 2019) | `checkers` | ✅ tested |
| Echo Show 8 (1st gen, 2019) | `crown` | ✅ tested |
| Echo Dot (2nd gen, 2016) | `biscuit` | ✅ tested – headless voice satellite, see [chapter 8](docs/08-echo-dot-2nd-gen.md) |
| Echo Show 5 (2nd gen, 2021) | `cronos` | covered by the upstream docs |

Other models are **not** supported by the image. Never flash a package meant for another
codename.

## Overview

```
 ┌───────────────┐   ┌────────────────┐   ┌──────────────┐   ┌──────────────────┐
 │ 1. Tools      │ → │ 2. Identify    │ → │ 3. amonet 2  │ → │ 4. Flash image   │
 │ ADB + driver  │   │ codename+TWRP  │   │ (if needed)  │   │ wipe + install   │
 └───────────────┘   └────────────────┘   └──────────────┘   └────────┬─────────┘
                                                                      ↓
                     ┌────────────────┐   ┌──────────────────────────────────────┐
                     │ 6. Network     │ ← │ 5. First boot, time, Wi-Fi, setup    │
                     │ VLAN/firewall  │   │ Kiosk Satellite + Home Assistant      │
                     └────────────────┘   └──────────────────────────────────────┘
```

1. [Prerequisites: ADB & drivers](docs/01-prerequisites.md)
2. [Identify the device](docs/02-identify-device.md)
3. [Upgrade amonet 1 → 2 (only if needed)](docs/03-amonet-upgrade.md)
4. [Flash the image](docs/04-flash-image.md)
5. [Set up Kiosk Satellite & Home Assistant](docs/05-kiosk-satellite-setup.md)
6. [Network tips (UniFi / VLANs / firewall)](docs/06-network.md)
7. [Dashboard design for small screens](docs/07-dashboard-design.md)
8. [Echo Dot (2nd gen) as headless voice satellite](docs/08-echo-dot-2nd-gen.md)
9. [Troubleshooting](docs/troubleshooting.md)

## Requirements

- An Echo that is **already unlocked** (amonet + TWRP). If yours is still stock, follow
  the unlock guide in the upstream repo first.
- A PC (Windows) or Mac with a **USB data cable** (many Micro-USB cables are charge-only)
- Home Assistant reachable from the Echo's network
- About 30 minutes per device

## ⚠️ Disclaimer

Flashing can brick your device and wipes all data on it. You do this at your own risk.
Not affiliated with Amazon, Home Assistant or any project linked here.

## License

MIT – see [LICENSE](LICENSE).
