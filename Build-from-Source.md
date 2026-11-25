You need Python 3.12+, Docker and a legally supplied dump of the cartridge you build for. Nothing under `game/` is ever committed: it holds the upstream workspaces, builds, keys and saves.

## How the build works

DSWT doesn't contain the games. Each build prepares a local workspace from the pinned [pret](https://github.com/pret) decompilation, adds the project's code from `client/` and builds inside a container.

| Game | Upstream | Workspace |
|---|---|---|
| Platinum | pokeplatinum (`client/upstream.json`) | `game/pokeplatinum/` |
| HeartGold, SoulSilver | pokeheartgold (`client/upstream-pokeheartgold.json`) | `game/pokeheartgold/` |
| Diamond, Pearl | pokediamond (`client/upstream-pokediamond.json`) | `game/pokediamond/` |

Preparing never overwrites your own edits in a workspace. If you changed a generated file, move the workspace aside first.

## Build the patched game

The game needs a connection profile: the server's hostname, address, port and key pins. Use the one from your [local stack](Local-Testing) or your [server](Deployment).

```sh
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ./scripts/build-rom.sh
```

| Setting | Values |
|---|---|
| `ROM_GAME` | `platinum` (default), `heartgold`, `soulsilver`, `diamond`, `pearl`, `black2`, `white2`, `black`, `white` |
| `ROM_REVISION` | Platinum `0`, `1` (default) or `10` (European English, needs `DSWT_EUROPE_ROM` set to your own European dump); HeartGold/SoulSilver `0`; Diamond/Pearl `5` |
| `ROM_BUILD_JOBS` | Parallel build jobs (default 1) |
| `DSWT_BW2_ROM` / `DSWT_BW_ROM` | Your own USA/Europe dump of Black 2/White 2 or Black/White; required for those games |

Outputs:

| Game | File |
|---|---|
| Platinum | `game/pokeplatinum/build/pokeplatinum.us.nds` |
| HeartGold, SoulSilver | `game/pokeheartgold/build/<game>.us/poke<game>.us.nds` |
| Diamond, Pearl | `game/pokediamond/build/<game>.us/poke<game>.us.nds` |
| Black 2, White 2 | `game/pokebw2/build/poke<game>_us.nds` |
| Black, White | `game/aletheia/build/dswt/<game>.nds` |

French, German, Italian and Spanish Platinum aren't built from source: Wonder Trade is added to your own dump instead ([Retail Ports](Retail-Ports)).

Black 2 and White 2 build from pokebw2. Black and White aren't relinked: the first build runs aletheia's pristine build (about 1.5 to 2 hours), then adds Wonder Trade to your dump; later builds take a few minutes ([Retail Ports](Retail-Ports#black-and-white)). Both run CodeWarrior through Wine or wibo in an x86-64 Linux container. On Apple Silicon, see [Docker on Apple Silicon](#docker-on-apple-silicon). Patched Gen V games keep the cartridge's DSi signatures unchanged, so they run in DS mode only.

### Docker on Apple Silicon

The game builds run in x86-64 (`linux/amd64`) containers.

- **Diamond, Pearl, Black 2 and White 2 don't build in Docker on Apple Silicon.** Their Nintendo tools run through wibo and Wine (ntrcomp), which fail in x86-64 containers there, whether Docker Desktop emulates with Rosetta or QEMU. Build those games on an x86-64 Linux host. Platinum, HeartGold, SoulSilver, Black and White build in Docker either way.
- **If a build hangs pulling or building an image**, Docker's credential helper may be stuck. Point Docker at a configuration without one:

  ```sh
  mkdir -p game/docker-config && echo '{}' > game/docker-config/config.json
  DOCKER_CONFIG="$PWD/game/docker-config" ./scripts/build-rom.sh
  ```

  Any `config.json` without a `credsStore` entry works; `game/` keeps it out of git.

HeartGold and SoulSilver builds leave the game code uncompressed, so their patches carry only new code ([Patches and Releases](Patches-and-Releases)).

## Build the DS Companion

The [DS Companion](DS-Companion) is a separate DSi app in `companion/`, built with the pinned BlocksDS toolchain in a container. It needs the same connection profile as the game:

```sh
CONNECTION_PROFILE=game/local-e2e/tls/connection.json ./scripts/build-companion.sh
```

The ROM is `game/companion/dswt-companion.nds`. `COMPANION_BUILD_JOBS` sets the parallel jobs (default: every core). Without `CONNECTION_PROFILE` it uses `companion/connection-profile.json`, a placeholder that names no real server: the build works, but it can't trade. To test on a console against your own machine, use a console profile ([Local Testing](Local-Testing#test-on-a-dsi-or-3ds)).

The companion's host tests run without a console:

```sh
cmake -S companion/tests -B game/companion-tests
cmake --build game/companion-tests --parallel 2
ctest --test-dir game/companion-tests --output-on-failure
```

A shipped companion carries the notices in [`NOTICE`](https://github.com/Sayarinu/DSWT/blob/main/NOTICE): put `NOTICE`, `LICENSE`, `licensing/mbedtls.txt` and the `licensing/ds-companion-*.txt` files in the same zip, and link the exact BlocksDS `sys/crts` source it was built with.

## Check the original build

`--pristine` builds the unmodified game in a separate workspace and checks it matches the retail cartridge byte for byte:

```sh
ROM_REVISION=0 ./scripts/build-rom.sh --pristine
ROM_GAME=heartgold ./scripts/build-rom.sh --pristine
```

## Identify a dump

```sh
python3 scripts/identify-rom.py /path/to/rom.nds
```

It names the game and the planned patch for a verified dump, and explains anything else. It never changes the file.

## Updating an upstream

Record the new revision in `client/UPSTREAM.md` and the matching `client/upstream*.json`, keep upstream notices, and rebuild with `--pristine` to prove the checksums still match.

## Checks

The checks CI runs, and how to run them yourself, are listed in [AGENTS.md](https://github.com/Sayarinu/DSWT/blob/main/AGENTS.md#checks).
