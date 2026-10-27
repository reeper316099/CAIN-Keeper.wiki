# Data and Backups

CAIN Keeper stores everything as plain JSON files in one **data folder**. There is no database and no cloud: copying the folder is a complete backup, and copying it to another machine moves your whole game.

## Where the data folder is

It depends on how you run the app.

| How you run it | Data folder |
| --- | --- |
| From source (`python main.py`, `setup.sh`, `setup.bat`) | `data/` next to `main.py` |
| Portable zip (any platform) | `data/` next to the program, inside the folder you unzipped |
| Windows installer | `data\` inside the install folder, by default `%LOCALAPPDATA%\Programs\CAIN Keeper\data` |
| macOS `.dmg` / `.app` | `~/Library/Application Support/CAIN Keeper/` |
| Linux AppImage | `~/.local/share/CAIN Keeper/` (or `$XDG_DATA_HOME/CAIN Keeper/` if you set it) |
| Anywhere, your choice | whatever you set `CAIN_KEEPER_DATA` to, which overrides all of the above |

The macOS app and the AppImage save outside the program on purpose. A `.app` is replaced as a whole when you update it and an AppImage runs from a read-only image, so data kept inside either one would be lost or unwritable.

The terminal window that opens alongside the app prints a `Data folder:` line when it starts, so you can always see which folder is in use.

**Different install types do not share data.** If you used the zip and later move to the installer or `.dmg`, the new install starts empty. Copy your old data folder's contents into the new location to bring your campaigns across (see below).

## What is inside

```
data/
  blasphemy_library.json          shared by every campaign
  campaigns/
    <campaign id>/
      campaign.json               name, description, GM, created date
      exorcists.json              every exorcist sheet in the campaign
      sins.json                   every sin sheet
      mission_tracker.json        live session state
      mission_history.json        archived sessions
      roll_history.json           dice log (latest 2000 entries)
      uploads/                    ID-card photos
```

IDs are short random strings, so campaign folders can be copied between machines or merged without name collisions.

## Backing up

1. Close CAIN Keeper (not strictly required, because saves are atomic, but it is the safest).
2. Copy the whole data folder somewhere safe.

To restore, put it back in the same place (or point `CAIN_KEEPER_DATA` at it).

## Moving or sharing a single campaign

Copy that campaign's folder from `data/campaigns/` into the other machine's `data/campaigns/`. To share just a set of Blasphemies, copy `blasphemy_library.json`.

## How saving works

* The page waits **500 ms after your last edit** before saving, so rapid clicking on pips does not hammer the disk.
* Each save writes to a temporary file in the same folder, flushes it, then renames it over the real file. A crash or power cut mid-save leaves the previous version intact instead of a half-written file.
* Newer versions of the app add fields to sheets. Old files are back-filled with defaults when loaded, so updating never breaks existing saves.

## Version control

`data/campaigns/` is git-ignored by default in the source repository. Remove that line from `.gitignore` if you want to keep your campaigns under version control.
