# API Reference

MatStat exposes a JSON HTTP API plus one WebSocket. The browser frontend is the
only supported client, but every workflow is scriptable. All paths are relative
to the server root (`http://127.0.0.1:8000` in development).

> **Audience:** Developers and integrators. For the UI equivalents, see
> [[User Manual]]. For the exact filter field semantics, see the
> `QuerySpec` table below and [[Mathematics]].

## Authentication

Authentication is on by default. When it is, every route requires a session
cookie **except**:

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness probe |
| `GET` | `/readyz` | Readiness probe |
| `GET` | `/login` | Login page |
| `GET` | `/static/js/login.js` | Login page script |
| `POST` | `/api/auth/login` | Exchange password for a cookie |
| `POST` | `/api/auth/logout` | Clear the session |

Unauthenticated `/api/*` calls return `401 {"detail": "Not authenticated"}`.
Other unauthenticated requests are redirected to `/login`.

Only **one session is active at a time**. A second login is rejected until the
first logs out or expires.

### Log in

```bash
curl -sS -c cookies.txt \
  -H 'Content-Type: application/json' \
  -d '{"password":"StrongPassword"}' \
  http://127.0.0.1:8000/api/auth/login
# {"status":"ok"}
```

Then send `-b cookies.txt` on every later request. The cookie is `HttpOnly`,
`SameSite=Lax`, and `Secure` when `MATSTAT_SECURE_COOKIE=1`.

### Log out

```bash
curl -sS -b cookies.txt -X POST http://127.0.0.1:8000/api/auth/logout
```

### CSRF protection

State-changing requests (`POST`, `PUT`, `DELETE`) that carry an `Origin` header
must match the request `Host`. Browsers always send `Origin`, so a mismatch is
rejected with `403 {"detail": "Cross-origin request rejected"}`. Command-line
clients that omit `Origin` are allowed. If you set `Origin` manually, it must
match the public host exactly.

## Probes

### `GET /healthz`

Public. Liveness only.

```json
{"status": "ok"}
```

### `GET /readyz`

Public. Checks that the data root is writable, the compiled-data database is
present and has a matching schema, the config loads, and `ffmpeg` is on `PATH`.

```json
{
  "status": "ok",
  "checks": {
    "data_root": "ok",
    "config": "ok",
    "ffmpeg": "ok",
    "database": "ok"
  }
}
```

Returns `503` with `"status": "unavailable"` and the failing check set to
`"error"` when not ready.

### `GET /api/health`

Protected. Same shape as `/healthz`; used by the frontend.

## Route table

| Method | Path | Auth | Returns |
| --- | --- | --- | --- |
| `GET` | `/` | yes | SPA shell (HTML) |
| `GET` | `/api/health` | yes | `{status}` |
| `GET` | `/api/videos/{dir}` | yes | `{files: [...]}` |
| `DELETE` | `/api/videos/{dir}/{file}` | yes | `{deleted, needs_recompile, job_id}` |
| `POST` | `/api/videos` | yes | `{results, uploaded}` |
| `GET` | `/api/config` | yes | config + roster |
| `PUT` | `/api/config` | yes | saved config |
| `GET` | `/api/config/wrestlers` | yes | `{wrestlers, teams}` |
| `PUT` | `/api/config/wrestlers` | yes | `{status, wrestlers, teams}` |
| `POST` | `/api/tag` | yes | `{status, job_id}` |
| `GET` | `/api/audit` | yes | tagged video metadata |
| `POST` | `/api/audit/{file}/retag` | yes | `{status, job_id}` |
| `GET` | `/api/stats/provenance` | yes | ruleset status |
| `POST` | `/api/compile-stats` | yes | `{status, job_id}` |
| `POST` | `/api/team-eval` | yes | `{status, job_id}` |
| `POST` | `/api/clips/find` | yes | `{wrestlers, matches, count}` |
| `POST` | `/api/combine-clips` | yes | `{status, job_id}` |
| `POST` | `/api/combine-clips/batch` | yes | `{status, job_id}` |
| `GET` | `/api/reels` | yes | `{reels: [...]}` |
| `GET` | `/api/clips/{file}` | yes | reel file |
| `DELETE` | `/api/clips/{file}` | yes | `{deleted}` |
| `GET` | `/api/pca` | yes | Plotly figure + stats |
| `POST` | `/api/pca/compile` | yes | `{status, job_id}` |
| `GET` | `/api/trend` | yes | Plotly figure + stats |
| `GET` | `/api/search/wrestlers` | yes | `{items: [...]}` |
| `POST` | `/api/search` | yes | `{count, matches}` |
| `POST` | `/api/search/export` | yes | CSV attachment |
| `GET` | `/api/reports/latest` | yes | report metadata |
| `GET` | `/api/reports/{file}` | yes | workbook file |
| `GET` | `/api/preview/{dir}/{file}` | yes | `{status, playlist}` |
| `GET` | `/api/preview/{dir}/{file}/{name}` | yes | HLS playlist/segment |
| `GET` | `/api/jobs/{job_id}` | yes | job snapshot |
| `POST` | `/api/jobs/{job_id}/cancel` | yes | `{cancelled}` |
| `WS` | `/ws` | yes | log + job events |

