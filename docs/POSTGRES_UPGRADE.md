# Upgrading production Postgres from 18 to 19

`docker-compose.production.yml` now pins `postgres:19.0-alpine`. A Postgres major version can't read the data
directory of the previous one, so pulling the new compose file onto a running deployment does **not** carry your
data over. This guide moves it with a dump and restore.

## Why nothing is lost, but nothing is there

The `postgres` volume is mounted at `/var/lib/postgresql`, and the official image keeps data in a subfolder per major
version (`18/docker`, `19/docker`). A 19 container leaves `18/docker` alone and initializes a fresh, **empty**
`19/docker` beside it. The app would start against an empty database. Your old data stays in the volume until you
remove it, which is also your rollback.

Plan for downtime from the dump until the restore finishes; the app can't write meanwhile.

All commands run next to `docker-compose.production.yml`, with your `.env` loaded for `$POSTGRES_USERNAME` and
`$POSTGRES_DATABASE_PRODUCTION`.

```bash
set -a; . ./.env; set +a
alias dc='docker compose -f docker-compose.production.yml'
```

## 1. Back up (still on Postgres 18)

Do this **before** updating to a compose file that names Postgres 19. Stop the writers, then dump everything:

```bash
dc stop web sidekiq
dc exec -T postgres pg_dumpall -U "$POSTGRES_USERNAME" > pg18-backup.sql
```

Check the dump is complete: it should end with `PostgreSQL database cluster dump complete`, and be more than a few KB.

```bash
tail -n 3 pg18-backup.sql
ls -lh pg18-backup.sql
```

For a second copy that doesn't depend on SQL at all, archive the volume (the volume is named after the compose
project, `comfier-ui_postgres`; confirm with `docker volume ls`):

```bash
dc stop postgres
docker run --rm -v comfier-ui_postgres:/v -v "$PWD":/b alpine tar czf /b/pg18-volume.tgz -C /v .
```

Keep both files somewhere that isn't this host.

## 2. Switch to Postgres 19

```bash
dc down
git pull   # or otherwise get the compose file that pins postgres:19.0-alpine
dc pull postgres
dc up -d postgres
dc ps       # wait until postgres is healthy
```

The new server starts empty, with the role and database that `POSTGRES_USER` and `POSTGRES_DB` create.

## 3. Restore

```bash
dc exec -T postgres psql -U "$POSTGRES_USERNAME" -d postgres < pg18-backup.sql
```

Expect "already exists" errors for the role and the production database: the entrypoint created them already, and
the rest of the dump still loads. Any other error is worth reading before you go on.

## 4. Verify, then start the app

```bash
dc exec postgres psql -U "$POSTGRES_USERNAME" -d "$POSTGRES_DATABASE_PRODUCTION" -c 'select count(*) from users;' -c 'select count(*) from generations;'
dc up -d
dc --profile tools run --rm migrate   # no-op unless a migration is pending
```

Compare those counts with the old deployment, then open the app and check a few results.

## Rollback

Until you remove the old data, rolling back is just the old image:

```bash
dc down
# set the image back to postgres:18.7-alpine in docker-compose.production.yml
dc up -d
```

The `18/docker` directory is still in the volume, with every write up to the moment you stopped the app. Anything
written on 19 after the switch is not in it. If the volume itself is damaged, create a fresh one and unpack
`pg18-volume.tgz` into it with the same `docker run ... tar xzf` pattern.

## If you already started Postgres 19

The app is running against an empty database and your data is still in `18/docker`. Stop `web` and `sidekiq`, point
the compose file back at `postgres:18.7-alpine`, start only `postgres`, take the backup in step 1, and carry on from
step 2.

## Cleaning up

Once the app has run on 19 for a while and you have a backup you've tested, the old `18/docker` directory can go.
Stop the stack, then in a throwaway container list it and remove it (`ls /v/18`, then delete that one folder). Don't
remove the volume itself, since `19/docker` lives in it.

Development and test don't need any of this: their databases are disposable. Delete the dev volume
(`docker compose -f docker-compose.dev.yml down -v`) or re-create it with `bin/rails db:setup`.
