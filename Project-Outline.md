DSWT has three parts: the patched games, the DS Companion and the server. They talk over the Wonder Trade wire protocol, and, for the GTS and trading with friends, over the games' own Nintendo Wi-Fi Connection protocols.

## How the Parts Fit

| Part | What it does |
|---|---|
| **Patched game** | Your own ROM with DSWT's code added. It adds the Wonder Trade menu, keeps a journal of every trade step in the save, and points the game's Wi-Fi at DSWT's servers. |
| **DS Companion** | A DSi homebrew app. It trades from a save on the SD card or from the cartridge, with the same journal as the patched game, and adds friend trades by code. |
| **Server** | Pairs Wonder Trade offers, runs the GTS, helps friends' games find each other, and checks every Pokémon that passes through it. |
| **Legality validator** | A separate service built on [PKHeX.Core](https://github.com/kwsch/PKHeX) that checks each Pokémon. |

## Repository Layout

| Path | Contents |
|---|---|
| `src/client/core/` | Shared DS code: the trade engine, journal, TLS connection and save layouts |
| `src/client/games/` | The changes added to each game, plus the pinned upstream versions |
| `src/client/companion/` | The DS Companion |
| `src/server/` | The C++ server: Wonder Trade gateway, backend, matcher, ledger, and the Wi-Fi, matchmaking and GTS services |
| `src/validator/` | The legality validator (GPL; see its notices) |
| `src/shared/protocol/` | The Wonder Trade wire format shared by the games and the server |
| `deploy/` | Docker Compose, Terraform and monitoring for the server |
| `scripts/` | Build, prepare and port scripts |
| `tools/` | DSWT Patcher, the local test stack, release and image audit tools, and builder images |
| `LICENSES/` | License texts, component notices in `notices/`, and the redistribution record |

The games themselves are never in the repository. Builds start from the pinned [pret](https://github.com/pret) decompilations and your own cartridge dumps.

## How a Wonder Trade Works

1. The game writes each step to its journal before it acts, so a crash or power cut can always resume.
2. It connects to the server over TLS with pinned keys and offers the Pokémon.
3. The server checks the Pokémon, stores it, and pairs it with another offer from the same generation.
4. When the player collects, the server hands over the partner's Pokémon, and the game saves it and confirms.

Each step can be retried safely: the server never loses or duplicates a Pokémon. See [Protocol](Protocol) for the details.

## Where to Go Next

- [Build from Source](Build-from-Source): build the patched game or the DS Companion.
- [Running the Server](Running-the-Server): run the server locally or on a VPS.
- [Retail Ports](Retail-Ports): how other languages and Black and White are supported.
- [Patches and Releases](Patches-and-Releases): how patches are made and published.
