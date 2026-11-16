# Troubleshooting

Start with the symptom. Most MatStat problems are one of: wrong data root,
missing ffmpeg, stale compiled data, file permissions, or a proxy/cookie
mismatch.

## First checks

```bash
# Is the process alive and ready?
curl -fsS http://127.0.0.1:8000/healthz
curl -fsS http://127.0.0.1:8000/readyz | jq

# Is the service healthy?
systemctl status matstat
journalctl -u matstat -n 100 --no-pager

# Is ffmpeg available to the service?
sudo -u matstat which ffmpeg ffprobe

# Is the data root the one you think?
ls -la /var/lib/matstat/{cfg,vids,stats}
```

```mermaid
flowchart TD
    A[Problem] --> B{/healthz ok?}
    B -->|No| C[Process down<br/>check systemd + logs]
    B -->|Yes| D{/readyz ok?}
    D -->|No| E[data root / config / ffmpeg / database]
    D -->|Yes| F{UI loads?}
    F -->|No| G[Proxy, auth, static assets]
    F -->|Yes| H[Workflow-specific section]
```

## Startup and readiness

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `stateDir` assertion fails during evaluation | `stateDir` is under `/home` or `/root`, which `ProtectHome = true` hides | Move it outside those trees (for example `/var/lib/matstat`). |
| Service exits immediately | Auth is on but `MATSTAT_PASSWORD` is unset | Set the password in `passwordFile`/environment. |
| `/readyz` returns `503` with `data_root` failing | Ownership or permissions on `stateDir` | `chown -R matstat:matstat /var/lib/matstat`; ensure the service user can write. |
| `/readyz` returns `503` with `config` failing | `cfg/config.json` is unreadable or malformed | Validate the JSON; restore from backup. |
| `/readyz` returns `503` with `ffmpeg` failing | ffmpeg is not on the service `PATH` | Use the flake package, or add ffmpeg to the unit's `PATH`. |
| `/readyz` returns `503` with `database` failing | `stats/wrestler_data/matstat.db` is missing, unreadable, or has a schema from another version | Check permissions; restore the database from backup or re-tabulate to recreate it. |
| `502 Bad Gateway` | Proxy cannot reach the app | Check `systemctl status matstat` and the proxy's upstream `host:port`. |
| App works on loopback but not through the proxy | Bind/host or firewall | Keep `127.0.0.1:8000`; check the proxy config and open 80/443. |
| `Ctrl+C` or `systemctl stop` takes a few seconds | A reel, compile, or team evaluation was running | Expected: the app cancels jobs and waits up to `MATSTAT_SHUTDOWN_GRACE` (default 10 s). The log names any job abandoned at the deadline. |
| `Ctrl+C` or `systemctl stop` still takes ~15 s | A job ignored cancellation past the grace, so the watchdog forced the exit | Check `MatStat.log` for the abandoned job, then lower `MATSTAT_SHUTDOWN_GRACE` if you prefer a faster exit over letting work finish. |
| `kill -USR1 <pid>` prints thread stacks | Expected diagnostic | The dump goes to stderr (the journal under systemd); use it to see where a stalled job is blocked. |
| Shutdown never finishes | Build predates the bounded-shutdown fix, or a launcher omits `--timeout-graceful-shutdown` | Upgrade the package; pass the flag in custom launch commands. |

## Login and sessions

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Login loops back to the login page | Serving HTTP with a `Secure` cookie | Use HTTPS, or set `MATSTAT_SECURE_COOKIE=0` for a deliberate HTTP test. |
| Login loops only behind a proxy | Proxy strips `X-Forwarded-Proto` | Send it and trust the proxy via `MATSTAT_FORWARDED_ALLOW_IPS`. |
| Second login is rejected | Only one session is active | Log out the first session or wait for `MATSTAT_SESSION_HOURS`. |
| Everyone logged out after a password change | Cookies are keyed off the password | Set `MATSTAT_SECRET` so rotation preserves sessions. |
| `403 Cross-origin request rejected` | Proxy rewrote `Host`, or you used a different hostname in `Origin` | Use one canonical hostname and preserve `Host`. |
| WebSocket says offline but pages work | `/ws` blocked by the proxy or session expired | Allow Upgrade/Connection headers; sign in again. |

## Uploads

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `413` before the app sees the request | Proxy body limit too low | Align Caddy `request_body` / Nginx `client_max_body_size` with `MATSTAT_MAX_REQUEST_MB`. |
| One file fails but others succeed | Extension, size, duplicate, or ffprobe check | Read the per-file result; conflicts are not overwritten. |
| "Unsupported video type" | Extension not in the allowlist | Convert to `.mkv`/`.mp4`/`.mov`/`.webm`/`.m4v`, or change `MATSTAT_ALLOWED_EXTENSIONS`. |
| "File is not a readable video" | Renamed non-video or corrupt container | Re-encode/probe locally, then upload again. |
| "Not enough free disk space" | `MATSTAT_MIN_FREE_MB` reserve | Free space or lower the reserve deliberately. |
| Upload disappears after restart | Pointed at an ephemeral data root | Set `MATSTAT_ROOT` to persistent storage. |

