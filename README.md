# UTK Maps

Versions, changes, bug reports and questions for the UTK maps for FiveM.

**There are no map files here.** The maps are sold separately and are protected by Cfx.re Asset Escrow. Please do not post any part of them here, not even
the files you may edit.

| Map | Resource | Where |
|---|---|---|
| **Alder Hall**: ballroom and recital house | `utk_map_ballroom` | Richman Glen |
| **Used Cars**: used-car dealer | `utk_map_usedcars` | Mirror Park |
| **The Banjo String**: instrument shop and recording studio | `utk_map_studio` | Mirror Park |
| **VesPooches**: vet clinic, adoption and pet supplies | `utk_map_vespvet` | Vespucci |

Two resources come with every map and serve all of them: `utk_map_doors` (how the doors shut and sound) and `utk_mapscripts` (the menu `/utkmaps` and the exports).

## Is my map up to date?

You do not need to look here. Ten seconds after the server starts, `utk_mapscripts` reads [version.json](version.json) once. If something is older, the server
console says what is new, and the menu `/utkmaps` puts a yellow mark on that map. Nothing about your server is sent. `General.VersionCheck = false` in
`utk_mapscripts/config.lua` switches it off.

What changed in every version: [CHANGELOG.md](CHANGELOG.md).

## Updating

1. Keep a copy of the settings you changed: `config.lua`, `maps/<map>/config.lua` and your own pictures in `maps/<map>/boards`, all in `utk_mapscripts`
2. Download the resources named in the console from [your assets](https://portal.cfx.re/assets/granted-assets)
3. Replace the old folders. Keep their names, and keep one copy of `utk_map_doors` and `utk_mapscripts`, the newest
4. Put your settings back, restart the server and start the game anew

## Something is wrong, or you have a question

Open a [new issue](../../issues/new/choose). Please say which map and version, what you did and what happened, and add the errors from the server console and the
F8 console. A screenshot helps a lot, with the coordinates of the place if it is about the map itself.

Please do not post license keys, account details, server addresses, passwords or anything personal about your players.
