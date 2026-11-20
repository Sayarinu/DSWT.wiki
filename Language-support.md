DSWT is tested on melonDS 1.1. The US versions are the main release. Other languages are ports of the same code, and each one has completed real trades in the emulator. Physical DS hardware isn't tested yet.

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
| Japanese | Port | In progress | Port |
| Korean | Port | Port | Port |

Every game trades with every other, and a Pokémon only goes to a game that can hold it. DSWT Patcher recognises your cartridge and tells you if it isn't supported. The exact versions are listed in [`patches/compatibility.json`](https://github.com/Sayarinu/DSWT/blob/main/patches/compatibility.json).

## Not supported yet

- Physical DS, DSi and 3DS hardware.
- Black, White, Black 2 and White 2.
