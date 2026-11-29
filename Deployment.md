DSWT runs on one server with Docker Compose. `deploy/dswt.py` loads the published images, prepares the database and checks the public endpoint.

## Set up a server

Prepare the server: Docker, a `dswt` user in the `docker` group, an empty `/opt/dswt` it owns, and a firewall allowing port 443 from anyone and port 22 from your address only. Docker's published ports bypass `ufw`, so use your provider's firewall. Point a DNS-only A record at the server; a proxied record breaks the game's pinned TLS.

```sh
python3 deploy/dswt.py keys --hostname HOSTNAME --ipv4 ADDRESS
python3 deploy/dswt.py deploy
python3 deploy/dswt.py verify
```

`keys` runs once and writes to `game/dswt-production/tls/`:

| File | Use |
|---|---|
| `connection.json` | The game's connection profile. Build with it as `WONDER_TRADE_PROFILE`. |
| `current.key`, `current.pem` | The server's key and certificate |
| `next.key` | The next key, for rotation. Keep a copy somewhere else and never put it on the server. |

The game has the hostname, address, port and both key pins built in. Changing the hostname or address, or losing both keys, means new patches for every player.

## Deploy

`deploy` needs a clean commit and deploys the images published for it. Services stop briefly. It can't delete data: the volumes are external. Before migrating it saves a database dump to `game/dswt-production/backups/`; keep dumps private.

After a verified release it frees disk by starting a fresh base backup and removing unused images. `python3 deploy/dswt.py tidy` does just that. To go back, deploy the older commit, restoring a dump if its schema needs it.

## Automatic deploys

Pushing to `main` deploys when it changes what runs on the server: `server/`, `validator/`, `LICENSE`, `NOTICE`, `deploy/` (except `deploy/terraform/`), `protocol/` and the deploy and image workflows. Other changes, like the game patch, docs and tooling, don't deploy. To deploy anyway, run **Deploy to production** by hand on `main`.

The workflow publishes audited images for the commit, joins the private tailnet and runs `dswt.py deploy`. Deploys run one at a time; a newer push replaces one still waiting.

The `production` environment holds its secrets: the `.env` values (`DISCORD_WEBHOOK_URL`, `DISCORD_ALERT_USER_ID`, `DSWT_BACKUP_PASSWORD`, `R2_ACCOUNT_ID`, `DSWT_BACKUPS_KEY`), `DSWT_CONNECTION_JSON`, a deploy-only `DSWT_SSH_KEY` with `DSWT_KNOWN_HOSTS`, and `TS_OAUTH_CLIENT_ID`, `TS_OAUTH_SECRET` and `DSWT_TAILNET_HOST`. CI never holds the server's private key, so the first deploy to a new server runs by hand.

To deploy by hand, run `deploy` from a clean checkout with `gh` signed in with `read:packages`. Pass `--ssh-host` to go over the tailnet. `--build` builds the images locally instead.

### Tailscale

CI joins the tailnet as a temporary `tag:ci` device that can reach only port 22 on the server.

1. Replace the tailnet's allow-all rule:

   ```json
   {
     "tagOwners": {"tag:ci": ["autogroup:admin"], "tag:dswt-server": ["autogroup:admin"]},
     "grants": [
       {"src": ["autogroup:member"], "dst": ["*"], "ip": ["*"]},
       {"src": ["tag:ci"], "dst": ["tag:dswt-server"], "ip": ["tcp:22"]}
     ]
   }
   ```

2. Create an OAuth client with the `auth_keys` write scope and tag `tag:ci`, and store it as `TS_OAUTH_CLIENT_ID` and `TS_OAUTH_SECRET`.
3. On the server run `sudo tailscale up --advertise-tags=tag:dswt-server`, and turn off key expiry for it.
4. Store its MagicDNS name or `100.x` address as `DSWT_TAILNET_HOST`.

### Rotating credentials

- **Deploy key:** make a new key, add it to `~dswt/.ssh/authorized_keys`, replace `DSWT_SSH_KEY`, run the workflow, then remove the old key.
- **Host key changed:** check it at the provider's console, then replace `DSWT_KNOWN_HOSTS`.
- **Tailscale OAuth client:** create a new one, replace both secrets, run the workflow, then revoke the old one.

