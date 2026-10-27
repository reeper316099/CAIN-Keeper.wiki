# Dice Roller

The dice panel is docked on the right of every page. Every roll is rolled on the server with a cryptographically secure random source, shown in the panel, and written to the current campaign's roll history.

## The panel

| Control | What it does |
| --- | --- |
| Roller name | Who is rolling (default `GM`). It is stored with each logged roll. |
| Collapse (the die icon) | Shrinks the panel to a thin strip. |
| Pin | **Pinned**: the panel docks beside the page. **Unpinned**: it floats over the page. |
| Close (narrow screens) | On phones the panel is hidden behind a **Dice** button in the corner. |
| Recent rolls | The last few rolls, with a link to the full history. |

## Action roll

A pool of d6.

* **Skill** is the number of dice in the pool, and **Bonus** adds more. Using a skill's **Roll** button on an exorcist sheet fills Skill in for you.
* **Skill pips are extra dice on top of a base of 1.** A skill of 0 is 1d6, a skill of 2 is 3d6.
* A die of **4, 5 or 6** is a success. With **Hard** on, only a **6** counts.
* **Four or more successes is a full success.**
* **Risky** is only a label. The GM rolls the risk die separately.
* Bonus dice above **+3** show a warning that you are over the sheet's maximum, but the roll still goes ahead.
* Add a **label** (for example "Force") and it appears in the log.

## Risk / reaction die

A single d6 that reads out a tier:

| Roll | Tier |
| --- | --- |
| 1 | Strongest / worst outcome |
| 2-3 | Moderate outcome |
| 4-6 | Weakest outcome |

The text for each tier is editable, and **Reset labels** restores the defaults. The Attack, Complicate and Threaten tables on a [Sin Sheet](Sin-Sheet) load their own labels here when you press their **Roll** button.

## Simple dice

One-click **1d6**, **1d3**, **2d3** and **2d6**. A multi-die roll shows each die and the total.

## Sin resistance

Enter your **sin marks** and press **Sin resistance**. It rolls **1d6 + marks**.

* **7 or lower keeps control.** You gain a sin mark, clear all sin and permanently cross out two boxes.
* **A natural 1 always succeeds.**
* Anything above 7 means you give up.

## Rest

**Roll 2d3**. The two dice are reported separately so each can be assigned: to a psyche burst, to healing stress, or to clearing hook slashes. The [Mission Tracker](Mission-Tracker) has its own Rest button that does the same roll and lets you assign each die to an exorcist.

## Trauma counter

On a [Sin Sheet](Sin-Sheet), using a trauma rolls **1d3** to reduce stress and **1d3** to inflict slashes.

## Roll history

Open **Roll History** in the sidebar to see every roll made in the campaign, with timestamps and roller names. It keeps the **latest 2000 rolls**. You can clear the history from that page.

## Settings that don't carry over in the desktop app

The roller name, the risk-die tier labels and the dice panel's pinned/collapsed state are remembered by your browser's local storage. In a normal browser tab they are kept between visits. In the **desktop app window** the current builds use a private web view that forgets them each time the app closes, so they reset to their defaults on the next launch. Your sheets, sessions and roll history are unaffected, because those are saved to disk. See [Troubleshooting](Troubleshooting#my-roller-name-or-risk-die-labels-reset-in-the-desktop-app).
