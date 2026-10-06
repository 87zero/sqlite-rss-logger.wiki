# sqlite-rss-logger

A Python `logging` handler that writes to SQLite, one database per application, and a
small FastAPI service that publishes the latest records from all of those databases as
one RSS feed. Follow the health of all your applications in an ordinary feed reader.

Current version: [v0.2.0](https://github.com/87zero/sqlite-rss-logger/tags).
Needs Python 3.11 or newer, is MIT licensed, and installs with [uv](https://docs.astral.sh/uv/).

## In 60 seconds

Log from your application (the handler uses only the standard library):

```
uv add git+https://github.com/87zero/sqlite-rss-logger@v0.2.0
```

```python
import logging
from sqlite_rss_logger import SQLiteHandler

logging.getLogger().addHandler(SQLiteHandler("my-app", log_dir="logs"))
logging.warning("Disk is nearly full")
```

Serve the feed from the same directory:

```
uvx --from git+https://github.com/87zero/sqlite-rss-logger@v0.2.0 sqlite-rss-logger --log-dir logs
```

Then subscribe your feed reader to `http://127.0.0.1:8000/rss`. Filter it with
`?app=my-app`, `?level=warning` and `?limit=20`.

## Wiki pages

| Page | Read it when |
|---|---|
| [Architecture](Architecture) | You want to understand how it works: components, the write and read paths, the database, the feed format and the design decisions, with diagrams |
| [Shared server setup and migration](Shared-server-setup-and-migration) | A server will host the service for several projects, or a project started on its own and you now need to move it to a shared setup |
| [Log retention and pruning](Log-retention-and-pruning) | You need to stop the databases growing: a sample script that keeps one week by default, and how to schedule it |
| [Scaling and deployment](Scaling-and-deployment) | You are wondering what happens with many applications: measured timings and the limits to plan for |

## Where things are

- [README](https://github.com/87zero/sqlite-rss-logger#readme): install options, options table, quick start
- [Requirements](https://github.com/87zero/sqlite-rss-logger/blob/main/docs/REQUIREMENTS.md): numbered requirements that the tests refer to
- [TODO](https://github.com/87zero/sqlite-rss-logger/blob/main/docs/TODO.md): what is planned or undecided
- [Issues](https://github.com/87zero/sqlite-rss-logger/issues): bug reports and feature requests
- [Releases and tags](https://github.com/87zero/sqlite-rss-logger/tags): pin an install with `@v0.2.0`

## Things worth knowing

- Every application needs a **unique name**; the name is the database filename.
- The applications and the service must be on the **same machine** and share a local disk.
- **Nothing deletes old records** yet, so set up the [prune job](Log-retention-and-pruning).
- The service has no HTTPS of its own; put it behind a reverse proxy and set a token.
- The `description` in the raw XML looks double-escaped (`&amp;quot;`). That is correct;
  see [Architecture](Architecture#how-a-log-record-becomes-a-feed-item).
