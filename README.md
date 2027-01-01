# Stuff Malin

**English** | [Français](README.fr.md)

**Few or no dungeons? Gear up at the auction house.**

A **WoW Forever** add-on for players who run few dungeons, or none. It finds weapons, armor, jewelry and trinkets at the auction house that are better than what you are wearing.

## [⬇ Download Stuff Malin 1.7.0](https://github.com/Moriedroc/StuffMalin-Telechargement/raw/main/StuffMalin.zip)

## What it does

- Compares the items for sale with your gear and shows the best pick for each slot.
- Opens a list of the best items for a slot, so you can compare them and choose the one you prefer.
- Takes into account your level, class, budget and playstyle (melee, agility, caster, healer, tank).
- Only suggests weapons your character can use, and warns you when your weapon skill is low.
- Skips items you can't use (profession, class or reputation required).
- Shows the gain of each suggestion in points, and hides the tiny upgrades.
- Lists the relics for sale for shamans, paladins and druids, with their effect.
- A small extra: shows the best dungeon loot for your character, with the boss and the dungeon (needs the free add-on [Dungeon Journal](https://www.curseforge.com/wow/addons/dungeonjournal) by Exehn).
- Adds up the stats you would gain and lose if you bought everything.
- Asks a few simple questions to set itself up, with no numbers to type. Advanced settings are there if you want to choose the value of each stat.
- Works on its own, or with Auctionator if you have it installed.

The add-on never buys anything for you: you always confirm the purchase yourself.

**Languages:** English, French and German. The add-on follows your game language, and uses English for all others.

## Installation

1. Download `StuffMalin.zip`.
2. Extract it into `World of Warcraft\_forever_\Interface\AddOns`.
   You should end up with `AddOns\StuffMalin\StuffMalin.toc`, without a second StuffMalin folder inside.
3. Close WoW completely, then start it again.

**Updating:** download the new zip and replace the old `StuffMalin` folder, then scan again. Your settings are kept.

## How to use it

1. Open the auction house: the window appears automatically.
2. Click **Scan** and keep the auction house open until it finishes. The game only allows one scan every 15 minutes.
3. Choose a tab: **Armor & rings** or **Weapons & trinkets**. The **Dungeons** tab shows what to aim for in dungeons. The **Settings** tab asks how you play. For the advanced settings, see the [settings guide](GUIDE.md).
4. Click **Search** to find an item, or **Choices** to see the other good items for that slot.

| Command | What it does |
|---|---|
| `/stuff` | Opens or closes the window |
| `/stuff test` | Shows the bonuses read from your gear |
| `/stuff reset` | Forgets the items you chose and goes back to the suggested ones |

## Limitations

- Prices come from the last scan, so an item may already be gone.
- Special effects ("Use:", "Chance on hit:") are not counted. Relics are listed with their effect, but not ranked.
- Weapon speed is shown, but does not affect the choice.
- In languages other than English, French and German, some "Equip:" bonuses may not be counted.

## Found a problem?

Open a ticket in the **Issues** tab, with a screenshot of the error and the result of `/stuff test`.

## License

© 2026 Moriedroc, all rights reserved. Free for personal use, no republishing without permission: see [LICENCE.txt](LICENCE.txt).
