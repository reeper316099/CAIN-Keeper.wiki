# Installation

Every [release](https://github.com/reeper316099/CAIN-Keeper/releases/latest) has two downloads per platform. They contain the same app and both open it as a real app window.

| Platform | Installer | Portable zip |
| --- | --- | --- |
| Windows | `CAIN-Keeper-Setup-<version>-windows-x64.exe` | `CAIN-Keeper-<version>-windows-x64.zip` |
| macOS (Apple Silicon) | `CAIN-Keeper-<version>-macos-arm64.dmg` | `CAIN-Keeper-<version>-macos-arm64.zip` |
| Linux (x64) | `CAIN-Keeper-<version>-linux-x64.AppImage` | `CAIN-Keeper-<version>-linux-x64.zip` |

**Installer or zip?** The installer gives you a normal Start Menu / Applications / launcher entry. The zip needs no installation and no admin rights: unzip it anywhere and run the program inside. The two keep your saves in different places, so pick one and stick with it (see [Data and Backups](Data-and-Backups)).

The builds are **not code-signed**, so each OS will warn you the first time. That is expected.

## Windows

**Installer**
1. Run `CAIN-Keeper-Setup-<version>-windows-x64.exe`.
2. If SmartScreen says "Windows protected your PC", click **More info**, then **Run anyway**.
3. It installs for your user account only (no administrator prompt), to `%LOCALAPPDATA%\Programs\CAIN Keeper`. You can choose a desktop shortcut and launch it at the end.

**Zip:** unzip, open the `CAIN-Keeper` folder and run `CAIN-Keeper.exe`. Confirm the SmartScreen prompt the first time.

## macOS

Builds are for Apple Silicon Macs.

**.dmg**
1. Open the `.dmg` and drag **CAIN Keeper** onto the **Applications** shortcut.
2. macOS quarantines downloads that aren't signed. Either right-click the app and choose **Open** the first time, or clear it once in Terminal:
   ```
   xattr -dr com.apple.quarantine "/Applications/CAIN Keeper.app"
   ```

**Zip:** unzip, then clear the quarantine flag and run it:
```
xattr -dr com.apple.quarantine CAIN-Keeper
./CAIN-Keeper/CAIN-Keeper
```

## Linux

**AppImage**
```
chmod +x CAIN-Keeper-<version>-linux-x64.AppImage
./CAIN-Keeper-<version>-linux-x64.AppImage
```

**Zip:** unzip and run `./CAIN-Keeper/CAIN-Keeper`.

**The native window needs WebKitGTK.** Unlike Windows and macOS, Linux has no built-in web view. To open as an app window, CAIN Keeper needs GTK 3 and WebKitGTK 4.1 on your system. On Debian/Ubuntu:
```
sudo apt install libwebkit2gtk-4.1-0 gir1.2-webkit2-4.1
```
Most GNOME desktops already have it. If it is missing, or there is no graphical session (for example over plain SSH), CAIN Keeper does not fail. It prints a message, serves in your terminal and opens a browser tab instead.

## Running from source instead

If you would rather run the Python code directly, see [Running from Source](Running-from-Source).

## What happens on first launch

CAIN Keeper starts a small local web server on your own machine (port 8000 by default) and shows it in a window. It creates its data folder and seeds the Blasphemy Library. Nothing is sent anywhere, apart from one optional check for a newer release (see [Updating](Updating)). Next step: [Getting Started](Getting-Started).
