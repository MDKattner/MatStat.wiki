# Developer Guide

This guide is the map of the codebase: the FastAPI layer, the job and WebSocket
infrastructure, the ffmpeg/HLS preview pipeline, the frontend module layout, and
the test suite. It ends with the deployment packaging contract.

> **Audience:** Developers contributing to MatStat. User workflows live in
> [[User Manual]]; the HTTP surface is in [[API Reference]].

## Repository layout

```text
scripts/
├── helpers.py            # shared domain layer: configs, tagging, scoring, stats
├── storage.py            # SQLite compiled-data store (schema, rows, readers)
├── web/
│   ├── app.py            # FastAPI app, middleware, every route
│   ├── auth.py           # password login + single-session cookies
│   ├── jobs.py           # JobManager, JobContext, job pruning
│   ├── ws.py             # WebSocket event hub + log bridge
│   ├── ffmpeg.py         # run_ffmpeg, cancellation, FfmpegResult
│   ├── transcode.py      # progressive HLS previews
│   ├── tag.py            # chapter embedding for new matches
│   ├── audit.py          # parse + rewrite tagged metadata
│   ├── stats.py          # compile tagged videos into the SQLite store
│   ├── team_eval.py      # Excel workbook generation
│   ├── query.py          # QuerySpec + apply_query
│   ├── search.py         # search + CSV export
│   ├── clips.py          # find matches, cut reels
│   ├── pca.py            # Pattern Map figures + PCA reels
│   ├── trend.py          # per-match trend figures
│   ├── configs.py        # pydantic models for the config editor
│   └── static/
│       ├── index.html
│       ├── login.html
│       ├── css/
│       │   ├── themes.css      # user-selectable palettes
│       │   └── app.css         # structure + theme-independent styling
│       └── js/
│           ├── app.js          # boot, tabs, config dialog, banner
│           ├── components.js   # shared UI components
│           ├── themes.js       # theme list, persistence, OS preference
│           ├── theme-init.js   # pre-paint theme attribute
│           ├── ws.js           # WebSocket client + log dock
│           ├── login.js
│           └── tabs/           # one module per tab
cfg/                      # shipped config.json + example roster
tests/                    # fast suite + Playwright smoke tests
nix/                      # package.nix, module.nix, tests.nix
flake.nix

```

`scripts/helpers.py` owns the data formats and scoring. `scripts/storage.py` is
the only module that touches compiled-data SQLite: schema creation, row
shaping, perspective swaps, and frame loading. The web layer is orchestration:
validate, queue a job, stream progress.

## Architecture

```mermaid
flowchart TB
    subgraph Browser
        UI[SPA shell + tabs]
        WS[WebSocket client]
    end
    subgraph FastAPI
        MW[Auth / CSRF / size / security middleware]
        API[Routes in app.py]
        JM[JobManager<br/>4 worker threads]
        HUB[EventHub]
    end
    subgraph Domain
        H[helpers.py]
        Q[query.py / QuerySpec]
        FF[ffmpeg.py + transcode.py]
    end
    subgraph Storage
        CFG[(cfg/)]
        VID[(vids/)]
        DB[(stats/wrestler_data/matstat.db)]
    end
    UI -->|JSON / multipart| MW --> API
    API --> JM
    JM -->|JobContext| H
    JM -->|events| HUB --> WS
    API --> Q --> H
    H --> FF
    H --> CFG
    H --> VID
    H --> DB
```

Requests are short: an endpoint validates input and either answers from disk or
submits a job. Long work (tagging, compiling, reels, transcodes) runs in the
thread pool so the event loop keeps serving HTTP and WebSocket traffic.

## Request middleware

`app.py` defines middleware in this order (FastAPI wraps the last-defined
outermost):

1. **Gzip** — a raw ASGI middleware (outermost, so it sees the final headers
   and body) compresses text-shaped `200` responses between 1 KiB and 512 KiB
   when the request sends `Accept-Encoding: gzip`, and adds
   `Vary: Accept-Encoding`. Video, downloads, and files above the cap pass
   through untouched. It is raw ASGI rather than `BaseHTTPMiddleware` because
   the latter hands back a streaming proxy with no `body` to compress.
