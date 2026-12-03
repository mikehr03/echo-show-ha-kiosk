# 1. Prerequisites: ADB & drivers

You only need **ADB** (Android Debug Bridge). On Windows you also need a USB driver.
A Mac is the easier option: no driver, and the upstream commands work 1:1.

## macOS

```bash
# Homebrew, only if you don't have it yet
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install android-platform-tools
adb version
```

## Windows

### ADB (Platform-Tools)

1. Download the [SDK Platform-Tools for Windows](https://developer.android.com/tools/releases/platform-tools) from Google.
2. Extract the ZIP to `C:\platform-tools`.
3. Add it to your PATH: Start → type "environment variables" → **Edit the system environment
   variables** → **Environment Variables…** → under *User variables* select **Path** →
   **Edit** → **New** → `C:\platform-tools` → OK everywhere.

   Or in PowerShell:
   ```powershell
   $p = [Environment]::GetEnvironmentVariable('Path','User')
   [Environment]::SetEnvironmentVariable('Path', "$p;C:\platform-tools", 'User')
   ```
4. Open a **new** PowerShell window (so the PATH is reloaded) and check:
   ```powershell
   adb version
   ```

### USB driver

Without a driver Windows won't see the Echo.

1. Install the **Amazon Fire / Kindle Fire ADB driver**. On Windows 11 the installer may
   report an error – reboot anyway, the driver is often installed regardless.
2. Plan B: the [Google USB Driver](https://developer.android.com/studio/run/win-usb).
   Device Manager → device with the yellow warning sign → Update driver → Browse my
   computer → Let me pick → Have disk → `android_winusb.inf` → **Android ADB Interface**.

## Enable USB debugging on the Echo

On the already-unlocked Echo (LineageOS):

1. Settings → About tablet → tap **Build number** 7 times.
2. Settings → System → Developer options → enable **Android debugging**.

## Connect and test

Use a **data** cable and keep the Echo on its power supply.

```bash
adb devices -l
```

The first time, the Echo shows *"Allow USB debugging?"* – tick **Always allow from this
computer** and tap **Allow**. The device should now be listed as `device`.

| You see | Meaning / fix |
|---|---|
| nothing | charge-only cable or missing driver |
| `unauthorized` | confirm the prompt on the display, see [troubleshooting](troubleshooting.md#device-unauthorized) |
| `device` | ✅ ready |

> **Windows tip:** PowerShell often opens in `C:\Windows\system32`. Run `cd $HOME\Downloads`
> before any `adb push`, otherwise the ZIP files won't be found.

Next: [Identify the device →](02-identify-device.md)
