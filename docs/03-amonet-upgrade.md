# 3. Upgrade amonet 1 → amonet 2

**Only needed if TWRP reported `3.2.3-0`.** The image requires TWRP `3.7.0_9-0`, which
comes with amonet 2. You don't need to re-unlock: the amonet 2 package is installed from
the TWRP you already have.

## Download the package for *your* codename

Get the newest `amonet-<codename>-v2.0.x.zip` from R0rt1z2's XDA thread:

| Codename | Thread |
|---|---|
| `checkers` | [Echo Show 5 (1st gen)](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-5-1st-gen-2019-checkers.4762900/) |
| `crown` | [Echo Show 8 (1st gen)](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-8-1st-gen-2019-crown.4766687/) |

> ⚠️ **Do not use v2.0.0.** It has a bug where TWRP is not updated correctly when upgrading
> from a 1.x unlock. Use the newest 2.0.x release instead.
>
> ⚠️ **Never use a package for another codename.**

You may need to be logged in on XDA to download.

## Install it

The Echo must be in TWRP (from step 2), on its power supply, and **must not be
interrupted**. Replace the file name with the one you downloaded.

```bash
cd ~/Downloads                 # Windows: cd $HOME\Downloads
adb push amonet-checkers-v2.0.2.zip /sdcard/
adb shell twrp install /sdcard/amonet-checkers-v2.0.2.zip
```

If `twrp install` prints an error: **do not reboot.** TWRP is still running; read the
error and ask in the XDA thread.

## Verify

```bash
adb shell rm /sdcard/amonet-checkers-v2.0.2.zip
adb reboot recovery
adb devices -l                       # wait for "recovery"
adb shell getprop ro.twrp.version    # must now be 3.7.0_9-0
```

Next: [Flash the image →](04-flash-image.md)
