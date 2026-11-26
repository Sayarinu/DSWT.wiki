DSWT is tested on melonDS 1.1. The US versions are the main release. Other languages are ports of the same code, and each one has completed real trades in the emulator. The patched games aren't tested on physical hardware; on a DSi or 3DS, saves from every supported game trade through the **[DS Companion](DS-Companion)**.

## Status

| Status | Meaning |
|---|---|
| **Main** | Built from the [pret](https://github.com/pret) decompilation and covered by every release check. |
| **Regional** | Same code as the US version, built the same way with the region's details. |
| **Port** | Wonder Trade added to the cartridge's own game. See [Retail Ports](Retail-Ports). |
| **In progress** | Being worked on; no patch yet. |

## Games

| Language | Platinum | Diamond and Pearl | HeartGold and SoulSilver |
|---|---|---|---|
| English (US) | **Main** (Rev 0 and Rev 1) | **Main** (Rev 5) | **Main** |
| English (Europe) | Regional | Regional (Rev 5) | Regional |
| French | Port | Port (Rev 5) | Port |
| German | Port | Port (Rev 5) | Port |
| Italian | Port | Port (Rev 5) | Port |
| Spanish | Port | Port (Rev 5) | Port |
| Japanese | Port | Port (Diamond Rev 1, Pearl Rev 6) | Port |
| Korean | Port | Port | Port |

### Gen V

| Language | Black and White | Black 2 and White 2 |
|---|---|---|
| English (USA/Europe) | Port | **Main** (built from [pokebw2](https://github.com/fuddlesworth/pokebw2)) |

Black and White are built by adding Wonder Trade to your own dump, using [aletheia](https://github.com/Project-Holon/aletheia)'s link as the game's map. Patched Gen V games run in DS mode only, and Gen V games trade only with each other.

Every Gen IV game trades with every other, and a Pokémon only goes to a game that can hold it. DSWT Patcher recognises your cartridge and tells you if it isn't supported. The exact versions are listed in [`client/games/compatibility.json`](https://github.com/Sayarinu/DSWT/blob/main/client/games/compatibility.json).

## Not supported yet

- Patched games on physical DS, DSi and 3DS hardware. Use the [DS Companion](DS-Companion) on a DSi or 3DS.
- Black, White, Black 2 and White 2 in languages other than English.
