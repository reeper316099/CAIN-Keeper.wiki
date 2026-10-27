# Blasphemy Library

A single library shared by **every campaign**, found under **Reference** in the sidebar. It saves to `blasphemy_library.json` in your data folder.

## What is in it

A fresh **packaged install** (installer, `.dmg`, AppImage or zip) seeds **twelve placeholder entries** (Blasphemy 1 to Blasphemy 12) for you to fill in. A **source checkout** instead starts from the library file committed in the repository at `data/blasphemy_library.json`, which already has twelve named entries filled in. Each entry has:

* a **name** and **description**
* a **passive**: a name, a description, and an optional **three-segment fill track**
* a list of **powers**, each with a name, tags and a description

On a packaged install, rename the placeholders and write in your own content; add more entries as needed.

## Using it on a character

On an exorcist's [sheet](Exorcist-Sheet), pick an entry by name from the library. Its passive and powers are **imported** into that exorcist's Blasphemy. After importing, the sheet's copy is independent: editing the exorcist's Blasphemy does not change the library, and editing the library later does not change a character who already imported it.

Marking a power as **known** on the sheet is how you track which powers the exorcist has unlocked.

## Sharing it

Because the library is a single JSON file, you can copy `blasphemy_library.json` between machines or groups to share a set of Blasphemies. See [Data and Backups](Data-and-Backups).
