# Log retention and pruning

sqlite-rss-logger never deletes anything. Every record stays in its database until you
remove it, so without a retention job each database grows forever. This page gives a
sample script that keeps one week of logs by default, and shows how to run it on a
schedule. It is written against version 0.2.0.

Retention is not built into the package yet (see the
[TODO list](https://github.com/87zero/sqlite-rss-logger/blob/main/docs/TODO.md)). The
scripts here are samples: copy them, read them, and adjust them for your site.

## How big do the databases get?

Plan with roughly 200 bytes per record for short messages (measured: 43,200 records with
messages of about 100 characters took 8.5 MB). Records with tracebacks are larger.

| Records per day | About per week |
|---|---|
| 1,000 | 1.4 MB |
| 100,000 | 140 MB |
| 1,000,000 | 1.4 GB |

Estimates only; measure your own data with `ls -l` on the `.db` files.

## What you need to know about SQLite and deleting

- **Deleting records does not shrink the file.** SQLite keeps the freed space and reuses
  it for new records. If you prune every day, the file settles at roughly the size of a
  week of logs plus some slack and stops growing. You do not need to shrink it.
- **`VACUUM` returns the space to the operating system.** It is useful once, after the
  first big prune of an old database, or when you need disk space back. It rewrites the
  whole file, needs free disk space about the size of the database, and blocks writers
  while it runs. Do it occasionally and off-peak, not on every run.
- **Record ids are never reused.** Pruning does not cause duplicate feed GUIDs.
- **The feed only shows the latest records anyway.** Pruning week-old records changes
  the feed only for a quiet application whose latest N items are older than a week.

## Sample script: prune_logs.py

Requires [uv](https://docs.astral.sh/uv/). Save it as `prune_logs.py` and make it
executable (`chmod +x prune_logs.py`).

- **Dry run by default.** Without `--do-it` it only reports how many records it would
  delete. Run it that way first.
- Keeps 7 days by default (`--keep-days`).
- Deletes in batches of 10,000 and commits each batch, so applications that are logging
  are never blocked for long.
- Skips files that are not log databases (an empty file, or a database without a `logs`
  table) and reports them.
- `--vacuum` shrinks each database afterwards (see above).

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.11"
# dependencies = [
#     "click",
# ]
# ///
"""Delete old records from sqlite-rss-logger databases.

Dry run by default: nothing is changed unless --do-it is given.

    ./prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs              # report only
    ./prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs --do-it      # keep 7 days
    ./prune_logs.py --log-dir ... --keep-days 3 --vacuum --do-it           # also shrink files
"""

import sqlite3
from datetime import UTC, datetime, timedelta
from pathlib import Path

import click

BUSY_TIMEOUT_SECONDS = 30


def prune_database(db_path: Path, cutoff: str, batch_size: int, vacuum: bool, do_it: bool) -> str:
    """Prune one database and return a one-line report."""
    conn = sqlite3.connect(db_path, timeout=BUSY_TIMEOUT_SECONDS)
    try:
        has_table = conn.execute(
            "SELECT 1 FROM sqlite_master WHERE type = 'table' AND name = 'logs'"
        ).fetchone()
        if not has_table:
            return f"{db_path.name}: skipped (no logs table)"
        total = conn.execute("SELECT COUNT(*) FROM logs").fetchone()[0]
        old = conn.execute("SELECT COUNT(*) FROM logs WHERE created < ?", (cutoff,)).fetchone()[0]
        size_before = db_path.stat().st_size
        if not do_it:
            return f"{db_path.name}: {old} of {total} records are older than the cutoff (dry run)"
        # Delete in batches so applications that are logging are never blocked for long.
        while True:
            cursor = conn.execute(
                "DELETE FROM logs WHERE id IN "
                "(SELECT id FROM logs WHERE created < ? LIMIT ?)",
                (cutoff, batch_size),
            )
            conn.commit()
            if cursor.rowcount < batch_size:
                break
        if vacuum:
            conn.execute("VACUUM")
        # In WAL mode the file only shrinks once the WAL is checkpointed back into it.
        conn.execute("PRAGMA wal_checkpoint(TRUNCATE)")
        size_after = db_path.stat().st_size
        return (
            f"{db_path.name}: deleted {old} of {total} records, "
            f"{size_before / 1e6:.1f} MB -> {size_after / 1e6:.1f} MB"
        )
    finally:
        conn.close()


@click.command()
@click.option(
    "--log-dir",
    type=click.Path(exists=True, file_okay=False, path_type=Path),
    required=True,
    help="Directory containing the <application>.db files.",
)
@click.option("--keep-days", default=7, show_default=True, type=click.IntRange(min=1))
@click.option("--batch-size", default=10_000, show_default=True, type=click.IntRange(min=1))
@click.option(
    "--vacuum",
    is_flag=True,
    help="Rewrite each database to return freed space to the filesystem. Needs free disk "
    "space about the size of the database and blocks writers while it runs; use it "
    "occasionally and off-peak, not on every run.",
)
@click.option("--do-it", is_flag=True, help="Actually delete. Without this, only report.")
def main(log_dir: Path, keep_days: int, batch_size: int, vacuum: bool, do_it: bool) -> None:
    """Delete records older than --keep-days from every database in --log-dir."""
    # Same format the handler writes (UTC ISO 8601), so plain text comparison is correct.
    cutoff = (datetime.now(UTC) - timedelta(days=keep_days)).isoformat(timespec="microseconds")
    click.echo(f"Cutoff: {cutoff} ({keep_days} days)")
    databases = sorted(log_dir.glob("*.db"))
    if not databases:
        click.echo(f"No *.db files in {log_dir}")
    for db_path in databases:
        try:
            click.echo(prune_database(db_path, cutoff, batch_size, vacuum, do_it))
        except sqlite3.Error as exc:
            click.echo(f"{db_path.name}: ERROR {exc}", err=True)
    if not do_it:
        click.echo("Dry run only. Add --do-it to delete.")


if __name__ == "__main__":
    main()
```

Example output (illustrative values):

```
$ ./prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs
Cutoff: 2026-09-29T00:00:52.106777+00:00 (7 days)
empty.db: skipped (no logs table)
web.db: 33121 of 43200 records are older than the cutoff (dry run)
worker.db: 33121 of 43200 records are older than the cutoff (dry run)
Dry run only. Add --do-it to delete.

$ ./prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs --do-it --vacuum
Cutoff: 2026-09-29T00:00:53.001923+00:00 (7 days)
empty.db: skipped (no logs table)
web.db: deleted 33121 of 43200 records, 8.5 MB -> 2.0 MB
worker.db: deleted 33121 of 43200 records, 8.5 MB -> 2.0 MB
```

### Is it safe while applications are logging?

I tested it: one application wrote about 280 records per second to a database while the
script pruned and vacuumed it. The writer reported no errors, every record it wrote was
present afterwards, and `PRAGMA integrity_check` returned `ok`. Two things to remember:

- A `VACUUM` holds a write lock for its duration. The handler waits up to 30 seconds for
  a lock, so a vacuum of a database that takes longer than that would make the
  application lose log records (the handler reports them through the standard
  `logging` error handling instead of raising). Small and medium databases vacuum in
  seconds; for very large ones, run `--vacuum` while the application is stopped.
- Run only one prune at a time per directory.

## A one-liner alternative

If you would rather not use Python, this deletes the same records from one database
(the timestamps are UTC text, so a text comparison is correct):

```
sqlite3 /var/lib/sqlite-rss-logger/logs/web.db \
  "DELETE FROM logs WHERE created < strftime('%Y-%m-%dT%H:%M:%f', 'now', '-7 days');"
```

It deletes everything in one transaction, so for a very large first prune the script
above (which works in batches) is gentler on running applications. To cover every
database, loop over the `*.db` files in your shell.

## Running it on a schedule

Run it once a day. Use absolute paths, because schedulers have a minimal `PATH`: use the
full path to the script, and make sure `uv` can be found (set `PATH` or use
`/usr/local/bin/uv`). The user running the job needs write access to the log directory
and the databases (see [Shared server setup and migration](Shared-server-setup-and-migration)).

### cron

```
# Prune daily at 03:17, keeping 7 days
17 3 * * * PATH=/usr/local/bin:/usr/bin:/bin /opt/sqlite-rss-logger/prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs --do-it >> /var/log/sqlite-rss-logger-prune.log 2>&1

# Optional: shrink the files on Sundays at 03:40
40 3 * * 0 PATH=/usr/local/bin:/usr/bin:/bin /opt/sqlite-rss-logger/prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs --vacuum --do-it >> /var/log/sqlite-rss-logger-prune.log 2>&1
```

### systemd timer (Linux)

`/etc/systemd/system/sqlite-rss-logger-prune.service`:

```
[Unit]
Description=Prune old sqlite-rss-logger records

[Service]
Type=oneshot
User=rsslog
Group=rsslog
UMask=0002
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/opt/sqlite-rss-logger/prune_logs.py --log-dir /var/lib/sqlite-rss-logger/logs --do-it
```

`/etc/systemd/system/sqlite-rss-logger-prune.timer`:

```
[Unit]
Description=Daily prune of sqlite-rss-logger records

[Timer]
OnCalendar=*-*-* 03:17:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable it with `sudo systemctl enable --now sqlite-rss-logger-prune.timer`, and check it
with `systemctl list-timers` and `journalctl -u sqlite-rss-logger-prune`.

### launchd (macOS)

Save as `~/Library/LaunchAgents/com.example.sqlite-rss-logger-prune.plist` (change the
label and the paths), then load it with
`launchctl load ~/Library/LaunchAgents/com.example.sqlite-rss-logger-prune.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.example.sqlite-rss-logger-prune</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/uv</string>
        <string>run</string>
        <string>--script</string>
        <string>/opt/sqlite-rss-logger/prune_logs.py</string>
        <string>--log-dir</string>
        <string>/var/lib/sqlite-rss-logger/logs</string>
        <string>--do-it</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>3</integer>
        <key>Minute</key>
        <integer>17</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/tmp/sqlite-rss-logger-prune.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/sqlite-rss-logger-prune.log</string>
</dict>
</plist>
```

The cron, systemd and launchd files are standard examples. I ran the script and the
one-liner, but I did not run the scheduler files themselves, so check them on your system
with a dry run (leave out `--do-it`) before relying on them.

## Choosing how much to keep

- One week is a sensible default for a feed you read regularly: it covers a long weekend
  and a holiday-length gap before you notice a problem.
- Keep longer (`--keep-days 30`) for applications you investigate after the fact, and
  budget the disk for it using the table above.
- Keep less (`--keep-days 2`) for very chatty applications whose old records are never
  read.
- If you need the old records as an archive instead of deleting them, copy each database
  first with `sqlite3 app.db "VACUUM INTO '/archive/app-2026-10.db'"`, which makes a
  consistent compact copy even while the application is running.

See also: [Scaling and deployment](Scaling-and-deployment).
