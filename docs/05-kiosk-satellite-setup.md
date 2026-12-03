# 5. Set up Kiosk Satellite & Home Assistant

## Basic setup

Do it on the display or – much nicer on a 5" screen – in the browser via the remote admin:

```
http://<echo-ip>:2324
```

1. Set an **admin password**.
2. Connect to Home Assistant. Create a separate **long-lived access token per device**
   (HA → Profile → Security), so you can revoke a single device later.
3. Pick the dashboard and the **wake word**.
4. In HA: Settings → Devices & services → the Echo is discovered (e.g. as
   *"Echo Show 5 1st Gen (KS)"*) → add it.

> **Don't sign in to a Google account on the Echo.** Kiosk Satellite has to be the device
> owner to install updates, and a Google account prevents that.
> Check with `adb shell echo_service status`.

If you previously used another voice app (e.g. View Assist), uninstall it or disable its
microphone – two apps fighting over the wake word won't work.

## Navigation: Classic vs Compass

Set under Settings → Navigation (remote admin: *Overview*).

- **Classic:** swipe in from the **left edge** to open the menu (Dashboard, Camera View,
  Intercom, Alarms, Timers, Calendar, Music, Screensaver, …).
- **Compass:** views are arranged like a cross around the dashboard – swipe left, right,
  up or down (more than a third of the screen, or a quick flick). There is no left menu;
  *Quick Controls* (timers, alarms, settings) take its place.

On the small Echo screens I recommend **Compass**:

```
                    [ Calendar ]
                         ↑
[ Quick Controls ] ← [ DASHBOARD ] → [ Cameras ] → [ Intercom ]
                         ↓
                    [ 2nd HA view ]
```

## Cameras

The camera entry only appears once cameras are configured: remote admin →
**Camera Streams** → import from go2rtc or Home Assistant → arrange up to four in a view.

## Intercom

On **every** Echo:
- enable **Intercom**
- Settings → Device → Remote Administration → enable **Remote management** and
  **Find other kiosks**
- use the **same intercom key** on all devices

## Photo screensaver (Immich)

Remote admin → **Screensaver → Immich** → server URL + an Immich API key (Immich → Account
settings → API keys) → **Validate** until it says connected → pick albums.

Note: with photos as screensaver the clock can't automatically switch to the red night
mode. A schedule (photos by day, red clock at night) solves that.

## Music

Kiosk Satellite brings its own *Now Playing* and *Music Library* views via Music Assistant.
Optionally create a token in Music Assistant (Settings → Users) and enter it on the Echo
for lyrics and the library menu entry.

## Plugins

Plugins run third-party code with the app's permissions, and the 1st-gen Echos have only
~240 MB of free RAM. Install only what you really need.

Next: [Network tips →](06-network.md)
