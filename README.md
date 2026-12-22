# ProposalMiner

Fetches validated proposals and status reports from the KNMF proposal system and creates a shared
collection with a research plan for each proposal in a Chemotion ELN. It runs every 10 minutes.

Requires a **Chemotion ELN 4.x** server.

## Add it to a running Chemotion

Add this service next to `db` and `eln` in the `docker-compose.yml` of Chemotion. Adjust the service
and network names if yours differ.

```yaml
  proposalminer:
    image: mstarman/knmfproposalminer:1.0.0
    restart: unless-stopped
    depends_on:
      - db
      - eln
    env_file:
      - ./proposalminer/proposalminer.env
    volumes:
      - ./proposalminer/proposal.sqlite3:/srv/app/proposal.sqlite3
      - ./proposalminer/logs:/srv/app/logs
    networks:
      - chemotion
```

### Configuration

Create `proposalminer/proposalminer.env`:

```ini
MODE=PRODUCTION
LOG_DIR=/srv/app/logs/proposalminer.log

CHEMOTION_URL=http://eln:4000
CHEMOTION_USER=...
CHEMOTION_PASSWORD=...

CHEMOTION_DB_NAME=chemotion
CHEMOTION_DB_HOST=db
CHEMOTION_DB_PORT=5432
CHEMOTION_DB_USER=postgres
CHEMOTION_DB_PASSWORD=...

PROPOSAL_URL=https://proposal.knmf.kit.edu
PROPOSAL_USER=...
PROPOSAL_PASSWORD=...
```

The values must not contain spaces or `%`. `LOG_DIR` is the path of the log file, not of a folder.

### First start

The SQLite file must exist before the container starts, otherwise Docker creates a folder with that
name.

```bash
mkdir -p proposalminer/logs
touch proposalminer/proposal.sqlite3
chmod 600 proposalminer/proposalminer.env
docker compose up -d proposalminer
```

When you replace an older container that has no volume, copy its database before the first start.
With an empty database, old proposals are created and shared again.

```bash
docker stop <old-container>
docker cp <old-container>:/srv/app/proposal.sqlite3 proposalminer/
```

### Check that it works

Start a run right away (this is a real run: it creates and shares collections) and follow the log:

```bash
docker compose exec proposalminer bash /srv/app/cron_entrypoint.sh
tail -f proposalminer/logs/proposalminer.log
```

Errors that stop a scheduled run are written to `/var/log/cron.log` inside the container, not to
`docker compose logs`.