`{dir}` is one of `untaged`, `taged`, or `clips`. File and directory names are
validated: they may not start with `.`, and may not contain `/`, `\`, `:`, `,`,
or control characters.

## Jobs

Most long-running work returns a job id instead of blocking:

```json
{"status": "queued", "job_id": "1f3a9c2d"}
```

Poll `GET /api/jobs/{job_id}` or subscribe to `/ws`.

### Job object

```json
{
  "id": "1f3a9c2d",
  "kind": "combine_clips",
  "status": "running",
  "progress": 42.0,
  "message": "Extracting segment 3 of 7",
  "result": null,
  "error": "",
  "created_at": 1762800000.0
}
```

| Field | Meaning |
| --- | --- |
| `kind` | `tag`, `compile_stats`, `team_eval`, `combine_clips`, `batch_clips`, `pca_compile`, `retag`, `transcode` |
| `status` | `queued`, `running`, `done`, `failed`, `cancelled` |
| `progress` | `0`–`100` |
| `message` | Human-readable status |
| `result` | Job-specific payload; only on `done` |
| `error` | Message when `failed` |

Finished jobs are pruned from memory **five minutes** after creation. A `404`
after that is expected. Jobs never survive a process restart.

### Cancel

```bash
curl -sS -b cookies.txt -X POST http://127.0.0.1:8000/api/jobs/1f3a9c2d/cancel
# {"cancelled": true}
```

Cancellation is cooperative and stops ffmpeg child processes. A `404` means the
job is unknown or already pruned. Cancelling an already finished job still
returns `{"cancelled": true}`.

### Job results

| Kind | `result` |
| --- | --- |
| `tag` | `{"output": "demo.mkv", ...}` |
| `compile_stats` | Per-wrestler row counts, processed count, errors |
| `team_eval` | Report filename and sheet metadata |
| `combine_clips` | `{"output", "segments", "errors"}` |
| `batch_clips` | Per-wrestler results plus a summary |
| `pca_compile` | `{"output", "segments", "errors"}` |
| `retag` | `{"output", "mode", ...}` |

## WebSocket `/ws`

Requires the session cookie; unauthenticated connections close with code
`1008`. Messages are JSON objects:

```json
{"type": "connected", "status": "ok"}
{"type": "job_started", "id": "1f3a9c2d", "kind": "tag", "status": "queued", "message": "Tagging demo.mkv"}
{"type": "job_progress", "id": "1f3a9c2d", "progress": 60.0, "message": "Writing metadata"}
{"type": "job_finished", "id": "1f3a9c2d", "status": "done", "message": "Done", "error": ""}
{"type": "log", "level": "INFO", "message": "Uploaded video: demo.mkv"}
```

Log events are only emitted when `MATSTAT_VISIBLE_LOGGING=1` (module:
`visibleLogging = true`). The REST API works even if `/ws` is blocked.

## `QuerySpec`

`POST /api/search`, `/api/search/export`, `/api/clips/find`,
`/api/combine-clips`, `/api/combine-clips/batch` share one model. Unknown
fields are rejected with `422`; there is no legacy `filter_type`/`filter_item`
shape.

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `wrestlers` | `list[str]` | `[]` | Compiled wrestlers to search. Empty or `["All"]` means every compiled wrestler. |
| `origins` | `list[str] \| null` | `null` | Exact row set (`video.mkv:chapter`), returned in order. Overrides all filters. |
| `attack_mode` | `"All" \| "Attacking" \| "Defending"` | `"All"` | Main wrestler's role. |
| `tie_up` | `str` | `""` | Exact main-wrestler tie/position. In dual mode, the half before `:`. |
| `opp_tie` | `str` | `""` | Exact opponent tie. |
| `team_move` | `str` | `""` | Main-wrestler move filter. |
| `opp_move` | `str` | `""` | Opponent move filter. |
| `move_match` | `"substring" \| "exact"` | `"substring"` | How move filters match. Ties are always exact. |
| `match_result` | `"" \| "W" \| "L"` | `""` | Filter by recorded result. |
| `min_date` / `max_date` | `str` | `""` | Inclusive `YYYY-MM-DD` bounds. |
| `min_points` / `max_points` | `int \| null` | `null` | Inclusive **adjusted** net points; `null` is unbounded. |
| `min_raw_points` / `max_raw_points` | `int \| null` | `null` | Inclusive **raw** net points; `null` is unbounded. |
| `min_duration` / `max_duration` | `int \| null` | `null` | Sequence length in seconds. |
| `sort_by` | `str` | `""` | Column name; empty keeps source order. |
| `ascending` | `bool` | `true` | Sort direction. |
| `limit` | `int \| null` | `null` | Page size. |
| `offset` | `int` | `0` | Page start. |

Each range is applied only when at least one of its bounds is supplied. Omit
both bounds (the default) to leave that range unbounded, so high-scoring
sequences such as a pin bonus are never filtered out silently.

Example:

```bash
curl -sS -b cookies.txt \
  -H 'Content-Type: application/json' \
  -d '{
        "wrestlers": ["Alex Carter"],
        "attack_mode": "Attacking",
        "team_move": "double",
        "move_match": "substring",
        "min_points": 1,
        "sort_by": "Adjusted Net Points",
        "ascending": false,
        "limit": 25
      }' \
  http://127.0.0.1:8000/api/search
