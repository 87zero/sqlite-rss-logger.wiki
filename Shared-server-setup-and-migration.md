# Shared server setup and migration

How to run sqlite-rss-logger as a service that belongs to the server, not to the first
project that used it, so every project on the machine can log to it. Also covers moving
over if a project started on its own and you only later realised it should be shared.
Written against version 0.2.0.

## Why set it up independently

By default the handler writes to `logs/` relative to the application, and the service
reads whatever directory you start it with. If the first project simply starts the
service from its own folder, the log databases, the service and the feed URL all end up
tied to that one project. When a second project wants to use it, someone has to share a
folder they do not own, and removing or moving the first project breaks everyone.

Instead, give the server one log directory, one service and one feed that no project owns:

```mermaid
flowchart LR
    subgraph projects["Projects (separate processes and users)"]
        P1["shop-web"]
        P2["billing-worker"]
        P3["reports-cron"]
    end
    subgraph server["The server"]
        subgraph store["Shared log directory"]
            D1[("shop-web.db")]
            D2[("billing-worker.db")]
            D3[("reports-cron.db")]
        end
        SVC["sqlite-rss-logger<br/>system service<br/>127.0.0.1:8000"]
        PRX["Reverse proxy<br/>HTTPS"]
        PRUNE["prune_logs.py<br/>daily timer"]
    end
    READERS["Feed readers"]
    P1 --> D1
    P2 --> D2
    P3 --> D3
    D1 -.-> SVC
    D2 -.-> SVC
    D3 -.-> SVC
    PRUNE --> store
    SVC --> PRX --> READERS
```

The applications and the service are connected only by the shared directory. See
[Architecture](Architecture) for how the pieces work.

## Decisions to make first

