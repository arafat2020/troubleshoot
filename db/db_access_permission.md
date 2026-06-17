# Prisma P1010 Error — Root Cause & Fix

## What Was the Error?

```
Error: P1010: User was denied access on the database `172.18.0.4`
```

Prisma couldn't connect to the database. The weird part was `172.18.0.4` showing up as the "database name" — that's actually the **IP address of the app container itself**, not a database name. That was the first clue something was blocking the connection before Prisma could even negotiate properly.

---

## What We Ruled Out

| Thing Checked | Status |
|---|---|
| `DATABASE_URL` environment variable | ✅ Correct |
| Prisma `schema.prisma` datasource | ✅ Correct (`env("DATABASE_URL")`) |
| `.env` / `prisma/.env` files | ✅ Not present (no override) |
| Hidden characters in the URL | ✅ Clean (verified with `xxd`) |
| Docker networking (`db` hostname) | ✅ Resolves correctly to `172.18.0.2` |
| Both containers on same network | ✅ Both on `root_default` |
| Database `lachlanreid_mydatabase` exists | ✅ Owned by `admin` |
| `admin` user permissions | ✅ Superuser |
| Direct `psql` connection from db container | ✅ Works fine |

Everything looked fine — which pointed to something at the **PostgreSQL authentication layer**.

---

## Root Cause

Inside `pg_hba.conf` (PostgreSQL's client authentication config file), the **first two lines** were:

```
host all admin 0.0.0.0/0 reject
host all admin ::/0 reject
```

### Why this was the problem

PostgreSQL reads `pg_hba.conf` **top to bottom** and applies the **first matching rule**. These two lines matched any TCP connection from any IP for the `admin` user — and **rejected it immediately**.

So when Prisma (running in the app container at `172.18.0.4`) tried to connect, Postgres saw:
- Connection type: `host` (TCP) ✅ matches
- User: `admin` ✅ matches
- Address: `172.18.0.4` — falls inside `0.0.0.0/0` ✅ matches
- Action: **reject**

The connection was killed before any password or database check could happen. This is why `psql` worked fine *from inside the db container* (it uses a Unix socket, which matched the `local trust` rule instead) but Prisma always failed.

---

## The Fix

Remove the two reject rules from `pg_hba.conf`:

```sh
docker exec -it lachlanreid_db sed -i '/host all admin 0.0.0.0\/0 reject/d' /var/lib/postgresql/data/pgdata/pg_hba.conf
docker exec -it lachlanreid_db sed -i '/host all admin ::\/0 reject/d' /var/lib/postgresql/data/pgdata/pg_hba.conf
```

Reload PostgreSQL config (no restart needed):

```sh
docker exec -it lachlanreid_db psql -U admin -d postgres -c "SELECT pg_reload_conf();"
```

Then run migrations:

```sh
docker exec -it <app_container_id> sh -c "npx prisma migrate deploy"
```

---

## Key Takeaway

> `pg_hba.conf` is evaluated top-to-bottom. A `reject` rule near the top silently blocks connections before any other rule (like `scram-sha-256` or `trust`) gets a chance to run. Always check this file first when Prisma throws `P1010`.