```

## Search

### `GET /api/search/wrestlers`

```json
{"items": ["Alex Carter", "Jordan Lee"]}
```

Lists compiled wrestler names, excluding the `UNKNOWN` sentinel. This is the
wrestler picker source; it does **not** read the roster.

### `POST /api/search`

Body: `QuerySpec`. Returns:

```json
{
  "count": 1,
  "matches": [
    {
      "wrestler": "Alex Carter",
      "origin": "demo_alex_vs_jordan.mkv:7",
      "video": "demo_alex_vs_jordan.mkv",
      "start_time": 6,
      "end_time": 12,
      "attacking": "A",
      "tie_up": "collar tie:underhook",
      "team_moves": "double",
      "opponent_moves": "sprawl",
      "adjusted_net_points": 3
    }
  ]
}
```

`attacking` is `"A"` or `"D"`. Move fields are comma-joined display strings.

### `POST /api/search/export`

Same body. Returns `text/csv` as an attachment named `search_results.csv` with
columns:

```text
wrestler,origin,video,start_time,end_time,attacking,tie_up,team_moves,opponent_moves,adjusted_net_points
```

## Video library

### `GET /api/videos/{dir}`

`dir` ∈ `untaged`, `taged`, `clips`. Hidden files are excluded.

```json
{"files": ["demo_alex_vs_jordan.mkv"]}
```

### `POST /api/videos`

`multipart/form-data` with one or more `files` parts. Each file is handled
independently:

```json
{
  "uploaded": 1,
  "results": [
    {"file": "demo.mkv", "status": "ok"},
    {"file": "dup.mkv", "status": "conflict", "detail": "File already exists: dup.mkv"},
    {"file": "notes.txt", "status": "error", "detail": "Unsupported video type '.txt'. Allowed: ..."}
  ]
}
```

Statuses are `ok`, `conflict`, and `error`. Limits come from
`MATSTAT_MAX_UPLOAD_MB`, `MATSTAT_MAX_REQUEST_MB`, `MATSTAT_MAX_UPLOAD_FILES`,
`MATSTAT_MIN_FREE_MB`, and `MATSTAT_ALLOWED_EXTENSIONS`. Uploads are `ffprobe`
validated. See [[Deployment]].

### `DELETE /api/videos/{dir}/{file}`

`dir` ∈ `untaged`, `taged` only. Query parameter `recompile=true` queues a
tabulation for a tagged deletion.

```json
{"deleted": "demo.mkv", "needs_recompile": true, "job_id": "9ab12c3d"}
```

## Tagging

### `POST /api/tag`

Queues a `tag` job. Body:

```json
{
  "video": "demo.mkv",
  "wrestler": "Alex Carter",
  "opponent": "Jordan Lee",
  "match_result": "W",
  "match_date": "2025-01-11",
  "sequences": [
    {
      "start_time": 6,
      "end_time": 12,
      "attack_defend": true,
      "tie_up": "collar tie",
      "opp_tie": "underhook",
      "team_moves": ["double"],
      "op_moves": ["sprawl"],
      "team_scores": ["T"],
      "op_scores": []
    }
  ]
}
```

| Field | Notes |
| --- | --- |
| `video` | A file in `vids/untaged/`. The output is always `<stem>.mkv`. |
| `wrestler` | Required. No `:`, `,`, or control characters. |
| `opponent` | Empty for single mode. Non-empty enables dual mode. |
| `match_result` | `""`, `"W"`, or `"L"`, from the main wrestler's perspective. |
| `match_date` | `""` or `YYYY-MM-DD`. |
| `sequences` | At least one; chronological, non-overlapping, inside the video. |
| `attack_defend` | `true` = attacking, `false` = defending. |
| `tie_up` / `opp_tie` | Stored as `yours:theirs` in dual mode. |
| `*_moves` / `*_scores` | Repeated entries record multiplicity. |

Returns `{"status": "queued", "job_id": "..."}`. A duplicate output name is
`400`; an unknown source file is `404`.

### `GET /api/audit`

Lists tagged videos with parsed metadata and sequences; this backs
[[Review & Fix]].

### `POST /api/audit/{file}/retag`

Rewrites a tagged video. Body:

```json
{
  "wrestler": "Alex Carter",
  "opponent": "Jordan Lee",
  "match_result": "W",
  "match_date": "2025-01-11",
  "sequences": [],
  "recompile": false
}
```

Empty `sequences` uses a metadata-only edit (`mkvpropedit`); a non-empty list
rebuilds chapters and stream-copy remuxes. `recompile: true` queues a full
tabulation after the retag.

## Stats and reports

### `GET /api/stats/provenance`

```json
{
  "compiled_ruleset": "Folkstyle",
  "compiled_hash": "…",
  "active_ruleset": "Folkstyle",
  "active_hash": "…",
  "stale": false,
  "generated_at": "2026-11-09T12:00:00Z"
}
```

Never mutates points. `stale` is true only when a manifest exists and its hash
differs from the active ruleset.

### `POST /api/compile-stats`

Body is optional: `{"force": false}`. `force` overrides match-outcome conflicts
(`409`-class data problems become a job failure otherwise). Returns a job id.

### `POST /api/team-eval`

No body. Queues workbook generation.

### `GET /api/reports/latest`

```json
{
  "filename": "Team_Stats_20261109-120000.xlsx",
  "latest": "Team_Stats_latest.xlsx",
  "mtime": 1762800000.0,
  "generated_at": "2026-11-09T12:00:00Z",
  "manifest_hash": "…",
  "active_hash": "…",
  "compiled_ruleset": "Folkstyle",
  "active_ruleset": "Folkstyle",
  "stale": false,
  "processed": ["Team Summary", "Match Outcomes"],
  "failed_sheets": [],
  "partial": false,
  "matches": 6,
  "wrestlers": 6
}
```

`404` when no report exists.

### `GET /api/reports/{file}`

Downloads an `.xlsx`. `Team_Stats_latest.xlsx` is a valid target.

## Clips

### `POST /api/clips/find`

Body: `QuerySpec`. `wrestlers` is required and may name several athletes.

```json
{
  "wrestlers": ["Alex Carter"],
  "count": 2,
  "matches": [
    {"wrestler": "Alex Carter", "video": "demo.mkv", "start_time": 6,
     "end_time": 12, "attacking": "A", "tie_up": "collar tie",
     "team_moves": "double", "opponent_moves": "sprawl",
     "net_points": 3, "adjusted_net_points": 3, "match_result": "W"}
  ]
}
```

Unlike `/api/search`, these match dicts omit `origin` and include
`net_points` and `match_result`.

### `POST /api/combine-clips`

Body: `QuerySpec` plus `use_stream_copy` (default `true`). Exactly one
wrestler. Requires compiled data (`404` otherwise) and at least one content
filter or explicit `origins`. Returns a job id.

### `POST /api/combine-clips/batch`

Same body; one or more wrestlers. Builds an independent reel per athlete.

### `GET /api/reels`

```json
{
  "reels": [
    {
      "base": "Alex_Carter_Move_Used_double",
      "latest": "Alex_Carter_Move_Used_double_latest.mkv",
      "versions": [
        {"name": "Alex_Carter_Move_Used_double_20261109-163919.mkv",
         "mtime": 1762800000.0, "size": 1048576, "current": true}
      ]
    }
  ]
}
```

### `GET /api/clips/{file}` / `DELETE /api/clips/{file}`

Download (`video/x-matroska`) or delete one reel. Deleting also purges its
cached preview.

## Pattern Map

### `GET /api/pca`

Query parameters:

| Name | Values | Default |
| --- | --- | --- |
| `scope` | `all`, `team`, `wrestler` | `all` |
| `name` | team or wrestler (required unless `scope=all`) | `""` |
| `layout` | `sequences`, `matches` | `matches` |

```json
{
  "fig_json": "{...}",
  "off_variance": 42.1,
  "def_variance": 31.7,
  "n_points": 18,
  "scope": "all",
  "name": "",
  "layout": "matches"
}
```

`fig_json` is a serialized Plotly figure. Variances are percentages. `400` for
an invalid scope/layout, a missing name, no data, or too little move variety.

### `POST /api/pca/compile`

```json
{
  "name": "pca",
  "items": [
    {"wrestler": "Alex Carter", "video": "demo.mkv", "start_time": 6, "end_time": 12}
  ],
  "use_stream_copy": true
}
```

Returns a job id. `400` when `items` is empty, a name or video is invalid, or
times are negative/reversed.

## Trends

### `GET /api/trend`

| Name | Values | Default |
| --- | --- | --- |
| `wrestler` | required | — |
| `metric` | `net`, `adjusted` | `net` |
| `window` | integer ≥ 1 | `5` |

```json
{
  "fig_json": "{...}",
  "wrestler": "Alex Carter",
  "metric": "net",
  "window": 5,
  "matches": 5,
  "skipped_rows": 2
}
```

`400` for a missing wrestler, invalid metric/window, no compiled data, or no
dated matches.

## Previews

### `GET /api/preview/{dir}/{file}`

Returns immediately with a playlist URL. If no HLS transcode exists, a
`transcode` job is started and playback begins as soon as the first segment is
ready.

```json
{
  "status": "ready",
  "playlist": "/api/preview/taged/demo.mkv/prog.m3u8"
}
```

### `GET /api/preview/{dir}/{file}/{name}`

Serves `prog.m3u8` (`application/vnd.apple.mpegurl`) or a `seg_NNNNN.ts`
segment (`video/mp2t`). Playlists are `no-cache`. Previews live in
`tmp/preview/` and are disposable.

## Config

### `GET /api/config`

Returns the merged app config and roster:

```json
{
  "active_ruleset": "Folkstyle",
  "moves": ["double", "sprawl"],
  "ties": ["collar tie", "underhook"],
  "rulesets": {
    "Folkstyle": {
      "description": "NCAA folkstyle",
      "pin_points": 13,
      "outcomes": {
        "T": {"points": 3, "description": "Takedown", "counts_as_pin": false}
      }
    }
  },
  "wrestlers": ["Alex Carter"],
  "teams": {"Falcons": ["Alex Carter"]}
}
```

### `PUT /api/config`

Body: `active_ruleset`, `moves`, `ties`, `rulesets`. Ruleset entries are
`{description, pin_points, outcomes}`, and each outcome is
`{points, description, counts_as_pin}`. Returns the saved config. `400` on an
invalid value; `500` when the file cannot be written.

### `GET` / `PUT /api/config/wrestlers`

Body: `{wrestlers: [...], teams: {name: [...]}}`. Team members not in the
wrestler list are dropped. Returns `{status, wrestlers, teams}`.

## HTTP status codes

| Status | Meaning |
| --- | --- |
| `200` | Success |
| `302` | Redirect to `/login` (HTML), or `/` when already signed in |
| `400` | Invalid payload, file name, name, times, scope, or missing filter |
| `401` | No valid session, or wrong login password |
| `403` | Cross-origin write rejected |
| `404` | Unknown job/video/report/reel, or missing compiled data |
| `413` | Request body over `MATSTAT_MAX_REQUEST_MB` |
| `422` | Pydantic validation failure (including unknown `QuerySpec` fields) |
| `429` | Too many login attempts from one address |
| `500` | Filesystem or ffmpeg failure; read `MatStat.log` |
| `503` | `/readyz` check failed |

## End-to-end script

```bash
BASE=http://127.0.0.1:8000
JAR=cookies.txt

