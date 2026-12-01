You need Python 3.12+, Docker and a legally supplied dump of the cartridge you build for. Nothing under `game/` is ever committed: it holds the upstream workspaces, builds, keys and saves.

## How the Build Works

DSWT doesn't contain the games. Each build prepares a local workspace from the pinned [pret](https://github.com/pret) decompilation, adds the project's code from `src/client/` and builds inside a container, or natively with the macOS mode below.

| Game | Upstream | Workspace |
|---|---|---|
| Platinum | pokeplatinum (`src/client/games/upstream.json`) | `game/pokeplatinum/` |
| HeartGold, SoulSilver | pokeheartgold (`src/client/games/upstream-pokeheartgold.json`) | `game/pokeheartgold/` |
| Diamond, Pearl | pokediamond (`src/client/games/upstream-pokediamond.json`) | `game/pokediamond/` |

Preparing never overwrites your own edits in a workspace. If you changed a generated file, move the workspace aside first.

## Build the Patched Game

The game needs a connection profile: the server's hostname, address, port and key pins. Use the one from your local stack or your server (see [Running the Server](Running-the-Server)).

```sh
WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json ./scripts/build/build-rom.sh
```

| Setting | Values |
|---|---|
| `ROM_GAME` | `platinum` (default), `heartgold`, `soulsilver`, `diamond`, `pearl`, `black2`, `white2`, `black`, `white` |
| `ROM_REVISION` | Platinum `0`, `1` (default) or `10` (European English, needs `DSWT_EUROPE_ROM` set to your own European dump); HeartGold/SoulSilver `0`; Diamond/Pearl `5` |
| `ROM_BUILD_JOBS` | Parallel build jobs (default 1) |
| `ROM_BUILD_HOST` | `docker` (default) or `macos` for native Diamond/Pearl and Black 2/White 2 builds |
| `DSWT_BW2_ROM` / `DSWT_BW_ROM` | Your own USA/Europe dump of Black 2/White 2 or Black/White; required for those games |
| `DSWT_WFC_DOMAIN` | The Wi-Fi domain for the GTS and trading with friends. Development builds default to `wfc.dswt.invalid`, which connects nowhere |
| `DSWT_WFC_RELEASE` | `1` uses the production domain `dswt.sayarin.xyz`. Production Wonder Trade builds turn it on automatically |

Outputs:

| Game | File |
|---|---|
| Platinum | `game/pokeplatinum/build/pokeplatinum.us.nds` |
| HeartGold, SoulSilver | `game/pokeheartgold/build/<game>.us/poke<game>.us.nds` |
| Diamond, Pearl | `game/pokediamond/build/<game>.us/poke<game>.us.nds` |
| Black 2, White 2 | `game/pokebw2/build/poke<game>_us.nds` |
| Black, White | `game/aletheia/build/dswt/<game>.nds` |

French, German, Italian and Spanish Platinum aren't built from source: Wonder Trade is added to your own dump instead ([Retail Ports](Retail-Ports)).