2. **Security headers** — `nosniff`, `DENY` framing, `no-referrer`, a strict
   CSP, and HSTS over HTTPS. Defined last among the `@app.middleware` helpers so
   it covers redirects and short-circuit `401`/`403`/`413` responses.
3. **Auth gate** — public paths pass; unauthenticated `/api/*` gets JSON `401`;
   other paths redirect to `/login`. `/ws` authenticates itself because
   WebSockets bypass HTTP middleware.
4. **CSRF origin guard** — state-changing requests carrying an `Origin` must
   match `Host`.
5. **Request size guard** — rejects oversized bodies before multipart parsing.
6. **No-stale-cache** — HTML/CSS/JS get `Cache-Control: no-cache`. Generated
   HLS segments set their own immutable one-year cache header and are skipped.

Auth is enabled by default and fails fast when no password is configured.
`MATSTAT_AUTH=off` disables the gate entirely and is for trusted machines only.

## Job lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Route
    participant J as JobManager
    participant W as Worker thread
    participant F as ffmpeg
    B->>A: POST /api/tag
    A->>J: submit("tag", fn)
    J-->>B: {"job_id": "..."}
    J->>W: run fn(JobContext)
    W->>F: run_ffmpeg(..., cancel_event)
    W-->>J: ctx.report(progress, message)
    J-->>B: WS job_progress
    W-->>J: result
    J-->>B: WS job_finished
    B->>A: GET /api/jobs/{id}
    A-->>B: Job snapshot
```

`JobManager` is a queue served by four **daemon** worker threads. Each job gets a
`JobContext` for progress (`ctx.report`) and cancellation
(`ctx.cancelled`, `ctx.cancel_event`). Job state is an immutable dataclass
snapshot replaced under a lock. Finished jobs are pruned after five minutes.

Cancellation is cooperative. ffmpeg jobs pass `ctx.cancel_event` into
`run_ffmpeg`, so a cancel request terminates the child process instead of
merely relabeling the job. Files written by a cancelled job are cleaned up by
the job body where it matters (for example, clip work directories).

Because everything is in memory, MatStat must run as **one process**. Do not add
uvicorn workers; jobs, sessions, cancellation, and in-flight transcodes assume a
single address space.

Shutdown is bounded and cannot leave the shell waiting. On `SIGTERM`/`SIGINT`
the lifespan sets every cancel event, drops queued jobs, kills tracked child
processes, then waits up to `MATSTAT_SHUTDOWN_GRACE` (default 10 s) for running
jobs to return. Jobs still running at the deadline are abandoned by name in the
log; their worker threads are daemons, so they cannot block interpreter exit.
A watchdog forces `os._exit` at grace plus five seconds. The `/ws` handler races
its event queue against `websocket.receive()` so a closed tab (or uvicorn's
shutdown close) always ends the handler task; without that race uvicorn's
graceful shutdown waits on it forever. The launcher passes
`--timeout-graceful-shutdown 10` as a backstop, and `uvicorn` records propagate
to `MatStat.log` so shutdown diagnostics are visible there.

Child processes are tracked in `scripts/processes.py`. Any tool started by the
app goes through `run_tracked` (short ffprobe/mkvmerge/mkvpropedit calls) or
`run_ffmpeg` (transcodes, HLS, clips), which register the `Popen` and start it
in its own session so shutdown can kill the whole process group. Do not call
`subprocess` from a route or helper directly.

## ffmpeg and HLS previews

`scripts/web/ffmpeg.py` is the only place that shells out. `run_ffmpeg` is
blocking, logs stderr, supports cancellation, and returns an `FfmpegResult`.
Never call `subprocess` from a route.

`transcode.py` builds progressive HLS previews in `tmp/preview/`:

1. `prepare_hls` creates the workspace and removes stale segments.
2. A `transcode` job writes `prog.m3u8` and `seg_NNNNN.ts`.
3. The first request returns the playlist URL immediately; playback starts when
   the first segment exists.
4. In-flight transcodes are deduplicated with a locked map so two concurrent
   requests cannot wipe the workspace.

Previews are disposable. Deleting a video purges its preview; stale directories
are safe to remove. Segments live in a per-source-identity directory and are
served with a one-year `immutable` cache header, so the browser reuses them
across playlist polls and a re-opened preview.

## Domain layer

- **Configs** — `LoadAppConfig`/`SaveAppConfig` and `LoadRoster`/`SaveRoster`
  read and write `cfg/config.json` and `cfg/Wrestlers.json`. Unknown or invalid
  values fall back to defaults where safe; writes are atomic and keep a backup.
- **Tagging metadata** — `ChapterSequence`, `BuildTieEntry`, `BuildTagTitle`,
  and `ParseTaggedName` are the single source of truth for chapter text and the
  `wrestler / opponent (W)` title format.
- **Compiled-data store** — `scripts/storage.py` defines the SQLite schema
  (`wrestlers`, `sequences`, `compile_runs`), converts between `SequenceRow`
  objects and typed frames, and owns the single write transaction used by
  compilation. Stored points are trusted on load; only legacy 9-column CSV rows
  imported through the parsing helper are recomputed. Frame columns and
  semantics still come from the `COL_*` constants.
  Use `storage.load_frames(names)` when a request needs several wrestlers: it
  reads all of them in one snapshot and one joined query. `load_wrestler_frame`
  and `load_all_frames` are thin wrappers around it, so there is only one load
  path to reason about.
- **Caches** — the audit listing caches each video's probe per
  `(path, mtime, size)` and prunes entries for files it no longer sees; Pattern
  Map and Trends cache their figures against `storage.database_identity()` (main
  DB plus `-wal`) and, for Pattern Map, the roster mtime. Any compile or roster
  edit changes the key, so no request has to invalidate these caches by hand.
- **Scoring** — `CalculateNetPoints`, `AdjustedNetPoints`, and the active
  ruleset produce per-sequence points. Changing a ruleset never rewrites stored
  rows; the manifest (and the latest `compile_runs` row) exposes the mismatch as
  `stale`.
- **Conflicts** — `ValidateMatchOutcomes` aborts a tabulation that would flip a
  recorded result. `POST /api/compile-stats {"force": true}` is the explicit
  override.

### Querying

Every filter path goes through `scripts/web/query.py`:

```python
QuerySpec(**body) → apply_query(df, spec, wrestler)
```

`QuerySpec` forbids unknown fields, so retired shapes fail with `422` instead of
being ignored. `apply_query` delegates to `QueryBuilder`; with `origins` set it
returns exactly those rows in order. Search, export, find, reels, and PCA reels
all share it, which is what keeps their results consistent.

## Frontend

The SPA is plain ES modules — no framework, no bundler.

- `index.html` holds the tab buttons, one `#<tab>-root` per tab, and the config
  dialog. `app.py` strips the log and logout markup when those features are
  disabled.
