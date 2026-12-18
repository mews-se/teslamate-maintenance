# teslamate-maintenance

Interactive maintenance menu for a [TeslaMate](https://github.com/teslamate-org/teslamate)
installation running on docker compose. It wraps the
[maintenance chapter](https://docs.teslamate.org/docs/maintenance/backup) of the
TeslaMate docs in a single script with built-in checks and confirmations.

```
TeslaMate maintenance - /home/user/teslamate (database teslamate on service database)
  1) Stack status
  2) Backup database
  3) Restore database from backup
  4) Close an unfinished drive
  5) Close an unfinished charge
  6) Delete a drive
  7) Delete a charge
  8) Remove a vehicle and all its data
  9) Reindex database
 10) Upgrade PostgreSQL (major version)
  q) Quit
```

## Safety checks

- Every dump is verified (pg_dump start and end markers) before it is trusted,
  both when created and before a restore.
- Restore, vehicle removal and PostgreSQL upgrades take a verified backup of the
  current database first, automatically. Restore and upgrade stop the
  application services before that backup. Deleting a drive or charge offers
  one.
- A restore replaces the schemas and loads the dump in one transaction, so a
  dump that fails halfway leaves the database as it was.
- Vehicle removal deletes the settings row the car points at, and rolls back
  unless exactly one car is gone.
- Destructive actions require a typed confirmation: `RESTORE`, `DELETE <id>`,
  the car's VIN, or `UPGRADE`.
- Free disk space is checked against the database size before every backup.
- Closing a drive or charge is refused if it already has an end date.
- The PostgreSQL upgrade refuses to run until the image tag of the database
  service has been changed, and refuses a downgrade. It only deletes the named
  volume the running database keeps its data directory on, and only when that
  volume belongs to the compose project and no other container uses it.
- A lock file prevents two instances from running at the same time.

## Install

```bash
curl -fLo ~/teslamate-maintenance.sh https://raw.githubusercontent.com/mews-se/teslamate-maintenance/main/teslamate-maintenance.sh
chmod +x ~/teslamate-maintenance.sh
```

## Usage

```bash
./teslamate-maintenance.sh          # interactive menu
./teslamate-maintenance.sh backup   # unattended backup, for cron
./teslamate-maintenance.sh status   # stack and database overview
```

Backups are written to `~/teslamate-backups` as `teslamate-YYYYMMDD-HHMMSS.bck`
(with `-1`, `-2` added when two land in the same second). Copy them off the
host: a backup on the same machine does not survive a host failure.

The script creates the backup directory and the dumps readable by your user
only. Backups made by earlier versions keep their old mode; tighten them once:

```bash
chmod 700 ~/teslamate-backups && chmod 600 ~/teslamate-backups/*.bck
```

## Configuration

Everything is optional and set via environment variables:

| Variable      | Default                          | Purpose                          |
| ------------- | -------------------------------- | -------------------------------- |
| `TM_DIR`      | `$PWD`, then `~/teslamate`       | compose project directory        |
| `BACKUP_DIR`  | `~/teslamate-backups`            | where backups are written        |
| `TM_WEB_PORT` | `4000`                           | host port of the TeslaMate web UI |

The database name and user come from the teslamate container's
`DATABASE_NAME` and `DATABASE_USER`, then from the database container's
`POSTGRES_DB` and `POSTGRES_USER`, then from `TM_DB_NAME` and `TM_DB_USER` in
the project's `.env`, falling back to `teslamate`. The script refuses to run
when TeslaMate's `DATABASE_HOST` points anywhere but the project's database
service.

## Requirements

- Docker Compose v2 (`docker compose`, not `docker-compose`)
- A compose file with a `teslamate` service and a `database` (or `db`) service
- Run as a user that can talk to the Docker daemon
- `flock`, `numfmt` and GNU `df`; `curl` is optional and only used for the web
  UI check

Moving to postgres 18 also needs the volume mounted at `/var/lib/postgresql`
instead of `/var/lib/postgresql/data`. Before anything is deleted the script
pulls the new image and checks that its data directory lands on the database
volume as the compose file mounts it; it does not edit the compose file.

## License

[MIT](LICENSE)

## Disclaimer

This project is an unofficial community tool and is not affiliated with, endorsed by, or
supported by the official TeslaMate project.
