# Operations

This page is for whoever runs a MatStat instance: probes, logs, upgrades,
backups, and storage. It assumes the app is already deployed with
[[Deployment]].

## Health and readiness

| Endpoint | Auth | Meaning |
| --- | --- | --- |
| `GET /healthz` | Public | Liveness: the process is serving HTTP. Always `{"status":"ok"}` while alive. |
| `GET /readyz` | Public | Readiness: data root is writable, the compiled database is present and has a matching schema, config loads, and ffmpeg is on `PATH`. Returns `503` with a per-check body when not ready. |
| `GET /api/health` | Protected | App-level health used by the frontend. |

```bash
curl -fsS http://127.0.0.1:8000/healthz
curl -fsS http://127.0.0.1:8000/readyz | jq
```

Only `/healthz`, `/readyz`, `/login`, `/static/js/login.js`, and the login/logout
endpoints are public. Everything else, including previews, downloads, `/ws`, and
static assets, is behind authentication when auth is on.

Use `/healthz` for process supervision and `/readyz` for load-balancer or
monitoring readiness. A `503` from `/readyz` means do not send user traffic yet.

`/readyz` is not read-only by design: each call writes and removes a temporary
probe file under `vids/untaged` (the only reliable writability test) and
re-reads `cfg/config.json`, so a broken config edit or a full disk is reported
without a restart. Poll it at a normal probe interval (5–30 s) rather than in a
tight loop.

## Logs

- **systemd hosts:** `journalctl -u matstat -f`.
- **File log:** `MatStat.log` in the data root. It rotates at 5 MiB with 3
  backups, so it cannot exhaust the disk. Raise or lower verbosity with
  `MATSTAT_LOG_LEVEL` (default `INFO`); `MATSTAT_LOG_FILE` relocates it.
- **In-browser panel:** opt in with `visibleLogging = true` or
  `MATSTAT_VISIBLE_LOGGING=1`. It streams over `/ws`.

The WebSocket also carries job events (`job_started`, `job_progress`,
`job_finished`). If the browser shows "offline", `/ws` is blocked or the session
expired; the REST API can still work.

## Jobs and sessions

- Jobs run in a **bounded pool of four daemon worker threads** inside the single
  process. Daemon threads are deliberate: a job stuck in a tool call cannot keep
  the process alive once shutdown has finished.
- Job state is **in memory** and finished jobs are pruned after five minutes.
  A restart loses job history; in-flight transcodes are lost and must be retried.
- Cancellation is cooperative. ffmpeg jobs pass a cancel event, so cancelling a
  reel/extract stops the child process rather than merely relabeling the job.
- Only **one session is active at a time**. A second login is rejected until the
  first logs out or expires (`MATSTAT_SESSION_HOURS`, default 12). Changing
  `MATSTAT_PASSWORD` without `MATSTAT_SECRET` invalidates sessions.
- **Shutdown is bounded and always returns.** On `SIGTERM`/`SIGINT` the app
  cancels outstanding jobs, drops queued ones, and kills child processes
  (ffmpeg, ffprobe, mkvmerge, mkvpropedit) so a job blocked in a tool call
  finishes immediately. It then waits up to `MATSTAT_SHUTDOWN_GRACE` seconds
  (default 10) for running jobs to reach a cancel checkpoint. Jobs still
  running at the deadline are abandoned: their worker threads are daemons and
  die with the process, so the shell always returns. A watchdog forces the exit
  if shutdown somehow overruns the grace by more than five seconds. The packaged
  launcher also passes `--timeout-graceful-shutdown 10`, which bounds connection
  handlers. `systemctl stop` can take up to the grace period while a reel or
  compile cancels; an idle server stops in well under a second.
- **Stalled shutdowns are diagnosable.** `kill -USR1 <pid>` dumps every thread's
  stack to stderr (the journal under systemd), and a job abandoned at the grace
  deadline is logged by name and kind. Shutdown diagnostics are written to
  `MatStat.log` as well as the journal.

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running
    running --> done
    running --> failed
    running --> cancelled
    done --> [*]
    failed --> [*]
    cancelled --> [*]
```

## Upgrades and rollback

### NixOS

```bash
nix flake update matstat
sudo nixos-rebuild switch --flake .#host
sudo nixos-rebuild switch --rollback   # if needed
```

### Non-NixOS

```bash
git pull
sudo nix --extra-experimental-features 'nix-command flakes' \
  build .#default -o /var/lib/matstat-pkg