- `app.js` boots the app, handles tab switching, owns the config dialog, and
  keeps the ruleset provenance banner in sync. Tabs are registered in
  `TAB_MOUNTS` and mounted the first time they are shown (`ensureTabMounted`);
  `initTabs` runs after the auth-redirect fetch wrapper is installed and mounts
  the initially visible tab.
- `components.js` holds shared widgets: `el()`, `queryPanel()`, `checkList()`,
  `filterList()`, `configCombo()`, `videoPlayer()`, `fetchJson()`,
  `loadConfig()`, `pollJob()`, `ensurePlotly()`, `ensureHls()`, and
  `showToast()`. Build DOM with `el()`; do not hand-write HTML.
  `loadConfig()` memoizes the single `/api/config` fetch for every tab, and
  `invalidateConfig()` (called after a config save) drops it.
- `tabs/*.js` each export a `mount*(root)` function and own a state object.
  They load options and configs on mount and listen for the
  `configs-updated` window event.
- `pollJob()` resolves from `job_progress`/`job_finished` WebSocket events and
  falls back to a 5 s HTTP poll, so a background job no longer polls every
  400 ms. It returns via `onWs` handlers that it unsubscribes on settle.
- `ws.js` maintains the WebSocket and renders the optional log dock.
  `onWs(type, handler)` returns an unsubscribe function; `offWs` removes a
  handler explicitly.

### Theming and accessibility

