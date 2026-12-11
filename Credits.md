DSWT is built on the work of many open source and community projects. Thank you to everyone who makes and maintains them.

This page says who made what and how DSWT uses it. For license terms, see [NOTICE](https://github.com/Sayarinu/DSWT/blob/main/NOTICE) and [LICENSES](https://github.com/Sayarinu/DSWT/tree/main/LICENSES). A credit here doesn't mean a project endorses DSWT.

## Game Decompilations

The patched games exist because these communities worked out how the originals work.

| Project | Used for |
|---|---|
| [pret/pokeplatinum](https://github.com/pret/pokeplatinum) | Platinum |
| [pret/pokeheartgold](https://github.com/pret/pokeheartgold) | HeartGold and SoulSilver |
| [pret/pokediamond](https://github.com/pret/pokediamond) | Diamond and Pearl |
| [Project-Holon/aletheia](https://github.com/Project-Holon/aletheia) | Black and White |
| [fuddlesworth/pokebw2](https://github.com/fuddlesworth/pokebw2) | Black 2 and White 2 |
| [ds-pokemon-hacking/swan](https://github.com/ds-pokemon-hacking/swan) | Symbol names that pokebw2 uses |

## DS Companion

| Project | Used for |
|---|---|
| [BlocksDS](https://github.com/blocksds/sdk) | The SDK the Companion is built with, including grit and ndstool |
| [libnds](https://github.com/blocksds/libnds) | Access to the DS and DSi hardware |
| [DSWiFi](https://github.com/blocksds/dswifi) | Wi-Fi, with a DSi driver derived from dsiwifi |
| [lwIP](https://savannah.nongnu.org/projects/lwip/) | Networking, as part of DSWiFi |
| [FatFs](http://elm-chan.org/fsw/ff/) | Reading and writing the SD card |
| [picolibc](https://github.com/picolibc/picolibc) | The C library, from the [Wonderful Toolchain](https://wonderful.asie.pl/) |
| [FeOS Sound System](https://github.com/fincs/FSS) by fincs | The music player |
| [Galmuri](https://github.com/quiple/galmuri) by Lee Minseo | The pixel font |

## Trading and the Server

| Project | Used for |
|---|---|
| [PKHeX](https://github.com/kwsch/PKHeX) by Kaphotics and contributors | Checking that every Pokémon is legal |
| [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) and [TF-PSA-Crypto](https://github.com/Mbed-TLS/TF-PSA-Crypto) | Secure connections from the games and the Companion |
| [OpenSSL](https://github.com/openssl/openssl) | Cryptography on the server |
| [gRPC](https://github.com/grpc/grpc), [gRPC for .NET](https://github.com/grpc/grpc-dotnet) and [Protocol Buffers](https://github.com/protocolbuffers/protobuf) | Messages between the server's services |
| [Boost](https://www.boost.org/) | Networking in the C++ server |
| [PostgreSQL](https://www.postgresql.org/) | The trade database |
| [.NET](https://github.com/dotnet/runtime) | Running the legality validator |
| [Prometheus](https://github.com/prometheus/prometheus), [Grafana](https://github.com/grafana/grafana), [Loki](https://github.com/grafana/loki) and [Alloy](https://github.com/grafana/alloy) | Monitoring |
| [rclone](https://github.com/rclone/rclone) | Backups |

## DSWT Patcher

| Project | Used for |
|---|---|
| [Flips](https://github.com/Alcaro/Flips) by Alcaro | Making the patches |
| [Universal Pokémon Randomizer FVX](https://github.com/upr-fvx/universal-pokemon-randomizer-fvx) | The randomizer. It builds on [UPR ZX](https://github.com/Ajarmar/universal-pokemon-randomizer-zx) by Ajarmar and the original [Universal Pokémon Randomizer](https://github.com/Dabomstew/universal-pokemon-randomizer) by Dabomstew |
| [PyInstaller](https://github.com/pyinstaller/pyinstaller), [Python](https://www.python.org/) and [Tcl/Tk](https://www.tcl-lang.org/) | The desktop app |

## Build and Test Tools

| Project | Used for |
|---|---|
| [ds-decomp](https://github.com/AetiasHax/ds-decomp) by AetiasHax, with [fuddlesworth's fork](https://github.com/fuddlesworth/ds-decomp) and [ds-rom](https://github.com/fuddlesworth/ds-rom) | Taking apart and rebuilding Black 2 and White 2 ROMs |
| [wibo](https://github.com/decompals/wibo), [sjiswrap](https://github.com/encounter/sjiswrap), [Metroskrew](https://github.com/mid-kid/metroskrew) and [Wine](https://www.winehq.org/) | Running the games' original build tools |
| [Meson](https://github.com/mesonbuild/meson), [Ninja](https://ninja-build.org/), [CMake](https://cmake.org/), [GCC](https://gcc.gnu.org/) and [LLVM](https://llvm.org/) | Building the code |
| [metang](https://github.com/lhearachel/metang), [RapidJSON](https://github.com/Tencent/rapidjson) and [yyjson](https://github.com/ibireme/yyjson) | Processing game data during builds |
| [Capstone](https://github.com/capstone-engine/capstone) | Reading machine code when building Black and White |
| [GoogleTest](https://github.com/google/googletest), [Ruff](https://github.com/astral-sh/ruff), [gitleaks](https://github.com/gitleaks/gitleaks) and [Trivy](https://github.com/aquasecurity/trivy) | Testing and checking the code |
| [libretro-database](https://github.com/libretro/libretro-database) | Checksums that identify each game version |

## Playing

| Project | Used for |
|---|---|
| [melonDS](https://github.com/melonDS-emu/melonDS) | Playing the patched games on a computer |
| [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu) | Starting the Companion on a DSi or 3DS |

## Protocol Research

DSWT's GTS and Wi-Fi services are its own code. Notes from the [Poké Classic Framework](https://github.com/mm201/pkmn-classic-framework) helped us understand how the GTS behaves, and [dwc_network_server_emulator](https://github.com/barronwaffles/dwc_network_server_emulator) did the same for the Wi-Fi login. No code from either is in DSWT.

## Missing Someone?

If we left out a project, please [open an issue](https://github.com/Sayarinu/DSWT/issues) and we'll add it.
