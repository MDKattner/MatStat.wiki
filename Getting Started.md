# Getting Started

This page takes you from a clean checkout to your first tagged match and report.
It assumes you are a coach or data-entry user; server installation lives in
[[Deployment]].

## 1. Start the app

### From a development checkout

```bash
nix develop
MATSTAT_AUTH=off uvicorn scripts.web.app:app --reload --timeout-graceful-shutdown 10
```

Open <http://127.0.0.1:8000>. `MATSTAT_AUTH=off` is only appropriate on a
trusted machine or LAN: it disables the login page entirely.

With authentication on — the production default — set a password instead:

```bash
MATSTAT_PASSWORD='a strong password' uvicorn scripts.web.app:app --timeout-graceful-shutdown 10
```

The server refuses to start when auth is enabled but no password is configured.
The default port is **8000**; change it with `--port` or `MATSTAT_PORT`.

### From a deployment

Use the URL your administrator gives you (for example
`https://matstat.example.com`) and sign in with the staff password. See
[[Deployment]] for the NixOS module and [[Operations]] for probes, logs, and
backups.

## 2. Know your data root

MatStat `chdir`s into the data root before resolving paths. Everything the app
writes lives under it:

```text
<data root>/
├── cfg/
│   ├── config.json        # moves, ties, rulesets, active ruleset
│   └── Wrestlers.json     # roster + team membership (PII; never commit)
├── vids/
│   ├── untaged/           # uploads waiting to be logged
│   ├── taged/             # tagged source of truth (.mkv)
│   └── clips/             # generated reels
├── stats/
│   ├── wrestler_data/     # matstat.db (compiled rows) + manifest.json
│   └── reports/           # Team_Stats_*.xlsx + latest symlink
├── tmp/                   # preview transcodes (disposable)
└── MatStat.log
```

If the app starts but every list is empty, check `MATSTAT_ROOT` first — you are
probably looking at a different data root. See [[Troubleshooting]].

## 3. Set up the roster and vocabulary

Open the **Config Editor** with the gear icon in the header. Before logging a
match you need at least:

1. **Wrestlers** — the athletes you will log.
2. **Teams** — optional, used to filter wrestler lists and group reports.
3. **Moves** and **Ties** — the vocabulary that appears in the tagging panels.
4. **Ruleset outcomes** — score codes and their point values.

The shipped `cfg/config.json` already contains a full Folkstyle move list, tie
list, and ruleset. Add or rename entries only if your staff uses different
wording. See [[Configuration Editor]] for the full walkthrough.

```mermaid
flowchart LR
    A[Configure roster] --> B[Upload video]
    B --> C[Log sequences]
    C --> D[Finish & Log Match]
    D --> E[Tabulate]
    E --> F[Generate Report]
```

## 4. Upload a match

1. Open **Log Match**.
2. Click **Upload** or drop one or more video files onto the upload row.
3. Wait for the per-file result. Duplicate names are reported as conflicts and
   are not overwritten.

Supported extensions are `.mkv`, `.mp4`, `.mov`, `.webm`, and `.m4v`. Uploads
must pass an `ffprobe` check, so a renamed non-video file is rejected. The
server also enforces per-file, per-request, file-count, and free-space limits;
see [[Deployment]] for the knobs.

## 5. Log your first match

The short version:

1. Select the uploaded video in the left-hand list.
2. Pick the **Main Wrestler**; optionally pick an **Opponent**.
3. Set **Result** and **Match date**.
4. Play the video. For each scoring sequence:
   - press **S** to mark the start and **E** to mark the end (or type times),
   - choose **Attacking** or **Defending**,
   - pick the **Tie/Position**, moves, and scorebook codes,
   - press **Enter** or click **Add Sequence**, review the chapter, then click
     **New Sequence**.
5. When the match is done, click **Finish & Log Match**.

That writes a tagged MKV into `vids/taged/` with chapter metadata. The full
walkthrough, dual-wrestler rules, and time constraints are in [[Log Match]].

> Sequences cannot overlap or run backwards. The start of a new sequence must
> be at or after the end of the previous one.

## 6. Compile and report

1. Open **Tabulate & Report**.
2. Click **Tabulate All Logged Matches** and wait for
   `Complete. N videos processed.`
3. Click **Generate Report** and wait for `Report generated: …`.
4. Download the workbook with **Download latest report**.

The report has a **Read Me** sheet (provenance), **Team Summary**, **Match
Outcomes**, and one sheet per wrestler. Details and sheet columns are in
[[Tabulate & Report]].

## 7. Explore the film

Once compiled data exists, the analysis tabs come alive:

- **Search** — filter by wrestler, position, move, result, date, or points;
  click a row to preview the sequence; export CSV.
- **Combine Clips** — turn the same filters into a highlight reel.
- **Pattern Map** — compare move profiles with PCA.
- **Trends** — chart per-match points across a season.
- **Review & Fix** — correct a logged match and re-tabulate.

## First-run checklist

- [ ] App reachable and `/readyz` returns `200`.
- [ ] Roster names and teams match your staff's spelling.
- [ ] Move and tie vocabulary is complete enough to log a match.
- [ ] Active ruleset is the one your league uses.
- [ ] Tagged videos land in `vids/taged/` and playback works.
- [ ] Tabulation stores rows for every wrestler with logged matches.
- [ ] Report download succeeds and the **Read Me** sheet shows the expected
      ruleset and date range.
- [ ] A backup of `cfg/` and `stats/` exists.

Next: [[Log Match]].