Black 2 and White 2 build from pokebw2. Black and White aren't relinked: the first build runs aletheia's pristine build (about 1.5 to 2 hours), then adds Wonder Trade to your dump; later builds take a few minutes ([Retail Ports](Retail-Ports#black-and-white)). By default, both run CodeWarrior through Wine or wibo in an x86-64 Linux container. On Apple Silicon, see [Docker on Apple Silicon](#docker-on-apple-silicon). Patched Gen V games keep the cartridge's DSi signatures unchanged, so they run in DS mode only.

### Docker on Apple Silicon

Docker builds use x86-64 (`linux/amd64`) containers. Platinum, HeartGold, SoulSilver, Black and White build in Docker on Apple Silicon. Diamond, Pearl, Black 2 and White 2 need the native macOS mode: their Windows tools fail inside those containers under both Rosetta and QEMU.

Use a short, space-free checkout, such as `~/.cache/dswt-native`. Native mode refuses repository, workspace and TLS paths containing whitespace; a symlink to a checkout containing spaces does not make that checkout supported. Use a separate workspace for native builds rather than reusing Linux build outputs.

Install Python 3.12+, Docker Desktop with its BuildKit plugin, Xcode command line tools, and the native tools:

```sh
xcode-select --install
softwareupdate --install-rosetta --agree-to-license
brew install make coreutils gnu-sed gnu-tar pkg-config libpng llvm ninja arm-none-eabi-binutils
brew install --cask wine-stable
```

For modified Black 2/White 2, also install Rust through rustup and its `1.100` toolchain (`rustup toolchain install 1.100`). Native mode checks prerequisites before preparing the game. It puts Homebrew's GNU Make, coreutils, sed and tar, and LLVM on PATH for the build. GNU tar is needed for `--skip-old-files`; macOS's BSD tar does not support that option. Leave the system Python unchanged; set `PYTHON` to your separate Python 3.12+ interpreter if needed.

From the checkout root, use your local/test connection profile and your own cartridge dump:

```sh
ROM_BUILD_HOST=macos ROM_GAME=diamond ROM_BUILD_JOBS=8 \
  WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json scripts/build/build-rom.sh

ROM_BUILD_HOST=macos ROM_GAME=black2 ROM_BUILD_JOBS=8 \
  DSWT_BW2_ROM=/path/to/black2-us.nds \
  WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json scripts/build/build-rom.sh
```

Use `pearl` or `white2` for the other versions. `--pristine` works with the same mode, builds in a separate workspace and checks the original checksums; it does not need a connection profile. Output paths are the same as in the table above. Modified Black 2/White 2 ROMs run in DS mode only.

The first native build still needs Docker to build the pinned Diamond/Pearl tool image and copy its compilers, SDK tools and MSL headers into `game/rom-macos/assets/`. It does not execute the Windows tools inside that container. Diamond/Pearl runs them through macOS Wine; Black 2/White 2 downloads the upstream macOS wibo and runs it through Rosetta. Modified Black 2/White 2 also compiles a native `dsd` with Rust 1.100 from verified source archives, applying the same secure-area patch as the Docker build. Later builds reuse the local tools. If the build reports outdated native assets, move `game/rom-macos/assets/` aside and retry.

No `mac-docker` shim, PATH interception, `BUILD_ROM` override or files from `testing-scripts/` are needed. Without `ROM_BUILD_HOST=macos`, the Docker build path is unchanged.

If pulling or building an image hangs, Docker's credential helper may be stuck. Use a configuration without a `credsStore` entry, keeping the Desktop context and CLI plugins available:

```sh
mkdir -p game/docker-config
cp -R ~/.docker/contexts game/docker-config/
printf '%s\n' '{"currentContext":"desktop-linux"}' > game/docker-config/config.json
ln -s /Applications/Docker.app/Contents/Resources/cli-plugins game/docker-config/cli-plugins
DOCKER_CONFIG="$PWD/game/docker-config" ROM_BUILD_HOST=macos ROM_GAME=diamond \
  WONDER_TRADE_PROFILE=game/local-e2e/tls/connection.json scripts/build/build-rom.sh
```

Use a fresh configuration directory for those setup commands. Docker Desktop must be running; `game/` keeps this configuration out of git.

HeartGold and SoulSilver builds leave the game code uncompressed, so their patches carry only new code ([Patches and Releases](Patches-and-Releases)).

## Build the DS Companion

The [DS Companion](DS-Companion) is a separate DSi app in `src/client/companion/`, built with the pinned BlocksDS toolchain in a container. It needs the same connection profile as the game:

```sh
CONNECTION_PROFILE=game/local-e2e/tls/connection.json ./scripts/build/build-companion.sh
```

The ROM is `game/companion/dswt.nds`. The default connection profile points to the production server. For a local server, supply the profile from your local stack as `CONNECTION_PROFILE`; a real console needs the stack to listen on your private LAN address (`stack.py up --listen` and `stack.py console-profile`). Set `CP_CARD_SAVE_WRITES=1` to build the cartridge-trading variant used in the release. Local builds default to read-only cartridge access. `COMPANION_BUILD_JOBS` sets the number of parallel build jobs.

The companion's host tests run without a console:

```sh
cmake -S src/client/companion/tests -B game/companion-tests
cmake --build game/companion-tests --parallel 2
ctest --test-dir game/companion-tests --output-on-failure
```

Use `scripts/build/package-companion.py` to package the homebrew. It includes the project license, the license texts under `LICENSES/` and the applicable component notices under `LICENSES/notices/`. The release notice must identify where recipients can obtain the exact BlocksDS `sys/crts` sources used in the build. See [NOTICE](https://github.com/Sayarinu/DSWT/blob/main/NOTICE).

## Check the Original Build

`--pristine` builds the unmodified game in a separate workspace and checks it matches the retail cartridge byte for byte:

```sh
ROM_REVISION=0 ./scripts/build/build-rom.sh --pristine
ROM_GAME=heartgold ./scripts/build/build-rom.sh --pristine
```

## Identify a Dump

```sh
python3 scripts/port/identify-rom.py /path/to/rom.nds
```

It names the game and the planned patch for a verified dump, and explains anything else. It never changes the file.

## Updating an Upstream

Record the new revision in `src/client/games/UPSTREAM.md` and the matching `src/client/games/upstream*.json`, keep upstream notices, and rebuild with `--pristine` to prove the checksums still match.

## Checks

CI runs on every pull request. The workflows are in [`.github/workflows/`](https://github.com/Sayarinu/DSWT/tree/main/.github/workflows).
