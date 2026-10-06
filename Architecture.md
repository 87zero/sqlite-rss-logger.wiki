# Architecture

How sqlite-rss-logger is built and why. Written against version 0.2.0; the source is in
[`src/sqlite_rss_logger`](https://github.com/87zero/sqlite-rss-logger/tree/main/src/sqlite_rss_logger)
and the requirements are in
[docs/REQUIREMENTS.md](https://github.com/87zero/sqlite-rss-logger/blob/main/docs/REQUIREMENTS.md).

## The idea

Applications write their logs to SQLite databases, one database per application. A small
web service reads the newest records from all the databases and publishes them as one RSS
feed, so you can follow the health of many applications in an ordinary feed reader.

Two things are deliberately kept apart:

- the **write side** runs inside each application and uses only the Python standard
  library;
- the **read side** is a separate service that never writes. The applications and the
  service share nothing but a directory of database files.

## System overview

```mermaid
flowchart LR
    subgraph apps["Applications (separate processes)"]
        A1["App A<br/>SQLiteHandler"]
        A2["App B<br/>SQLiteHandler"]
        A3["App C<br/>SQLiteHandler"]
    end
    subgraph dir["Log directory (local disk)"]
        D1[("app-a.db")]
        D2[("app-b.db")]
        D3[("app-c.db")]
    end
    subgraph svc["sqlite-rss-logger service (one process)"]
        API["FastAPI app<br/>GET /rss"]
        RD["reader<br/>latest_entries"]
        FD["feed<br/>render_rss + Jinja template"]
        API --> RD
        API --> FD
    end
    A1 -->|"INSERT + COMMIT"| D1
    A2 -->|"INSERT + COMMIT"| D2
    A3 -->|"INSERT + COMMIT"| D3
    D1 -.->|"read-only"| RD
    D2 -.->|"read-only"| RD
    D3 -.->|"read-only"| RD
    FD --> R["Feed readers"]
```

There is no message passing between the applications and the service, no queue and no
shared service state. If the service is down, the applications keep logging. If an
application is down, its records are still in the feed.

## Modules

| Module | Responsibility |
|---|---|
| `handler.py` | `SQLiteHandler`, a `logging.Handler` that writes records to `<log_dir>/<application>.db`. It defines the database schema. Standard library only |
| `reader.py` | Finds the `*.db` files in a directory, reads the newest records from each (read-only) and merges them. Standard library only |
| `feed.py` | Turns log entries into an RSS 2.0 document using the Jinja template `templates/rss.xml.j2` |
| `app.py` | The FastAPI application with `GET /rss`, and the `Settings` it is configured with |
| `cli.py` | The `sqlite-rss-logger` command (Click): reads options and environment variables, starts uvicorn |

```mermaid
flowchart TD
    cli["cli.py<br/>Click command"] --> app["app.py<br/>FastAPI app and Settings"]
    cli --> feed
    app --> feed["feed.py<br/>RSS rendering"]
    app --> reader["reader.py<br/>read all databases"]
    feed --> reader
    feed --> tpl["templates/rss.xml.j2"]
    init["__init__.py"] --> handler["handler.py<br/>SQLiteHandler"]
    handler -. "defines the schema reader.py reads" .- reader
```

An application that only wants to log imports `sqlite_rss_logger` and gets just
`handler.py`; none of the web dependencies (FastAPI, uvicorn, Click, Jinja) are imported.

## The write path

```mermaid
sequenceDiagram
    participant App as Application code
    participant Log as logging module
    participant H as SQLiteHandler
    participant DB as app.db in WAL mode
    App->>Log: logger.warning("Disk is nearly full")
    Log->>H: handle(record), takes the handler lock
    H->>H: message, traceback and UTC timestamp
    H->>DB: INSERT INTO logs
    H->>DB: COMMIT
    Note over H,DB: A failure goes to handleError and never raises into the application
```

- The database file and its schema are created when the handler is created.
- Threads share one connection, serialised by the handler's own lock.
- Every record is committed straight away, so a crash loses nothing already logged.
- Several processes can write to one database: WAL mode plus a 30 second busy timeout.
  Each process needs its own handler.

### The database

Each database holds one table:

```mermaid
erDiagram
    LOGS {
        integer id PK "autoincrement, never reused"
        text created "UTC ISO 8601, microseconds"
        text level "ERROR, WARNING ..."
        integer levelno "10, 20, 30, 40, 50"
        text logger "logger name"
        text message "formatted message"
        text traceback "null when there is none"
    }
```

There is an index on `created`. Timestamps are stored as fixed-format text, so ordering
and comparing them as plain strings is correct.

## The read path

```mermaid
sequenceDiagram
    participant C as Feed reader
    participant A as FastAPI /rss
    participant R as reader.py
    participant D as Each app.db
    participant F as feed.py
    C->>A: GET /rss with optional app, level, limit, token
    A->>A: check the token if one is configured
    A->>A: validate the level, clamp the limit
    A->>R: latest_entries(log_dir, limit, apps, min_level)
    loop every db file in the log directory
        R->>D: open read-only, newest rows at or above the level
        D-->>R: up to limit rows, or skipped with a warning if unreadable
    end
    R-->>A: merged, newest first, cut to limit
    A->>F: render_rss(entries, url, title, description)
    F-->>A: RSS 2.0 XML
    A-->>C: 200 application/rss+xml
```

Request handling in `GET /rss`:

```mermaid
flowchart TD
    S(["GET /rss"]) --> T{"Token configured?"}
    T -- yes --> V{"Valid token in the<br/>query or Bearer header?"}
    V -- no --> E401["401 Unauthorized"]
    V -- yes --> L
    T -- no --> L{"Level name known?"}
    L -- no --> E400["400 Bad Request"]
    L -- yes --> N["count = limit or default, capped at the maximum"]
    N --> Q["Read and merge the databases"]
    Q --> X["Render the RSS"]
    X --> OK(["200 application/rss+xml"])
```

Reading is stateless: every request re-scans the directory and re-reads the databases, so
a new application appears with no restart, and there is no cache to go stale. The cost is
small (about 12 ms for 20 databases of 100,000 records each; see
[Scaling and deployment](Scaling-and-deployment)).

## How a log record becomes a feed item

| Feed item field | Comes from |
|---|---|
| `title` | `[LEVEL] application: first line of the message`, with the message part shortened to 80 characters |
| `link` | The feed URL without its query string, then `#` and the GUID |
| `description` | The message and traceback in a `<pre>` block, HTML-escaped |
| `pubDate` | The record's `created` timestamp |
| `guid` | `application-id-creation time` (see below) |
| `category` | The level |

```mermaid
flowchart LR
    name["application name"] --> guid["GUID"]
    rid["row id"] --> guid
    ts["created: UTC to whole microseconds<br/>to base 36"] --> guid
    guid --> link["item link:<br/>feed URL without query string, then #GUID"]
```

Some decisions here are easy to mistake for bugs:

- **The description is escaped twice, on purpose.** RSS 2.0 descriptions are HTML carried
  as XML text. The first escaping makes the log text safe HTML; the second encodes that
  HTML for the XML. Feed readers undo both. This also stops a log message that contains
  markup from injecting HTML into the reader. Raw XML therefore shows things like
  `&amp;quot;`, and that is correct.
- **The GUID includes the creation time.** Record ids restart at 1 if a database is
  deleted and recreated, and readers remember GUIDs, so `application-id` alone could
  hide new records. The creation time is stored with the record, which keeps the GUID
  stable and unique without any extra state.
- **Item links carry no query string.** Some readers hide or merge items that lack
  distinct links, so each item gets a unique link. Dropping the query string keeps the
  access token out of every link; only `rel="self"` keeps the exact requested URL.
- **Characters that are invalid in XML 1.0 are removed** from titles and descriptions, so
  one stray control character in a log message cannot break the whole feed.

## Concurrency and failure handling

| Situation | What happens |
|---|---|
| Many threads log at once | Serialised by the handler lock; one connection |
| Several processes log to the same database | WAL mode and a 30 second busy timeout |
| A write fails (disk full, closed handler) | Reported through `Handler.handleError`; never raises into the application |
| A database is corrupt, locked, empty or has an unexpected schema | Skipped with a warning; the rest of the feed is served |
| The service is stopped | Applications are unaffected |
| A new database file appears | Picked up on the next request |
| The log directory is missing | The feed is empty |

The service opens every database read-only, so a bug in the service cannot damage the
logs. One caveat from SQLite itself: in WAL mode a reader needs to be able to create the
`-shm` file when no application has the database open, so the service needs write access
to the directory (see [Shared server setup and migration](Shared-server-setup-and-migration)).

## Design decisions

| Decision | Why |
|---|---|
| One database per application | No write contention between applications, a corrupt file affects one application, and each application's retention or deletion is independent |
| A `logging.Handler` | Applications adopt it with one line and keep using the standard `logging` module |
| Commit on every record | Nothing already logged is lost in a crash; logging volume is expected to suit a commit per record |
| Read-only service that scans the directory | The service is stateless: nothing to register, nothing to keep in sync, and no way for it to corrupt logs |
| Merge in Python, not in SQL | Each database is queried for at most N rows and the results merged, so the work stays small and no cross-database query is needed |
| RSS | Any feed reader works as a log viewer, with no UI to build or host |
| Settings by option and environment variable | Suits services started by systemd or launchd |
| Optional static token | Feed readers cannot send custom headers, so a token in the URL is the practical option |

## Limits

- The applications and the service must share a local disk; SQLite's WAL mode does not
  work over network filesystems.
- One feed holds the latest N items across all applications, so a very chatty
  application can push quieter ones out between polls.
- Nothing prunes old records yet; see [Log retention and pruning](Log-retention-and-pruning).
- There is one token for the whole feed, and no per-application access control.
- Per-application feed URLs are not available yet; the `app` query parameter covers them.

## Testing

The tests (`pytest`, under `tests/`) use temporary databases only and cite the
requirement IDs they cover:

| File | Covers |
|---|---|
| `test_handler.py` | The handler: schema, fields, tracebacks, durability, failures, threads, two writers |
| `test_reader.py` | Merging, limits, filters, discovery, bad databases, read-only access |
| `test_feed.py` | RSS rendering, escaping, links, GUIDs, title and description |
| `test_app.py` | The service end to end through FastAPI's test client, including the token |
| `test_cli.py` | Options and environment variables |

A GitHub Actions workflow runs the linter (ruff) and the tests on Python 3.11 and 3.13,
and on each push installs the package from its own Git URL to prove the documented
install route works.

See also: [Shared server setup and migration](Shared-server-setup-and-migration),
[Log retention and pruning](Log-retention-and-pruning) and
[Scaling and deployment](Scaling-and-deployment).