### When a deploy fails

Nothing rolls back automatically.

| Stopped while | State |
|---|---|
| Publishing or before | Nothing changed. |
| Loading images or syncing files | The old release still serves, but `/opt/dswt` may hold the new files. |
| Starting | Trading is down until a deploy succeeds. A failed migration rolls back. |
| Verifying | The new release runs unverified. Check it, then fix forward or deploy the previous commit. |
| Tidying | The new release runs and is verified. Run `tidy` again. |

## Backups

`backup-uploader` copies each database log file and base backup, encrypted, to the private R2 bucket `dswt-backups`. A trade only completes once R2 has its log file, so an R2 outage pauses trades; Pokémon stay safe and trading resumes on its own. R2 keeps 30 days of base backups plus the log they need.

`.env` needs `R2_ACCOUNT_ID`, `DSWT_BACKUPS_KEY` and `DSWT_BACKUP_PASSWORD`. **Keep a copy of the password elsewhere**; without it the backups can't be read. The backup key expires 2027-11-05: replace it and deploy before then.

`python3 deploy/dswt.py restore-check` rebuilds the database from R2 alone in throwaway volumes. Run it after changing backups, and from time to time.

To recover, stop trading, restore the newest base backup and log into a new server, check it with `dswt-ledger verify`, compare it with what players last saw, and only then serve it. A restore that's behind what players saw stays paused. It never reissues or discards Pokémon.

## Infrastructure

`deploy/terraform` manages the Hetzner server, firewall and addresses, with state in the private R2 bucket `dswt-terraform`:

```sh
python3 deploy/dswt.py terraform init
python3 deploy/dswt.py terraform plan
```

`.env` needs `HETZNER_API_TOKEN`, `R2_ACCOUNT_ID`, `DSWT_TERRAFORM_KEY` and `DSWT_ADMIN_CIDRS`. A read-only token is enough to plan. To apply, use a temporary read-write token and read the plan first: it must never replace the server or its addresses. Nothing here runs in CI.

## Monitoring

```sh
ssh -i ~/.ssh/dswt -L 3000:127.0.0.1:3000 dswt@ADDRESS
```

Open `http://localhost:3000` and sign in as `admin` with the password in `/opt/dswt/secrets/grafana-admin-password`. Read logs with `docker compose -p dswt logs SERVICE` in `/opt/dswt`. Critical alerts go to Discord.

The **DSWT** dashboard refreshes every 30 seconds:

- **At a glance**: alerts firing, services and database up, time since the last off-site backup, free disk and memory, Pokémon waiting for a partner, trades waiting to be collected, the longest wait, trades completed in the last hour and per minute, and the 95th-percentile response time. Values turn yellow or red at the same limits as the alerts.
- **Trade backlog**: those queues and waits over time, trades matched and completed per minute, and requests by result.
- **Requests**, **Backups and storage** and **Host**: response times by operation, refused requests, backup age, the WAL archive size, disk, CPU and memory.

The server has been measured at about 1.2 trades a second (70 a minute). If the backlog keeps growing at that rate while response times stay low, players are trading faster than the server can pair them.

Known gaps: nothing alerts if the server or Prometheus itself is down, so use an outside uptime check. The local log archive grows until the next `deploy` or `tidy`; `DiskPressure` warns at 15% free.


## Custom Wonder Trade rollout

Deploy the server, matcher, ledger migration and validator policy together.
Release the clients after checking that strict submissions and recovery work
against the updated stack. A ROM that has saved the preference uses journal
format 2. Keep the updated patch and Companion installed for those saves.
Monitor permanent Submit refusals
(`dswt_submit_refusals_total`), oldest queue age and pending deliveries
(`dswt_oldest_queue_age_seconds_by_mode` and `dswt_pending_deliveries_by_mode`).
These use fixed generation and preference labels. Oldest delivery age helps
spot offers awaiting acknowledgement, including cases the server cannot
distinguish from a player leaving the game before collecting.
