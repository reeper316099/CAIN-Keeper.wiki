# Updating

CAIN Keeper can tell you when a newer release exists and point you to the right way to get it. It **never** downloads or replaces anything on its own: you always click a button, and every update path leaves your data alone.

## How the check works

* When the app starts it makes **one quiet request to GitHub** in the background to find the latest release. It is best-effort and never delays startup, so using the app offline at a table with no wifi is fine.
* If a newer release exists, an **Update available** badge appears in the sidebar footer. Click it to see what to do.
* You can also click **Check for updates** in the sidebar footer at any time.
* If GitHub can't be reached, the dialog says so. That is not an error and the app keeps working.
* Only clean release versions like `v1.2.0` are compared. A development build or a source checkout that is ahead of a tag is shown as-is and is never reported as out of date.

## What you do next

The dialog tailors itself to how you installed the app.

### Installed with the installer / `.dmg` / AppImage

The dialog links to the matching installer on the new release. Download it and run it the same way you did the first time:

* **Windows:** run the new setup `.exe`. It installs over your current copy.
* **macOS:** drag the new app into Applications and choose Replace.
* **Linux:** replace the old AppImage file with the new one.

Your saves are not touched. On macOS and Linux they live outside the app (see [Data and Backups](Data-and-Backups)), and on Windows the installer only overwrites its own files.

### Using the portable zip

The dialog links to the matching zip. Unzip it over your current folder, or beside it and then copy your `data/` folder across, then relaunch.

### Running from source (a git checkout)

The dialog shows an **Update now (git pull)** button. It runs `git pull --ff-only` and shows git's output.

* It never creates a merge commit, rewrites history or forces anything. If your checkout has diverged (local commits, or edits that conflict), the pull simply fails with git's own message so you can sort it out yourself.
* After a successful pull, **restart the server** to load the new code.

### Source without git

For example a downloaded source zip. The dialog links to the repository so you can grab the update manually.

## Checking your version

The dialog shows `Running:` and `Latest:`. A packaged build reports the version it was built from; a source checkout reports the output of `git describe`.
