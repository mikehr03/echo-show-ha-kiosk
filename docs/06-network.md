# 6. Network tips (UniFi / VLANs / firewall)

My Echos live in an **IoT VLAN**, separate from trusted devices and servers. A few things
made the difference.

## Wi-Fi settings the old chips like

If the Echo refuses to join an SSID that other devices join fine, check the SSID in UniFi:

| Setting | Use |
|---|---|
| Security | **WPA2** or *WPA2/WPA3* – not WPA3 only |
| PMF (Protected Management Frames) | **Optional**, not required |
| Fast Roaming (802.11r) | **off** |
| Bands | enable **5 GHz** – 2.4 GHz + Bluetooth hurts voice |
| MAC filter | off, or add the Echo |

Tip: in UniFi open the client's event history while it tries to connect – it usually tells
you whether it fails on authentication, association or DHCP.

If you're stuck, join any working network first so Kiosk Satellite can finish installing,
then move the Echo to the IoT network.

## Firewall rules

| From | To | Port | Why |
|---|---|---|---|
| Echo (IoT) | Home Assistant | `8123/tcp` | dashboard, Assist, API |
| Admin PC / HA | Echo | `2324/tcp` | remote admin / management |
| Echo | Immich | Immich port | photo screensaver |
| Echo | Music Assistant | MA port | music views / streams |
| Echo ↔ Echo | Echo | intercom | only if you use intercom between VLANs |

Allow only these flows instead of opening the whole server network to IoT.
A screensaver showing "not connected" after you add a rule may just need a restart
of the screensaver (see [troubleshooting](troubleshooting.md#screensaver-not-connected)).

Next: [Dashboard design →](07-dashboard-design.md)
