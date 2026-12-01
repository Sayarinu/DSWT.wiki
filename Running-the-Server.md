The server runs with Docker Compose. This page is the short version; the code in `src/server/`, `deploy/` and `tools/local-stack/` is the full reference.

## On Your Own Machine

The local stack runs the gateway, backend, validator and database with private test keys. It only listens on your machine.

```sh
python3 tools/local-stack/stack.py --workspace game/local-e2e init
python3 tools/local-stack/stack.py --workspace game/local-e2e up
python3 tools/local-stack/stack.py --workspace game/local-e2e verify
python3 tools/local-stack/stack.py --workspace game/local-e2e down
```

`init` writes a connection profile to `game/local-e2e/tls/connection.json`. Build the game or the Companion with it (see [Build from Source](Build-from-Source)) to trade against your stack. Never point a test build at production.

## On a VPS

1. Prepare a server with Docker, a firewall, and a DNS-only A record.
2. Run `python3 deploy/dswt.py keys --hostname HOSTNAME --ipv4 ADDRESS` once to create the server's keys and the games' connection profile.
3. Run `python3 deploy/dswt.py deploy`, then `python3 deploy/dswt.py verify`.

After that, merging a server change to `main` deploys it automatically. `deploy/terraform` describes the server and firewall; run it through `python3 deploy/dswt.py terraform`.

The server needs these ports open:

| Port | Used for |
|---|---|
| TCP 443 | Wonder Trade |
| TCP 80 | Wi-Fi login and the GTS |
| TCP 29900, 29901 | Wi-Fi profiles and friend lists |
| UDP 27900, TCP 28910, UDP 27901 | Finding and connecting to friends' games |
