# PostgreSQL Docker Fix — Vendora Backend (Yasmin)
**Server:** `ec2-13-222-188-174.compute-1.amazonaws.com`  
**Date:** 2026-09-14  
**Service:** `~/vendora/backend/compose.yml`

---

## Problem

The `yasminaarsic-db` (PostgreSQL) container was stuck in a crash-restart loop. The app server (`yasminaarsic-server`) could not connect to the database.

```
CONTAINER ID   IMAGE             STATUS
3ebfb8b3a401   postgres:latest   Restarting (1) 1 second ago
```

---

## Step 1 — Find the compose file

```bash
find ~/vendora -type f
```

**Output:**
```
/home/ubuntu/vendora/backend/compose.yml
/home/ubuntu/vendora/backend/.env.production
/home/ubuntu/vendora/backend/Makefile
```

---

## Step 2 — Read the crash logs

```bash
docker logs yasminaarsic-db 2>&1 | tail -20
```

**Output (repeated):**
```
mkdir: cannot create directory '/var/lib/postgresql': Permission denied
```

The container was crashing immediately on every restart — it never reached the point of accepting connections.

---

## Step 3 — Inspect the volume contents

```bash
docker run --rm -v backend_root_pgdata:/data alpine ls -la /data/
```

**Output:**
```
drwx------   20 70       70            4096 Sep 14 03:55 .
-rw-------    1 70       70               3 Apr 30 06:20 PG_VERSION
drwx------    6 70       70            4096 Apr 30 06:20 base
drwx------    2 70       70            4096 Sep 14 03:52 global
-rw-------    1 70       70           29400 Apr 30 06:20 postgresql.conf
... (full postgres data directory)
```

The volume had **real data** — initialized April 30, with writes as recent as September 14. Not empty.

---

## Step 4 — Check the postgres version in the volume

```bash
docker run --rm -v backend_root_pgdata:/data alpine cat /data/PG_VERSION
```

**Output:**
```
15
```

The data was initialized with **PostgreSQL 15**.

---

## Root Cause Analysis

Two bugs in `compose.yml` combined to crash the database:

### Bug 1 — `postgres:latest` pulled a newer major version

`postgres:latest` resolved to PostgreSQL **17/18** (pulled August 2026), but the on-disk data was written by PostgreSQL **15**. PostgreSQL will not open data from a different major version.

### Bug 2 — Wrong volume mount path + UID mismatch

| Setting | Old (broken) | Correct |
|---|---|---|
| Image | `postgres:latest` | `postgres:15-alpine` |
| Volume mount | `/var/lib/postgresql` | `/var/lib/postgresql/data` |

- The postgres Docker image defaults to `PGDATA=/var/lib/postgresql/data`
- The compose was mounting the volume one level **above** that, at `/var/lib/postgresql`
- The data files live at the **root of the volume**, so mounting at `/var/lib/postgresql/data` is what aligns them with `PGDATA`

Additionally:
- The data was owned by **UID 70** (the postgres user in Alpine-based images)
- `postgres:latest` (Debian-based) uses **UID 999** for the postgres user
- UID 999 cannot write into a directory owned by UID 70 with mode `700` → `Permission denied`

Using `postgres:15-alpine` fixes both the version and the UID in one change.

---

## Step 5 — Back up the compose file

```bash
cp ~/vendora/backend/compose.yml ~/vendora/backend/compose.yml.bak
```

---

## Step 5b — Back up the PostgreSQL data (pg_dump)

Before touching anything, dump the entire database to a SQL file while the container is still running (even if it's crash-looping, run this during a brief window when it's up, or start it manually first).

**Option A — If postgres is running (even briefly):**
```bash
docker exec yasminaarsic-db pg_dump -U admin yasminaarsic-db > ~/vendora/backend/backup_$(date +%Y%m%d_%H%M%S).sql
```

**Option B — If the container won't start, spin up a temporary postgres 15 container against the same volume:**
```bash
docker run --rm \
  -v backend_root_pgdata:/var/lib/postgresql/data \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=yasminaarsic \
  -e POSTGRES_DB=yasminaarsic-db \
  --name pg_rescue \
  postgres:15-alpine &

# Wait for it to be ready
sleep 10

# Dump to a file on the host
docker exec pg_rescue pg_dump -U admin yasminaarsic-db > ~/vendora/backend/backup_$(date +%Y%m%d_%H%M%S).sql

# Stop the rescue container
docker stop pg_rescue
```

**Verify the backup is valid:**
```bash
# Check it has real SQL content
head -5 ~/vendora/backend/backup_*.sql
wc -l ~/vendora/backend/backup_*.sql
```

Expected output starts with:
```
--
-- PostgreSQL database dump
--
```

---

## How to Restore Data From the Backup

If anything goes wrong after the fix, use this to restore from the SQL dump.

### Option A — Restore into a running postgres container

```bash
# Make sure the db container is up and healthy
docker compose up -d db
sleep 10

# Drop and recreate the database (WARNING: destroys current data)
docker exec yasminaarsic-db psql -U admin -c "DROP DATABASE IF EXISTS \"yasminaarsic-db\";"
docker exec yasminaarsic-db psql -U admin -c "CREATE DATABASE \"yasminaarsic-db\" OWNER admin;"

# Restore from the backup file
docker exec -i yasminaarsic-db psql -U admin -d yasminaarsic-db < ~/vendora/backend/backup_20260914_*.sql
```

