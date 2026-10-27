# Troubleshooting

## Windows says "Windows protected your PC"

The builds are not code-signed, so SmartScreen warns on first launch. Click **More info**, then **Run anyway**. This applies to both the installer and the zip's `.exe`.

## macOS says the app is damaged or can't be opened

macOS quarantines unsigned downloads. Right-click the app and choose **Open** the first time, or clear the flag in Terminal:

```
xattr -dr com.apple.quarantine "/Applications/CAIN Keeper.app"
```

For the zip, run `xattr -dr com.apple.quarantine CAIN-Keeper` on the unzipped folder instead.

## On Linux it opens in a browser tab instead of a window

The native window needs GTK 3 and WebKitGTK 4.1, and a graphical session. Install them (Debian/Ubuntu):

```
sudo apt install libwebkit2gtk-4.1-0 gir1.2-webkit2-4.1
```

If you are running over plain SSH or in a container with no display, a browser tab is the expected fallback. You can also force browser mode on purpose with `--browser`.

## The AppImage won't start

Make it executable first: `chmod +x CAIN-Keeper-<version>-linux-x64.AppImage`. On systems without FUSE, run it with `--appimage-extract-and-run`.

## "Address already in use" / port 8000 is busy

* The **desktop app** notices if something is already answering on the port and opens its window on that instead of starting a second server. That is what you want if CAIN Keeper is already running, but if the port is used by an unrelated program you will see that program instead.
* In **browser mode**, start on another port: `python main.py --port 9000` (or pass `--port 9000` to the packaged program).

## My campaigns disappeared after I switched how I run it

The zip, the installers and a source checkout each keep their own data folder, so a new install type starts empty. Your old data is still where it was. Copy it into the new location; see [Data and Backups](Data-and-Backups#where-the-data-folder-is).

## The page looks stale or broken right after an update

The app asks your browser to revalidate its files on every load, so a plain reload normally fixes it. In the desktop app, quit and reopen. If you run the server from source, restart it after a `git pull`.

## My roller name or risk-die labels reset in the desktop app

The roller name, the edited risk-die tier labels and the dice panel's pinned/collapsed state are kept in browser local storage. The current desktop builds run their window in a private mode that clears this when the app closes, so these small settings return to their defaults on every launch. Your sheets, sessions and roll history are saved to disk and are not affected.

Workarounds: run in browser mode (`--browser`) where local storage is kept normally, or just set your roller name again at the start of a session.

## Changes don't seem to be saving

Edits save about half a second after you stop typing, and the page header shows the save status. If saves fail, check that the data folder (see [Data and Backups](Data-and-Backups)) is on a disk you can write to and has free space. If you set `CAIN_KEEPER_DATA`, make sure it points somewhere writable.

## "Couldn't reach GitHub to check for a newer version"

That just means you are offline or GitHub didn't answer in time. Nothing is wrong. See [Updating](Updating).

## "Update now (git pull)" fails

The pull is fast-forward only, so it refuses if your checkout has local commits or conflicting edits. Read the message it shows, resolve it with git as you normally would, and try again.

One thing specific to source checkouts: `data/blasphemy_library.json` is tracked in git, and the app writes your library edits to that same file. If you have edited the library and the repository's copy also changed, the pull can conflict. Copy your version somewhere safe, then `git stash` or `git checkout -- data/blasphemy_library.json`, pull, and copy your edits back.

## Reporting a problem

Open an issue at <https://github.com/reeper316099/CAIN-Keeper/issues>. Include your platform, whether you used the installer, the zip or source, the version shown under **Check for updates**, and any text printed in the terminal window that opens alongside the app.
