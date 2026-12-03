# 2. Identify the device

Two things decide what you do next: the **codename** and the **TWRP version**.
Check this on **every** device – they may differ even if they look the same.

## Codename

```bash
adb shell getprop ro.product.device
```

| Output | Device |
|---|---|
| `checkers` | Echo Show 5, 1st gen (2019) |
| `cronos` | Echo Show 5, 2nd gen (2021) |
| `crown` | Echo Show 8, 1st gen (2019) |

Write it down. Every file you download later must match this codename.

## TWRP version

```bash
adb reboot recovery
adb devices -l          # repeat until the device shows "recovery" (~30 s)
adb shell getprop ro.twrp.version
```

| Output | Meaning | Next step |
|---|---|---|
| `3.7.0_9-0` | amonet 2 ✅ | [Flash the image](04-flash-image.md) |
| `3.2.3-0` | still on amonet 1 | [Upgrade amonet first](03-amonet-upgrade.md) |
| anything else | unknown state | stop and check the upstream docs |

To go back to normal Android without changing anything: `adb reboot`.

My Echo Show 5 was still on `3.2.3-0` (it had been unlocked a while ago), so I had to do
step 3 first.