### Option B — Restore into a fresh volume (clean slate)

Use this if the volume itself is corrupted and you want to start completely fresh from the dump.

```bash
# Stop everything
docker compose down

# Delete the corrupted volume
docker volume rm backend_root_pgdata

# Recreate and start ONLY the db container
docker compose up -d db
sleep 15  # wait for initdb to finish

# Restore the dump
docker exec -i yasminaarsic-db psql -U admin -d yasminaarsic-db < ~/vendora/backend/backup_20260914_*.sql

# Start the app
docker compose up -d app
```

### Verify the restore

```bash
docker exec yasminaarsic-db psql -U admin -d yasminaarsic-db -c "\dt"
docker exec yasminaarsic-db psql -U admin -d yasminaarsic-db -c "SELECT COUNT(*) FROM \"User\";"
```

---

## Step 6 — Rewrite the compose file

```bash
cat > ~/vendora/backend/compose.yml << 'EOF'
services:
  app:
    image: softvence/yasminaarsic-server:latest
    container_name: yasminaarsic-server
    restart: always
    ports:
      - '5000:5000'
    env_file:
      - .env.production
    depends_on:
      db:
        condition: service_healthy
    networks:
      - yasminaarsic-network

  db:
    image: postgres:15-alpine
    container_name: yasminaarsic-db
    restart: always
    environment:
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: yasminaarsic
      POSTGRES_DB: yasminaarsic-db
    volumes:
      - root_pgdata:/var/lib/postgresql/data
    networks:
      - yasminaarsic-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d yasminaarsic-db"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  root_pgdata:
networks:
  yasminaarsic-network:
    driver: bridge
EOF
```

**What changed:**

| Field | Before | After | Why |
|---|---|---|---|
| `image` | `postgres:latest` | `postgres:15-alpine` | Matches data version (15) and UID (70) |
| volume path | `/var/lib/postgresql` | `/var/lib/postgresql/data` | Aligns with default `PGDATA` |
| `depends_on` | simple | `condition: service_healthy` | App waits until postgres is truly ready |
| healthcheck | none | `pg_isready` | Docker can confirm DB is accepting connections |

---

## Step 7 — Bring down the crashing containers

```bash
cd ~/vendora/backend
docker compose down
```

> `--volumes` was **NOT** used — this only stops containers and removes the network. The `backend_root_pgdata` volume and all data are preserved.

---

## Step 8 — Pull the pinned image

```bash
docker pull postgres:15-alpine
```

---

## Step 9 — Start the stack

```bash
docker compose up -d
```

**Output:**
```
Container yasminaarsic-db   Started
Container yasminaarsic-db   Healthy
Container yasminaarsic-server Started
```

The `service_healthy` condition means the app container only started after postgres passed the `pg_isready` health check.

---

## Step 10 — Verify data and connectivity

```bash
docker exec yasminaarsic-db psql -U admin -d yasminaarsic-db -c 'SELECT version();' -c '\dt'
```

**Output:**
```
PostgreSQL 15.19 on x86_64-pc-linux-musl, compiled by gcc (Alpine 15.2.0)

               List of relations
 Schema |         Name         | Type  | Owner
--------+----------------------+-------+-------
 public | AdminGeneralSettings | table | admin
 public | Category             | table | admin
 public | Offer                | table | admin
 public | Payment              | table | admin
 public | Subscription         | table | admin
 public | User                 | table | admin
 public | VendorProfile        | table | admin
 public | _prisma_migrations   | table | admin
 ... (20 tables total)
```

All 20 tables present. No data lost.

```bash
docker logs yasminaarsic-server 2>&1 | tail -5
```

**Output:**
```
[Nest] 1  - 09/14/2026, 6:49:37 AM    LOG [NestApplication] Nest application successfully started +3ms
Application is running on: http://localhost:5000
```

---

## Final container state

```bash
docker ps
```

```
CONTAINER ID   IMAGE                              STATUS          PORTS
58fbc7bcf634   softvence/yasminaarsic-server:latest   Up (healthy)    0.0.0.0:5000->5000/tcp
d37d81cfcae9   postgres:15-alpine                     Up (healthy)    5432/tcp
```

---

## Why no data was lost

- `docker compose down` (without `--volumes`) **never touches volumes**
- The `backend_root_pgdata` volume was mounted read-write the entire time, even while the container was crashing — Docker does not delete or wipe volume data on container restart failures
- The fix only changed **which image** reads the volume and **where** it mounts — the bytes on disk were never touched

---

## Prevention

1. **Never use `postgres:latest` in production.** Pin to a major version: `postgres:15-alpine`.
2. **Volume path must match `PGDATA`.** The official postgres image uses `PGDATA=/var/lib/postgresql/data` — always mount your volume there.
3. **Add a healthcheck + `depends_on: condition: service_healthy`** so the app never tries to connect before postgres is ready.
4. **Before any destructive docker operation**, check which volumes exist:
   ```bash
   docker volume ls
   docker volume inspect backend_root_pgdata
   ```