`css/themes.css` owns colour. Each theme is one `:root[data-theme="<id>"]` block
that defines the same custom properties: surfaces (`--bg`, `--bg-raised`,
`--bg-input`), `--border`, `--text`/`--text-dim`, `--accent`/`--accent-hover`/
`--accent-soft`, and the status colours plus their matching on-colours
(`--on-accent`, `--on-success`, `--on-warning`, `--on-error`). `app.css` never
hardcodes a palette colour for UI chrome, so a new theme needs no component
changes; `::selection`, `accent-color`, focus rings, segmented controls, active
list rows, and the connection badge all derive from the tokens.

`js/themes.js` exports the ordered `THEMES` list (the Config Editor dropdown is
built from it), `currentTheme()`/`applyTheme()`, and `defaultTheme()`.
`theme-init.js` is a classic script loaded in `<head>` on both `index.html` and
`login.html`; it sets `data-theme` before first paint to avoid a flash. The
choice is stored in `localStorage["matstat-theme"]` and is never sent to the
server. With nothing saved, `defaultTheme()` follows the OS: High Contrast when
`(prefers-contrast: more)` matches, otherwise Catppuccin Mocha or Latte by
`(prefers-color-scheme)`. `initTheme()` subscribes to both media queries and to
the `storage` event, applies changes immediately, and broadcasts
`theme-changed` so Plotly charts re-render (Plotly bakes colours into SVG at
draw time, so `stylePlotLayout()` re-reads the tokens).

Keep both High Contrast palettes at or above the targets enforced by
`tests/test_theme_contrast.py`: 7:1 for body text and 4.5:1 for every status and
on-colour pair. The test parses `themes.css` directly, so renaming a token or
adding a theme without its on-colours fails fast.

Tab ids:

| Tab | `data-tab` | Root | Module |
| --- | --- | --- | --- |
| Log Match | `tag-film` | `#tag-film-root` | `tabs/tag_film.js` |
| Tabulate & Report | `team-eval` | `#team-eval-root` | `tabs/team_eval.js` |
| Combine Clips | `combine-clips` | `#combine-clips-root` | `tabs/combine_clips.js` |
| Search | `search` | `#search-root` | `tabs/search.js` |
| Pattern Map | `pca` | `#pca-root` | `tabs/pca.js` |
| Trends | `trend` | `#trend-root` | `tabs/trend.js` |
| Review & Fix | `audit` | `#audit-root` | `tabs/audit.js` |

Plotly and hls.js are vendored under `static/vendor/`; the CSP forbids
third-party scripts. They are loaded on demand (`ensurePlotly()` /
`ensureHls()`), not from `index.html`, so the initial page load only fetches the
SPA shell. `ensurePlotly` tries the vendored copy first and falls back to the
CDN, which is the one intentional third-party fetch; if an operator needs an
air-gapped install, keep the vendored file present. Inline styles are allowed
because Plotly injects them. Versions, upstream URLs, hashes, and the update
procedure live in `scripts/web/static/vendor/README.md`.

## Tests

```bash
pytest                 # fast suite; browser tests excluded
pytest -m browser      # Playwright + axe UI suite

# Advisory hints; CI reports but does not fail on them
ruff check scripts tests
nixfmt --check flake.nix nix/*.nix
```

Both are clean on the current tree. `ruff.toml` only selects the `E4`/`E7`/`E9`/`F`
rules and disables `E402` for `scripts/web/app.py` (it `chdir`s before importing
the data layer) and `tests/conftest.py` (path shim plus shared fixture class).
Keep new Nix code `nixfmt`-clean; it is a layout-only formatter, so a large
reformat diff is safe to review with `git diff -w`.

- `tests/conftest.py` provides the `client` fixture and a shared `FakeContext`
  that stands in for `JobContext`.
- Web tests monkeypatch `MATSTAT_ROOT` at a temp tree, so they never touch real
  `vids/`, `stats/`, or `cfg/`.
- `test_web_*` files map roughly one-to-one to `scripts/web/*.py`.
- `test_browser_smoke.py` launches uvicorn against a synthetic data tree and
  runs the UI. `axe` checks skip when `axe-playwright-python` is absent.
- File logging is redirected to a per-run temp directory, so tests never append
  to the repository's `MatStat.log`.

Every test file starts with the path shim:

```python
import sys
from pathlib import Path
sys.path.append(str(Path(__file__).parent.parent))
```

