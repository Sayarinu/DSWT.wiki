Test against your own copy of the server. Never point a test build at production, and never commit ROMs, saves, keys or seeds.

## Run the server locally

You need Docker and Python 3.9+ (3.12+ for the test runners below).

```sh
python3 tools/local-stack/stack.py --workspace game/local-e2e init
python3 tools/local-stack/stack.py --workspace game/local-e2e up
python3 tools/local-stack/stack.py --workspace game/local-e2e status
python3 tools/local-stack/stack.py --workspace game/local-e2e verify
python3 tools/local-stack/stack.py --workspace game/local-e2e down
```

- `init` creates private test keys and the game's connection profile, `game/local-e2e/tls/connection.json`.
- `up` builds and starts the gateway, backend, legality validator and database, then checks a real trade route. Only `127.0.0.1:8443` is reachable, and only from this machine.
- `down` keeps the database and keys. There's no reset: keep the workspace with any saves enrolled against it.
- `control/matcher-hold` pauses new matches for tests.
- `init --port N` runs a second stack side by side. Use the default 8443 for the emulator harness below, which reaches the server inside its container.
- `init --observability 13000 24224` adds local Prometheus, Loki, Alertmanager and Grafana. Check them with `tools/local-stack/observability.py --workspace … verify`.
- Pick a local Docker context explicitly if you have several, e.g. `DOCKER_CONTEXT=default`.

Build the game with that profile ([Build from Source](Build-from-Source)). In melonDS the game reaches your machine at `10.64.0.1`.

## Test on a DSi or 3DS

The [DS Companion](DS-Companion) runs on a real console, which reaches your machine over your home network instead.

1. Start the stack on your computer's private LAN address, for example `192.168.1.20`:

   ```sh
   python3 tools/local-stack/stack.py --workspace game/local-e2e up --listen 192.168.1.20
   ```

   Only private addresses (`10.x`, `172.16-31.x`, `192.168.x`) or `127.0.0.1` are accepted: the stack uses test keys and must never face the internet. Your firewall must let the console reach that address on the stack's port (8443 by default).
2. Write a profile with that address. `--listen` must match the one the stack is running on, and `--output` must be a new file:

   ```sh
   python3 tools/local-stack/stack.py --workspace game/local-e2e console-profile \
     --listen 192.168.1.20 --output game/local-e2e/console.json
   ```

3. Build the companion with it ([Build from Source](Build-from-Source#build-the-ds-companion)):

   ```sh
   CONNECTION_PROFILE=game/local-e2e/console.json ./scripts/build-companion.sh
   ```

4. Copy `game/companion/dswt-companion.nds` to the SD card and start it in DSi mode. Use a copy of a save: the companion edits saves in place.

`up` without `--listen` goes back to `127.0.0.1`; a companion built for the LAN address can't reach it then. The companion logs to `sd:/_nds/dswt/companion-log.txt`.

## Test saves

Give each test client its own copy of a save with a fresh Wonder Trade journal:

```sh
python3 scripts/provision-save.py /path/to/original.sav game/device-test/a.sav --target us-rev1
```

It only accepts a save whose Wonder Trade area is blank, and never overwrites a file. `tools/local-stack/save_variant.py` makes variants with Eggs, held items, HP or moves edited.

## Emulator test harness

`tools/local-stack/emulator.py` runs the [durable emulator](Durable-Emulator) in a container that shares the local server's network. Build `dswt-emulator-builder` first.

| Command | What it does |
|---|---|
| `create --save … --rom … --target …` | Make a named profile from a blank-journal save and a built ROM, for any supported game |
| `start` | Run it. `--fault-phase N --fault-at K` arms a crash at a chosen save write |
| `events '[…]'` | Press keys, tap the touch screen, take screenshots |
| `kill`, `kill-at-fault`, `quit` | Stop it hard, at the armed crash, or normally |
| `snapshot NAME`, `fork`, `inspect` | Keep checked save evidence, copy a profile to test copied saves, read its journal |

Run it on Btrfs, ext4 or XFS; a memory-backed `/tmp` isn't supported.

## Automated suites

With the stack up, using Python 3.12+:

| Command | What it proves |
|---|---|
| `tools/local-stack/acceptance.py --workspace game/local-e2e --case all` | Real trades with native test clients: repeats, cancels, full storage, lost replies, crashes, old copies, outages, validator restarts and illegal Pokémon. Nothing is lost or duplicated. |
| `tools/local-stack/recovery.py --workspace game/local-e2e` | The database can be rebuilt from a base backup plus its log, and anything behind what players saw is refused |
| `tools/local-stack/load.py --workspace game/local-e2e` | One hour of 1,000 clients at the 10-trades-per-second target (about 75 minutes) |
| `tools/local-stack/isolation.py policy` and `audit` | Workflow permissions, repository settings and how the running stack is locked down |

`stack.py init --production` runs the final production images, including a real write-ahead log archive.

Reports stay private under the workspace. These are local measurements: they say nothing about off-site backups or the hosted server.

## Client tests

```sh
tls_source="$(python3 scripts/prepare-tls.py)"
cmake -S client/tests -B game/tls-tests -DMBEDTLS_SOURCE="$tls_source"
cmake --build game/tls-tests --parallel 2
ctest --test-dir game/tls-tests --output-on-failure
python3 client/tests/test_tls.py game/tls-tests/tls_probe
```

These cover the trade engine, journal, recovery gate, wire format, TLS and Pokémon data handling. On a host with a debugger attached, set `ASAN_OPTIONS=detect_leaks=0`.

Scripts used only for testing live in your local, gitignored `testing-scripts/` folder. `testing-scripts/build-recovery-probe.py`, for example, builds a separate test ROM that checks the game's save guards and that a party delivery is built identically twice.

## In the game

Holding **Select** while choosing **Info** shows connection time, peak TLS memory, worker stack use and the longest frame gap. Errors show a support code.

## Security choices

The game uses TLS 1.2 (ECDHE-ECDSA P-256, ChaCha20-Poly1305, SHA-256), checks the server's hostname and accepts either of two pinned public keys. There's no plaintext fallback, session resumption or redirect. The profile holds a fixed IPv4 address, so the game never does a DNS lookup; a new address means a new build.

The game builds its randomness from device noise and your button and touch input over many frames before it first connects, and stores a seed in its journal that's refreshed before every use. Treat this as a careful readiness check, not a guarantee: replaying every input exactly could reproduce it.