| Decision | Suggestion |
|---|---|
| Log directory | A path owned by the server, such as `/var/lib/sqlite-rss-logger/logs`, not inside any project |
| Which OS users | Either one user for the service and all applications (simplest), or a shared group (see [Permissions](#permissions-the-part-that-bites)) |
| Application names | Unique across all projects. Prefix with the project, for example `shop-web`. Two applications with the same name write to the same database |
| Access | Keep the service on `127.0.0.1` and put a reverse proxy with HTTPS in front of it. Set a token |
| Retention | Run [the prune script](Log-retention-and-pruning) daily from the start |
| Same machine | The applications and the service must share a local disk. SQLite's WAL mode does not work over network filesystems |

## Step by step (Linux with systemd)

The commands use `/var/lib/sqlite-rss-logger/logs` and a user and group called `rsslog`.
Change them to suit your site. If your applications and the service will all run as one
user, skip the group parts.

### 1. Create the user and the directory

```
sudo groupadd --system rsslog
sudo useradd --system --gid rsslog --home-dir /var/lib/sqlite-rss-logger --shell /usr/sbin/nologin rsslog
sudo install -d -o rsslog -g rsslog -m 2775 /var/lib/sqlite-rss-logger/logs
```

The `2` in `2775` is the setgid bit: new files in the directory inherit the group, so
every database belongs to `rsslog`. Add each application's user to the group:

```
sudo usermod -aG rsslog shop-web-user
```

### 2. Install the service for the whole machine

Pin a release tag so upgrades are deliberate. This puts the command in `/usr/local/bin`
and the tool's files in `/opt`, instead of in the home folder of whoever ran the install:

```
sudo env UV_TOOL_DIR=/opt/uv-tools UV_TOOL_BIN_DIR=/usr/local/bin UV_PYTHON_INSTALL_DIR=/opt/uv-python \
  uv tool install "git+https://github.com/87zero/sqlite-rss-logger@v0.2.0"
sqlite-rss-logger --version
```

`UV_PYTHON_INSTALL_DIR` matters when uv has to download Python (the package needs 3.11 or
newer). Without it, the tool's interpreter would live under root's home folder, which the
`rsslog` user cannot read, and the service would fail to start. If the machine already
has Python 3.11 or newer, you can add `--python /usr/bin/python3` instead.

To upgrade later, run the same command with the new tag and `--force`.

### 3. Configure it

The service reads its settings from environment variables, so a root-owned file keeps the
token off the command line (where `ps` would show it). Create
`/etc/sqlite-rss-logger.env`:

```
SQLITE_RSS_LOGGER_LOG_DIR=/var/lib/sqlite-rss-logger/logs
SQLITE_RSS_LOGGER_HOST=127.0.0.1
SQLITE_RSS_LOGGER_PORT=8000
SQLITE_RSS_LOGGER_TITLE=Team logs
SQLITE_RSS_LOGGER_DESCRIPTION=Latest log records from all our applications
SQLITE_RSS_LOGGER_TOKEN=put-a-long-random-value-here
```

Make it readable by the service only, and generate a token with
`python3 -c "import secrets; print(secrets.token_urlsafe(32))"`:

```
sudo chown root:rsslog /etc/sqlite-rss-logger.env
sudo chmod 640 /etc/sqlite-rss-logger.env
```

All the options are listed on the [README](https://github.com/87zero/sqlite-rss-logger#the-feed-service).

### 4. Run it as a service

`/etc/systemd/system/sqlite-rss-logger.service`:

```
[Unit]
Description=sqlite-rss-logger feed service
After=network.target

[Service]
User=rsslog
Group=rsslog
UMask=0002
EnvironmentFile=/etc/sqlite-rss-logger.env
ExecStart=/usr/local/bin/sqlite-rss-logger
Restart=on-failure
ProtectSystem=strict
ReadWritePaths=/var/lib/sqlite-rss-logger
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now sqlite-rss-logger
sudo systemctl status sqlite-rss-logger
```

Note `ReadWritePaths`: although the service only reads the databases, it needs write
access to the directory (see below). On macOS, run the same command from a launchd
agent with the same environment variables (there is a launchd example on the
[Log retention and pruning](Log-retention-and-pruning) page).

### 5. Put a reverse proxy in front

The service has no HTTPS of its own. An nginx example (adjust names and certificates):

```
server {
    listen 443 ssl;
    server_name logs.example.com;
    # ssl_certificate and ssl_certificate_key here

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

`Host` and `X-Forwarded-Proto` matter: the feed contains links back to itself, and
without these headers they would say `http://127.0.0.1:8000/...` instead of your public
address. With them, a request through the proxy produced `https://logs.example.com/rss`
in the channel link, the self link and every item link. The proxy must run on the same
machine as the service for these headers to be trusted.

Feed readers cannot usually send an `Authorization` header, so subscribers put the token
in the URL (`https://logs.example.com/rss?token=...`). That puts the token in your
proxy's access log; either turn the access log off for this site or treat those logs as
sensitive. Item links never contain the token.

### 6. Point each project at the shared directory

Do not hard-code the directory in every project. Read it from the environment:

```python
import logging
import os

from sqlite_rss_logger import SQLiteHandler

handler = SQLiteHandler(
    "shop-web",  # unique across all projects
    log_dir=os.environ.get("SQLITE_RSS_LOGGER_LOG_DIR", "logs"),
)
logging.getLogger().addHandler(handler)
```

Set `SQLITE_RSS_LOGGER_LOG_DIR=/var/lib/sqlite-rss-logger/logs` in each project's
environment, and run the applications with `umask 002` (in a systemd unit,
`UMask=0002`). Install the library in a project with
`uv add git+https://github.com/87zero/sqlite-rss-logger@v0.2.0`.

### 7. Check that it works

```
ls -l /var/lib/sqlite-rss-logger/logs
curl -s -o /dev/null -w "%{http_code}\n" https://logs.example.com/rss                  # 401: token required
curl -s "https://logs.example.com/rss?token=YOUR_TOKEN&level=error" | head -20
sudo journalctl -u sqlite-rss-logger -n 20
```

Also set up the [daily prune job](Log-retention-and-pruning) now, before the databases grow.

## Permissions: the part that bites

Two facts about SQLite shape the setup:

1. **The service needs write access to the log directory, even though it never changes
   the data.** In WAL mode, a database that no application currently has open has no
   `-shm` file, and a reader must create one. If the service cannot write to the
   directory, every database without a connected application is skipped. It shows up in
   the service log as `Skipping web.db: attempt to write a readonly database`, and the
   feed silently lacks that application's records until the application runs again.
   This was reproduced with a read-only directory: an idle database returned no entries,
   while the same database with a writer connected worked.
2. **SQLite creates the `-wal` and `-shm` files with the same permissions as the
   database file.** If the service creates one of them first, an application running as a
   different user can only open it if the file is group-writable. That is why the setup
   above uses a shared group, the setgid directory (`2775`) and `umask 002` for both the
   service and the applications.

If the service and all applications run as the same user, none of this applies and a
plain `0755` directory is fine.

This page was tested on one machine with one OS user: the install into custom
directories, configuration by environment variables, the token, the proxy headers, and
the read-only directory failure. The multi-user group setup follows SQLite's documented
file permission behaviour but was not exercised with several real users, so confirm it
on your system.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| An application's records are missing from the feed, but its database exists | The service cannot write to the log directory (see above). Check the service log for `Skipping ...` |
| An application fails to log after the service started (errors reported by the logging system on stderr) | A `-wal` or `-shm` file was created by another user without group write access. Fix the group and the `umask`, and `chmod g+w` the files |
| 401 Unauthorized | A token is configured and the request has none or the wrong one. Use `?token=...` or `Authorization: Bearer ...` |
| Links in the feed say `127.0.0.1` | The proxy does not pass `Host` and `X-Forwarded-Proto` |
| New application does not appear | The file must end in `.db` and be in the configured directory. The service scans on every request, so no restart is needed |
| Two projects see each other's records | They used the same application name. Rename one |
| Log records from another host never arrive | Not supported. The directory must be on a local disk shared only by processes on that machine |

## Migrating when a project started on its own

Suppose project A started using sqlite-rss-logger first, with a `logs/` folder inside the
project and its own service on its own port, and now other projects want it too. The
databases can be moved to the shared directory without losing records, and without
readers seeing the same items twice.

### Why this works without duplicates

A feed item's GUID is built from the application name, the record id and the record's
creation time. A copy of the database made with `VACUUM INTO` keeps all three, so the
copied records have exactly the same GUIDs and subscribers' readers do not show them
again. This was checked by rendering the feed from the old and the new directory and
comparing the GUIDs.

The things that do change GUIDs are renaming an application, and upgrading from version
0.1.0 (whose GUIDs lacked the creation time). In those cases readers show the affected
items as new once.

### Before you start

1. List every place that has log databases: `ls */logs/*.db` across the projects.
2. List how each existing service is started (directory, port, title, token) and what
   feed URL readers use.
3. Check for name clashes. Two projects that both call an application `web` need a
   rename. Pick the unique names now (`projecta-web`, `projectb-web`).

### Steps

1. **Set up the shared server** using the steps above, but do not point the applications
   at it yet.
2. **Copy each database** into the shared directory with `VACUUM INTO`. It reads the
   source in a consistent snapshot, so it is safe while the application is running, and
   the source is not changed. Run it as a user who can read the source and write the
   target:

   ```
   for db in /srv/project-a/logs/*.db; do
     name=$(basename "$db")
     sqlite3 "$db" "VACUUM INTO '/var/lib/sqlite-rss-logger/logs/$name'"
   done
   sudo chown rsslog:rsslog /var/lib/sqlite-rss-logger/logs/*.db
   sudo chmod 664 /var/lib/sqlite-rss-logger/logs/*.db
   ```

   `VACUUM INTO` refuses to overwrite an existing file, which protects you from clobbering
   a database. To copy under a new name, change the target name; the application must
   then use the same new name in its `SQLiteHandler` (readers will show those items
   once more, because the GUID includes the name). The copy needs `sqlite3` 3.27 or
   newer.
3. **Switch the application** to the shared directory (set
   `SQLITE_RSS_LOGGER_LOG_DIR`) and restart it. The handler opens the copied database
   and carries on from the same record ids.
4. **Merge the gap.** Records the application wrote to the old database between the copy
   and the restart are not in the new one. If you can stop the application before step
   2, there is no gap and you can skip this. Otherwise, right after step 2 and before
   step 3, note the newest timestamp in the copy, then (after step 3) insert everything
   newer from the old database:

   ```
   # right after step 2, before step 3:
   cutoff=$(sqlite3 /var/lib/sqlite-rss-logger/logs/web.db "SELECT MAX(created) FROM logs")
   # after step 3, once the application no longer writes to the old database:
   sqlite3 /var/lib/sqlite-rss-logger/logs/web.db "
     ATTACH '/srv/project-a/logs/web.db' AS old;
     INSERT INTO logs (created, level, levelno, logger, message, traceback)
     SELECT created, level, levelno, logger, message, traceback
     FROM old.logs WHERE created > '$cutoff' ORDER BY created;"
   ```

   The merged records get new ids, so readers that had already seen them in the old feed
   may show those few items once more.
5. **Retire the old service.** Stop the per-project service. If readers subscribe to
   its address, either keep that address working (point your proxy or DNS at the new
   service) or give subscribers the new URL. Carry over its title and token into
   `/etc/sqlite-rss-logger.env`.
6. **Verify, then clean up.** Compare record counts, for example
   `sqlite3 FILE "SELECT COUNT(*) FROM logs"` on the old and new database (the new one
   will be higher by the records logged since), and check the feed. Keep the old
   databases for a week before deleting them. Because the copy never changed them, you
   can switch an application back by pointing it at the old directory.

This procedure was tested end to end with one application: online copy, identical GUIDs
for the copied records, switch, and gap merge, which gave the expected set of records in
the right order.

### Tips

- Do one project at a time. The shared server can run alongside the old per-project
  service while you move applications over.
- Do the migration at a quiet time, and stop the application if it is easy to do so; it
  removes the gap problem entirely.
- Move the retention job at the same time. The old project may have its own prune
  script pointing at the old directory.
- If projects used a different version of the library, upgrade them all to the same
  release at the same time as moving them, so GUIDs only change once.

See also: [Architecture](Architecture), [Log retention and pruning](Log-retention-and-pruning)
and [Scaling and deployment](Scaling-and-deployment).
