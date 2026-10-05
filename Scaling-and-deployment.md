# Scaling and deployment

How the pieces fit together, what happens when many applications log this way, and
how to deploy it. Written against version 0.2.0.

## How the pieces fit together

```
 app A process --SQLiteHandler--> logs/app-a.db --+
 app B process --SQLiteHandler--> logs/app-b.db --+--> sqlite-rss-logger (one service) --> GET /rss
 app C process --SQLiteHandler--> logs/app-c.db --+          reads the directory, read-only
```

- Each application writes straight to its own database file through `SQLiteHandler`,
  inside its own process. The applications never contact the service.
- One service instance reads one log directory. It scans the directory for `*.db`
  files on every request, so a new application appears in the feed without a restart.
  The filename (without `.db`) is the application name.
- The service never writes to the databases. The only link between the applications
  and the service is the shared directory.
- All applications in the directory share one merged feed at `/rss`, newest first.
  `?app=` narrows it to one or more applications and `?level=` sets a minimum level.

To run several feeds, run several service instances, each with its own `--log-dir`,
`--port` and `--title` (and, if wanted, `--token`). For example, one instance for a
production directory and one for staging.

## What happens with 20 applications

Short answer: it works well. Writing and reading both stay fast. The things to plan
for are the shared item limit and database growth.

### Measured cost

Setup: 20 databases with 100,000 records each (2 million records, 350 MB in total),
98% INFO, 1.9% WARNING and 0.1% ERROR, on an Apple silicon development Mac. The
timing covers reading the databases and rendering the feed, as the median of 5 runs.
Treat the figures as an order of magnitude, not a guarantee; your disk and data will
differ.

| Request | Time |
|---|---|
| Default feed, 50 items | 12 ms |
| Maximum feed, 500 items | 37 ms |
| `level=warning`, 50 items | 33 ms |
| `level=error`, 50 items | 234 ms |
| One application only (`app=...`), 50 items | 1 ms |

### Writing

- There is no contention between applications, because each has its own file. Twenty
  applications make about 60 files (each database plus its `-wal` and `-shm` files).
- Every log record is committed immediately. A slow disk slows only the application
  whose log call is waiting for the commit.

### Reading

- Every request scans the directory, opens each database read-only, queries it and
  merges the results. Nothing is cached. Feed readers normally poll every 15 to 60
  minutes, so this is cheap.
- A rare level is the slow case. The database index covers the timestamp, not the
  level, so SQLite walks backwards through each table until it finds enough matches.
  The `level=error` request above is slower for this reason, and its time grows with
  table size.

### Things to plan for

1. **One shared item limit.** The feed holds the latest N items across all
   applications (50 by default, at most `--max-items`). One chatty application can push
   every other application's records out between polls, including a rare warning from a
   quiet one. Use `level=warning` (or higher) for the feed you actually watch, raise
   the limit, or use `?app=` to follow one application.
2. **No retention.** Databases grow without limit and nothing deletes old records.
   Plan to rotate or prune them yourself. At about 100,000 records per application the
   20 databases above already take 350 MB.
3. **One token, one feed.** The optional token protects the whole feed. Anyone who can
   read it can read the logs of every application in that directory. To separate
   audiences, run separate instances on separate directories.
4. **Same machine only.** The applications and the service must share a local disk.
   SQLite's WAL mode does not work over network filesystems, so applications on other
   hosts would need a different approach.
5. **A broken database repeats its warning.** A corrupt or locked database is skipped
   and a warning is written to the service log on every request, so one bad file makes
   the log noisy until it is fixed or removed.

## Deployment notes

- Give each application a unique name; two applications with the same name write to the
  same database. Several processes of one application can share it safely, but each
  process needs its own `SQLiteHandler`.
- Keep the log directory for the service free of unrelated `.db` files; every `*.db`
  file in it is treated as an application.
- The service has no HTTPS. Keep it on a trusted network or put a reverse proxy in front
  of it. Log messages can contain sensitive data.
- Item GUIDs are `<application>-<id>-<creation time in base 36>`, so deleting and
  recreating a database does not reuse GUIDs that feed readers already know.

## Not available yet

- Per-application feed URLs (`/rss/<application>`). The `?app=` filter covers this today.
- Log retention or rotation.
- An index on the level, which would speed up rare-level requests on large databases.

See [docs/TODO.md](https://github.com/87zero/sqlite-rss-logger/blob/main/docs/TODO.md) for the current list.
