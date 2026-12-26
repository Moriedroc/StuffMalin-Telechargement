# Stuff Malin

**English** | [Français](README.fr.md)

A **WoW Forever** add-on that finds armor, cloaks, necklaces and rings at the auction house that are better than what you are wearing.

## [⬇ Download Stuff Malin 1.3.0](https://github.com/Moriedroc/StuffMalin-Telechargement/raw/main/StuffMalin.zip)

## What it does

- Compares the items for sale with your gear and shows the best pick for each slot.
- Takes into account your level, class, budget and playstyle (melee, agility, caster, healer, tank).
- Avoids items that would make you lose your main stats.
- Works on its own, or with Auctionator if you have it installed.

The add-on never buys anything for you: you always confirm the purchase yourself.

**Languages:** English, French and German. The add-on follows your game language, and uses English for all others.

## Installation

1. Download `StuffMalin.zip`.
2. Extract it into `World of Warcraft\_forever_\Interface\AddOns`.
   You should end up with `AddOns\StuffMalin\StuffMalin.toc`, without a second StuffMalin folder inside.
3. Close WoW completely, then start it again.

**Updating:** download the new zip and replace the old `StuffMalin` folder.

## How to use it

1. Open the auction house: the window appears automatically.
2. Click **Scan** and keep the auction house open until it finishes. The game only allows one scan every 15 minutes.
3. Click **Search** to find an item, or **Next** if it has already been sold.

| Command | What it does |
|---|---|
| `/stuff` | Opens or closes the window |
| `/stuff test` | Shows the bonuses read from your gear |
| `/stuff reset` | Brings back the items you skipped with "Next" |

## Limitations

- Prices come from the last scan, so an item may already be gone.
- Weapons, shields and trinkets are not supported yet.
- In languages other than English, French and German, some "Equip:" bonuses may not be counted.

## Found a problem?

Open a ticket in the **Issues** tab, with a screenshot of the error and the result of `/stuff test`.

## License

© 2026 Moriedroc, all rights reserved. Free for personal use, no republishing without permission: see [LICENCE.txt](LICENCE.txt).
