# Exorcist Sheet

One sheet per player character, matching the printed 1.4.5 Registered Exorcist sheet. Every field autosaves about 500 ms after you stop typing.

## ID card

Name, XID, AGND, BLSPH, sex, height, weight, hair, eyes and CID, plus an optional **photo**. Photos are stored with the campaign (see [Data and Backups](Data-and-Backups)).

## CAT

CAT is suggested automatically from **missions survived**:

| Missions survived | CAT |
| --- | --- |
| 0 | I |
| 1 | II |
| 2 | III |
| 4 | IV |
| 7 | V |

You can turn on the **override** and set CAT by hand. See [CAT Reference](CAT-Reference) for what each category means.

## Psyche and Burst

* **Psyche** is half your CAT, rounded up. The Psyche roll button pre-fills the dice panel with that many dice.
* **Burst** has three pips. Spend one to power a Psyche effect, or roll 1d3 sin instead.

## Skills

The ten skills, in sheet order: Force, Conditioning, Coordination, Covert, Interfacing, Investigation, Surveillance, Negotiation, Authority, Connection.

* Each skill has three pips.
* **Only two skills may be at 3.** Trying to raise a third shows a warning and is refused.
* There are six **improvement** boxes.
* **Skill pips are extra dice on top of a base of 1.** A skill of 0 rolls 1d6, a skill of 2 rolls 3d6. The **Roll** button on each row loads that pool into the dice panel.

## Execution, stress and sin

* **Execution** has a base maximum of 6, reduced by one for each active injury.
* The **sin track** has ten boxes. Boxes can be permanently crossed out after resistance successes, and there is a resistance roll button. If the track fills, the sheet flags the overflow.
* Three **sin mark** slots hold the text of each mark you have gained.

## Health

* Three **injuries**, each with a text box and an active toggle.
* A fourth **brink of death** box, unlocked by turning on **visitation rights**.
* Three **hooks**, each with a three-segment track.
* **Afflictions** and **pathos** (0 to 3, cleared after the session).

## Advancement

* **XP** with an expandable maximum (base 8, plus one for each additional Blasphemy).
* Three **advances** you can bank.
* The four end-of-session questions: survived the mission, a first agenda item, a bolded agenda item, and an injury or affliction.

## Kit and scrip

* **Kit points** (nine by default) and a list of items, each with a point cost and description. The default kit from the printed sheet is pre-filled: Service Weapons, Issue Uniform, Notebook and Pen, and Matchbook and Clean Handkerchief.
* **Scrip** with a running log of changes and notes.

## Agenda

An agenda name and description, a list of agenda items with a **bold** toggle, and up to five **abilities**.

## Blasphemies

* Every exorcist starts with the universal **Blast** power: spend a psyche burst and roll PSYCHE for a weaponized burst of psychic energy in melee or short range.
* Each Blasphemy has a name, description, a **passive** (with an optional three-segment fill track) and a list of **powers**, each with tags, a description and a "known" toggle.
* You can **import** a Blasphemy's passive and powers from the shared [Blasphemy Library](Blasphemy-Library).
* **Adding a second Blasphemy crosses out a sin box and raises XP to advance by one automatically.**

## Notes

A free-text notes area at the bottom. All description and notes boxes grow to fit what you type.