Use `monkeypatch`, not `pytest-mock`. Prefer the shared fixtures over ad-hoc
temp directories.

## Deployment packaging

The flake is the only supported deployment path. Its outputs are the contract
between the application and the host:

- `packages.default` / `packages.matstat` — the runnable package.
- `apps.default` — `nix run .#`; the launcher defaults `MATSTAT_ROOT` to the
  current directory.
- `nixosModules.default` — the systemd service, data seeding, and optional
  Caddy virtual host.
- `checks.package` / `checks.tests` — the fast pytest suite runs against the
  packaged source in the sandbox.
- `checks.compat` — evaluates an old-style `services.matstat` config plus the
  Caddy/`passwordFile` path and fails if a default, service environment key, or
  the `ExecStart` wiring changed.
- `devShells.default` — development and browser-test environment.

CI (`.github/workflows/ci.yml`) runs `nix flake check` on Linux for every pull
request and push to `main`, with the Nix store restored from the GitHub Actions
cache.

`nix/package.nix` copies only the git-tracked `scripts/`, `cfg/`, and `VERSION`
trees into the store. That is deliberate: untracked real rosters
(`cfg/Wrestlers.json`) and media must never enter a deployment. The launcher
embeds `PYTHONPATH` and adds `--proxy-headers --forwarded-allow-ips`, and reads
`MATSTAT_HOST`, `MATSTAT_PORT`, `MATSTAT_ROOT`, and
`MATSTAT_FORWARDED_ALLOW_IPS`.

The top-level `VERSION` file is the single source of truth. `nix/package.nix`
uses it for the derivation name and `scripts/web/app.py` reads the same file for
the FastAPI `version` field, so a release cannot report one version and install
another.

Because the flake source is git-based, stage new or changed files before
`nix build` or `nix flake check`; otherwise the build still sees the previous
tracked revision. Run the packaged binary from a neutral working directory when
smoke-testing, since a repository cwd shadows the store `PYTHONPATH` with the
local `scripts/` tree.

`nix/module.nix` owns the production contract: it creates `stateDir`, seeds
packaged `cfg/` files only when absent, runs the app as a dedicated user with
`ProtectSystem = "strict"` and a single writable data root, and passes the
upload/proxy knobs through the environment. The module always runs one process;
do not add workers. Install steps, the full option reference, and the
environment-variable table live in [[Deployment]].

### Platforms and releases

`supportedSystems` declares `x86_64-linux`, `aarch64-linux`, `x86_64-darwin`, and
`aarch64-darwin`. CI verifies the Linux package, tests, and module compatibility;
the NixOS module is Linux-only, and macOS is declared but not CI-verified, so do
not present it as supported until a macOS check exists.

To release, bump `VERSION`, move the `Unreleased` notes in `CHANGELOG.md` into a
dated section, and tag the merge commit `vMAJOR.MINOR.PATCH`. A `nixpkgs` channel
bump stays a separate change. CI runs `nix flake check` on pull requests and
pushes to `main`; `ruff` and `nixfmt` are advisory and never gate a merge.

### Compatibility policy

Flake outputs, `services.matstat.*` options, the `MATSTAT_*` environment
variables, the package layout, and the `stateDir` layout are public interfaces.
An upgrade should work without editing `configuration.nix`:

- New options always ship with a default that preserves current behavior; none
  are required.
- Renames keep the old option as a deprecated alias that warns for at least one
  release. Old `MATSTAT_*` names stay readable by the app during the same
  window.
- Types may be widened, never narrowed, and existing defaults do not change
  without a documented migration.
- The module only ever adds missing directories and missing default config; it
  never overwrites, moves, or deletes existing data.
- Breaking changes are rare, approved deliberately, and documented in
  [[Deployment]] (and [[Troubleshooting]] when you must act). The `nixpkgs`
  channel is bumped in its own change, separate from feature work.

`checks.compat` runs on every `nix flake check` and CI pass, so a removed
option, changed default, or altered service environment fails before release.

## Related

- [[API Reference]] — routes, models, job shapes.
- [[Operations]] — probes, logs, backups, upgrades.
- [[Glossary]] — domain terms.
- [[Mathematics]] — the statistics implemented in `helpers.py`.