## Tagging and preview

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Preview never starts | ffmpeg missing or transcode failed | Check `/readyz`; inspect logs; re-select the video. |
| "Start time must be before end time" | End ≤ start | Correct the times. |
| "Start time must be at or after…" | Overlapping the previous sequence | Move the start later or edit the earlier sequence. |
| "Start time must be within the video duration" | Sequence extends past the file | Correct the end time. |
| "Tagged video already exists" | Same output name already in `vids/taged/` | Re-tag in [[Review & Fix]] or delete the old tagged file. |
| Tagging finishes but no file appears | Wrong data root, or the job failed | Check the job status/log; verify `vids/taged/`. |
| Moves or scores are missing | Vocabulary not configured | Add them in [[Configuration Editor]] and reload. |
| Checkbox list is empty | Config failed to load | Check `/api/config` in the browser network panel and the server log. |

## Tabulation and reports

| Symptom | Fix |
| --- | --- |
| "No logged matches found." | `vids/taged/` is empty; log a match. |
| A roster wrestler shows zero sequences | No tagged title matches that exact name. Check spelling and re-log. |
| "Wrestler … not found in the roster. Preserving existing data." | Add the missing name to the roster, or fix the tagged title. |
| Tabulation aborts with a conflict | Two videos disagree on a result. Open [[Review & Fix]] and correct one. |
| "could not parse tagged video metadata" | A tagged file is corrupt. Restore it from backup or re-tag the original. |
| "No wrestler data files found…" | Generate Report was clicked before a successful tabulation. |
| Report says "incomplete; previous report kept" | One or more sheets failed. Read the error block, fix the data, regenerate. |
| Banner says compiled data uses another ruleset | Expected after a ruleset change; re-tabulate to apply it. |
| Report does not include a match | You did not tabulate after logging, or the match has no date/result as expected. |
| Report downloads a stale workbook | Use the latest timestamped file or `Team_Stats_latest.xlsx`; regenerate after tabulating. |

## Search, clips, PCA, and trends

| Symptom | Fix |
| --- | --- |
| Search says "Select at least one wrestler." | Check a wrestler box. |
| A wrestler is missing from Search | No compiled data for that name; tabulate. |
| Search finds nothing with known data | Ties are exact; move filters are substrings. Clear filters and retry. |
| Export says "Run a search first." | Run a search before exporting. |
| Find Clips returns nothing | Same filter issue; also confirm the match is in the compiled database. |
| "Set a Tie Up, Team Move, or Opponent Move…" | Add at least one content filter before generating a reel. |
| Reel extraction fails | Source video missing from `vids/taged/`, or invalid time range. Re-tabulate after restoring the video. |
| "No clips were successfully extracted" | Every segment failed; check the source files and logs. |
| Reel versions are missing | `vids/clips/` is empty or unwritable; check permissions. |
| Pattern Map is blank | Click **Load Plot**; the first render may have happened while hidden. |
| "Not enough move variety…" | Too few distinct moves survive the rarity filter; widen the scope or log more film. |
| Patterns look identical across scopes | Small samples; the axes may not separate them. |
| Trends says "No matches with a recorded date" | Add match dates and re-tabulate. |
| Trends skips rows | Those sequences have no match date; the status line counts them. |
| Plotly fails to load | Plotly is fetched on demand from `static/vendor/plotly.min.js` with a CDN fallback. Restore the vendored file (or allow the CDN) and reload. |
| A tab looks empty for a moment on first open | Tabs mount lazily and load their data on first view; wait for the loading state to finish. |

## Configuration

| Symptom | Fix |
| --- | --- |
| "Could not save config." | `cfg/config.json` is not writable by the service user. |
| "Could not save wrestlers. Config changes were saved." | Roster write failed; fix permissions and retry. |
| A team member disappears | Members not in the wrestler list are dropped by design. |
| A name is rejected | Names/codes cannot contain `:`, `,`, `/`, `\`, or control characters. |
| New move does not appear | Reload; check `configs-updated` fired and `/api/config` returns it. |
| Old matches keep old names | Config edits do not rewrite tagged videos or compiled rows. Re-log/re-tabulate. |

## HTTP status quick reference

| Status | Meaning in MatStat |
| --- | --- |
| `400` | Invalid payload, unknown directory, invalid times/names, no files, no scope name. |
| `403` | Cross-origin write rejected. |
| `404` | Unknown job, missing video/report/reel, no compiled data. |
| `413` | Request body exceeds the configured limit. |
| `422` | Request model validation failed, including unknown `QuerySpec` fields. |
| `429` | Too many login attempts from this address. |
| `500` | Filesystem or ffmpeg failure; read the server log. |
| `503` | `/readyz` checks failed. |

## Diagnostic bundle

When asking for help, collect:

```bash
systemctl status matstat --no-pager
journalctl -u matstat -n 200 --no-pager
curl -sS http://127.0.0.1:8000/readyz
ls -la /var/lib/matstat/{cfg,vids/taged,stats/wrestler_data,stats/reports}
df -h /var/lib/matstat
ffmpeg -version | head -n 1
```

Redact wrestler names and any path containing PII before sharing.

## Related

- [[Deployment]] — install and proxy configuration.
- [[Operations]] — probes, logs, backups, disk.
- [[API Reference]] — status codes and request shapes.