curl -sS -c "$JAR" -H 'Content-Type: application/json' \
  -d '{"password":"StrongPassword"}' "$BASE/api/auth/login" >/dev/null

# Upload a match
curl -sS -b "$JAR" -F 'files=@demo.mkv' "$BASE/api/videos"

# Tag it (one sequence)
curl -sS -b "$JAR" -H 'Content-Type: application/json' -d '{
  "video": "demo.mkv", "wrestler": "Alex Carter",
  "opponent": "Jordan Lee", "match_result": "W", "match_date": "2025-01-11",
  "sequences": [{"start_time": 6, "end_time": 12, "attack_defend": true,
                 "tie_up": "collar tie", "opp_tie": "underhook",
                 "team_moves": ["double"], "op_moves": ["sprawl"],
                 "team_scores": ["T"], "op_scores": []}]
}' "$BASE/api/tag"

# Compile, then report
curl -sS -b "$JAR" -X POST "$BASE/api/compile-stats"
curl -sS -b "$JAR" -X POST "$BASE/api/team-eval"

# Search and export
curl -sS -b "$JAR" -H 'Content-Type: application/json' \
  -d '{"wrestlers":["Alex Carter"],"team_move":"double"}' "$BASE/api/search"
curl -sS -b "$JAR" -H 'Content-Type: application/json' \
  -d '{"wrestlers":["Alex Carter"],"team_move":"double"}' \
  -o search_results.csv "$BASE/api/search/export"

# Poll the last job
curl -sS -b "$JAR" "$BASE/api/jobs/<job_id>"
```

## Related

- [[Developer Guide]] — module layout and job system internals.
- [[Deployment]] — environment variables and proxy requirements.
- [[Operations]] — probes, jobs, and session behavior in production.
- [[Mathematics]] — point formulas and adjusted points.
