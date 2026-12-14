# Blank Cut MySQL

A MySQL 8.4 database for an app that needs MySQL rather than Postgres. Each
database belongs to one app; nothing else runs on it.

```bash
blankcut database add --app my-app --engine mysql   # create it
blankcut database status --app my-app               # wait for "available"
blankcut promote --app my-app                       # deploy, so the app receives its settings
```

The Blank Cut team sets these databases up for now. If `database add` says you
can't, ask us and we'll create it for you.

| Option | Effect |
|---|---|
| `--size starter` | 1 GB of memory. |
| `--size standard` | 2 GB of memory. The default. |
| `--public` | Reachable from the internet as well as from the app, for tools such as MySQL Workbench. Without it, only the app can reach it. |
| `--database <name>` | The database's name, when it should not be the app's: a database moved from elsewhere keeps its own, which its views and your tools may name. Lowercase letters, digits and `_`, starting with a letter. Needs CLI v0.34.0 or later. |

---

## Two waits, in order

1. **Creating the database takes about 15 minutes.** `blankcut database status`
   says `being created` until it's done and `available` after.
2. **Then deploy.** The running app receives the database settings only on its
   next `blankcut promote`.

## What the app receives

Once the database is available, its settings are in the app's secrets:

| Key | Value |
|---|---|
| `DATABASE_URL` | `mysql://app:…@my-app.mysql.blankcut.app:3306/my_app` |
| `MYSQL_HOST` | `my-app.mysql.blankcut.app` |
| `MYSQL_PORT` | `3306` |
| `MYSQL_DATABASE` | The app's database: its name with `-` written as `_`, or the name given with `--database`. |
| `MYSQL_USER` | `app` |
| `MYSQL_PASSWORD` | Generated for the app. Never printed by the CLI. |

**List the keys the app reads in `.env.example`.** A key that isn't listed there
never reaches the running app, like every other secret.

## Connecting

- **Every connection uses TLS.** The server refuses a connection without it, so
  turn SSL on in your driver or connection string: `DATABASE_URL` does not do
  it for you, and many drivers connect without TLS unless told to.
- **Verify the certificate with the CA file,**
  [`blankcut-mysql-ca.pem`](blankcut-mysql-ca.pem). Drivers and tools don't
  trust it until you give it to them.
- **For the full check, connect to the TLS name.** The certificate carries the
  database's TLS name, which `blankcut database status` prints, and not
  `my-app.mysql.blankcut.app`. Connected to the TLS name, use "verify
  identity" (`VERIFY_IDENTITY` in MySQL's own clients, "Require and Verify
  Identity" in MySQL Workbench), which checks the host name as well as the CA.
  Connected to `my-app.mysql.blankcut.app`, only "verify CA" (`VERIFY_CA`)
  passes, and it proves less: that the certificate comes from the CA, not that
  it is your database's.
- **The app's login owns its database.** It has every privilege there, stored
  functions and triggers included, and none anywhere else.
- **From your own tools**, the database must have been created with `--public`.
  `blankcut database status` prints the host, the TLS name, the port, database
  and user; the password is in the app's secrets as `MYSQL_PASSWORD`
  (`blankcut secrets pull` writes it to a local `.env` you can read). With
  MySQL's own client:

    ```bash
    mysql --host <TLS name> --port 3306 --user app --password \
      --ssl-mode=VERIFY_IDENTITY --ssl-ca=blankcut-mysql-ca.pem my_app
    ```

## Running as more than one copy

An app may run several copies at once. Each opens its own connections, and the
database's connection limit is shared by all of them, so size the connection
pool for the most copies the app can run. Schema changes run at startup must
be safe to run from two copies at the same moment: hold a lock while they run
(`GET_LOCK()`, or your migration tool's own), or make them change nothing on a
second run.

## Backups

- **Any point in the last 14 days** can be restored.
- **A daily copy** of the database is kept for 90 days.
- **A final copy** is kept when the database is removed.

Restores are done by the Blank Cut team: ask us, with the time you want to go
back to.

## Storage

A database starts with 20 GB and grows on its own as it fills, up to 100 GB.

## Removing it

The database is removed with the app (`blankcut deprovision`), and a final copy
is kept.