sudo systemctl restart matstat
curl -fsS http://127.0.0.1:8000/readyz
```

Existing `cfg/` files are **never overwritten** by an upgrade. Back up `cfg/`
before editing rulesets or the roster, and back up `stats/` before a large
re-tabulation if the current report matters.

After upgrading:

1. Check `/readyz` (it now includes a `database` check).
2. Open the app; the ruleset banner should be absent unless the ruleset actually
   changed.
3. Run a small search or open a report to confirm data still loads.
4. If the release changes point math, re-tabulate deliberately and regenerate
   the report.

### Upgrading from 0.1.x (CSV storage)

MatStat 0.2.0 stores compiled sequences in `stats/wrestler_data/matstat.db`.
Upgrading does not import old per-wrestler CSV files and does not delete them:

1. Back up `cfg/` and `stats/`.
2. Start the new version. Startup creates the database; `/readyz` reports
   `database: ok`.
3. Run **Tabulate All Logged Matches** once to rebuild every wrestler from the
   tagged videos.
4. Keep the old `stats/wrestler_data/*.csv` files until you are satisfied with
   the new database; they are a rollback snapshot and are no longer read.

## Backup and restore

`cfg/` (rulesets and the PII roster) and `stats/` (the compiled database,
manifest, and reports) are irreplaceable. `vids/` is large media; back it up
according to your retention policy. `tmp/` is scratch: previews and clip work
directories are recreated.

```bash
STATE_DIR=/var/lib/matstat
sudo systemctl stop matstat
sudo tar -C "$STATE_DIR" -czf /backup/matstat-$(date +%F).tar.gz cfg stats vids
sudo systemctl start matstat
curl -fsS http://127.0.0.1:8000/readyz
```

For recurring backups, point restic or borg at `$STATE_DIR` and exclude `tmp/`
and `MatStat.log`. The SQLite database sits at
`stats/wrestler_data/matstat.db`; archive it with the service stopped, or use
`sqlite3 stats/wrestler_data/matstat.db ".backup '/backup/matstat.db'"` while it
is running so you capture a consistent snapshot. Keep `manifest.json` next to it.

Restore into a fresh host with the service stopped, then fix ownership:

```bash
sudo systemctl stop matstat
sudo tar -C "$STATE_DIR" -xzf /backup/matstat-YYYY-MM-DD.tar.gz
sudo chown -R matstat:matstat "$STATE_DIR"
sudo systemctl start matstat
```

Restoring `cfg/` before the first start prevents the module's config seeding from
racing the restore. Confirm `/readyz` returns `200` and reports show the expected
match dates.

```mermaid
flowchart LR
    A[Stop service] --> B[Archive cfg + stats + vids]
    B --> C[Start service]
    C --> D[/readyz 200/]
    D --> E[Restore on new host<br/>service stopped]
    E --> F[Fix ownership]
    F --> G[Start + verify]
```

### What to back up

| Path | Priority | Notes |
| --- | --- | --- |
| `cfg/` | Critical | Rulesets, moves, ties, roster. Small. |
| `stats/wrestler_data/` | Critical | Compiled SQLite database (`matstat.db`) + manifest; expensive to rebuild but reproducible from video. |
| `stats/reports/` | High | Point-in-time workbooks; not reproducible after later tabulations. |
| `vids/taged/` | High | Source of truth for each match. |
| `vids/untaged/` | Medium | Re-uploadable; often large. |
| `vids/clips/` | Low | Regenerable reels. |
| `tmp/` | None | Preview transcodes and scratch. |

## Disk management

Video dominates storage. The app refuses an upload that would cross
`MATSTAT_MIN_FREE_MB` (default 1024 MB) and caps per-file/per-request size.

Safe cleanup order:

1. Delete stale reel versions in [[Combine Clips]].
2. Remove old `tmp/clip_gen_*` directories if a job crashed (the app cleans them
   on success).
3. Prune `tmp/preview/` if previews are stale; they rebuild on demand.
4. Archive or delete old `vids/untagged/` sources once they are tagged and backed
   up.
5. Archive timestamped reports while keeping `Team_Stats_latest.xlsx`.

```bash
du -sh /var/lib/matstat/{cfg,stats,vids,tmp}
find /var/lib/matstat/tmp -maxdepth 1 -name 'clip_gen_*' -type d -mtime +1
```

Do not delete `stats/wrestler_data/matstat.db` or `manifest.json`; the database
holds the compiled rows and the manifest is what makes ruleset staleness visible.

## Performance and caching

Everything cached lives in the single process; restarting the service clears it
and costs only recomputation.

- **Audit probes** — the Review & Fix listing probes each tagged video once and
  reuses the result until that file's size or mtime changes. Re-tagging or
  replacing a video invalidates it automatically.
- **Pattern Map / Trends figures** — cached per control setting against the
  compiled database (main file plus `-wal`) and the roster file. A compile or
  roster edit invalidates them, so a cached figure is never stale.
- **Compiled frames** are read on demand for each request; there is no frame
  cache to invalidate after a compile.
- **HTTP compression** — text responses (HTML/CSS/JS/JSON/CSV) between 1 KiB
  and 512 KiB are gzipped when the browser accepts it. HLS playlists/segments,
  file downloads, and large files such as the vendored Plotly build are served
  uncompressed.
- **HLS segments** are served with a one-year `immutable` cache header. Browsers
  reuse them across playlist polls and re-opened previews; deleting the video
  or clearing `tmp/preview/` is what removes them.

If you front MatStat with a reverse proxy, leave its own gzip setting enabled or
disabled as you prefer: the app sets `Vary: Accept-Encoding` and never
double-encodes a response that already carries `Content-Encoding`.

## Security posture

- Keep `MATSTAT_AUTH=on` for anything reachable beyond a trusted LAN.
- Serve over HTTPS with `MATSTAT_SECURE_COOKIE=1`.
- Keep `MATSTAT_FORWARDED_ALLOW_IPS` to the proxy address.
- Keep the app on loopback behind the proxy.
- Treat `cfg/Wrestlers.json` as PII: restrict file permissions and never commit
  it.
- `MATSTAT_SECRET` should be long and random; rotating it logs everyone out.
- HSTS is sent only over HTTPS. Set `MATSTAT_HSTS_MAX_AGE=0` only for a
  deliberate transition.

## Routine checklist

Daily / weekly:

- [ ] `/readyz` is `200`.
- [ ] Disk free space is above the reserve plus expected uploads.
- [ ] `journalctl -u matstat` has no repeating ffmpeg or metadata errors.
- [ ] Backups of `cfg/` and `stats/` completed.

After a ruleset or vocabulary change:

- [ ] Save config and confirm `configs-updated` refreshed the tabs.
- [ ] Re-tabulate if the active ruleset changed.
- [ ] Regenerate the report.
- [ ] Note the change in your season log.

## Related

- [[Deployment]] — install, env vars, proxy, module options.
- [[Troubleshooting]] — probes failing, login loops, uploads, missing data.
- [[API Reference]] — exact probe and job endpoints.
