# 4. Flash the image

> ⚠️ This **wipes the device completely**.
> Already running Kiosk Satellite (APK)? Export your config first: open
> `http://<echo-ip>:2324` → **Export configuration**. You can restore it in the setup wizard
> later ("Restore from configuration file").

## Download

On the [releases page](https://github.com/jxlarrea/lineageos-echo-kiosk-satellite/releases)
pick the newest release for your device – the tag starts with your codename
(`checkers-…`, `crown-…`, `cronos-…`). Download the `.zip` (the `.sig` is not needed) into
your Downloads folder.

The file is named like `lineageos-echo-kiosk-satellite-<version>-<codename>.zip`.

## Wipe and install

The Echo must be in TWRP with version `3.7.0_9-0` (see [step 2](02-identify-device.md)),
on its power supply, connected via USB.

```bash
cd ~/Downloads                 # Windows: cd $HOME\Downloads
adb shell twrp wipe cache
adb shell twrp wipe data
adb push lineageos-echo-kiosk-satellite-<version>-<codename>.zip /sdcard/update.zip
adb shell twrp install /sdcard/update.zip
```

If you see an error or `assert failed`: **do not reboot.** TWRP is still running and
nothing is lost – check that the image matches your codename and TWRP version.

If everything went through:

```bash
adb shell rm /sdcard/update.zip
adb reboot
```

## First boot

Wait about **90 seconds**. Then confirm the USB debugging prompt on the display
(**Always allow** → **Allow**).

```bash
adb devices -l
adb shell getprop sys.boot_completed    # must print 1
```

## Time and time zone

Set the clock and time zone right after the first boot – a wrong date can break HTTPS
downloads (including the Kiosk Satellite install).

macOS / Linux:
```bash
adb shell echo_service time sync $(date +%s) $(readlink /etc/localtime | sed 's#.*zoneinfo/##')
```

Windows PowerShell:
```powershell
adb shell echo_service time sync ([DateTimeOffset]::UtcNow.ToUnixTimeSeconds()) "'$((Get-TimeZone).Id)'"
```

## Wi-Fi

The most reliable way is to run the command **inside** the Echo's shell, so your local
shell can't mangle quotes or special characters:

```bash
adb shell
# now on the Echo:
echo_service wifi connect 'YOUR_SSID' 'YOUR_PASSWORD'
sleep 15
echo_service wifi          # shows state and IP
exit
```

- Use single quotes and the exact SSID (case and spaces matter).
- Prefer a **5 GHz** network – with Bluetooth on, 2.4 GHz Wi-Fi can degrade badly and
  voice replies arrive late or not at all.
- `on, not connected` → see [troubleshooting](troubleshooting.md#wi-fi-on-not-connected).

## Kiosk Satellite installs itself

Once online, the image downloads and installs Kiosk Satellite automatically. Watch it with:

```bash
adb logcat -s ks-install       # Ctrl+C to stop
```

`download failed` → `adb reboot` and try again. If it keeps failing, download the APK from
the URL in the `downloading` log line and run `adb install -r <file>.apk`.

Next: [Set up Kiosk Satellite & Home Assistant →](05-kiosk-satellite-setup.md)
