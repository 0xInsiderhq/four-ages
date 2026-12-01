# Four Ages

A browser strategy game in the spirit of the classic age-based RTS games. Start with a handful of villagers, gather food, wood, stone and gold, and lead your people through four ages, from spearmen to crossbows, knights, battering rams and the first gunpowder.

Play it: https://0xinsiderhq.github.io/four-ages/

Every line of the game was written by Claude. It plays with a mouse and keyboard or with one finger on a phone.

## What is in it

- 4 ages: Village, Iron, Keep, Crown. You advance at the Town Center.
- 12 unit types: villager, spearman, crossbowman, halberdier, hand gunner, scout rider, mounted crossbow, knight, battering ram, culverin, bombard, great bombard.
- 26 upgrades across the Town Center, Mill, Storehouse, Barracks, Stable, Blacksmith, Siege Works and Monastery.
- 3 lands to play on: desert, green and winter.
- Up to three computer opponents that advance through the ages on their own.

## Build

    python3 build.py

This concatenates `src/*.js` into `index.html`. The only runtime dependency is three.js r128 from a CDN.

## Credits

Scanned rocks, plants, props and textures are from Poly Haven (CC0). See CREDITS.md. The name, rules and code are original. This project is not affiliated with any published game.
