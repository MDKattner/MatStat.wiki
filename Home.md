# MatStat Wiki

MatStat is a Python 3.13 suite for the statistical analysis of **folkstyle
wrestling film**. You upload match video, log each scoring sequence with its
tie-up, moves, and scorebook outcome, and MatStat compiles that into per-wrestler
sequence data, Excel reports, searchable film, and move/position-specific
highlight reels.

The whole product is a single-tenant FastAPI web app. One instance serves one
coaching staff, keeps its data in one directory, and is reached through a
browser over HTTPS.

## Choose your path

| I want to… | Start here |
| --- | --- |
| Learn the app and tag my first match | [[Getting Started]] |
| Look up a term ("tie-up", "adjusted points", "origin") | [[Glossary]] |
| Log a match, tabulate, report, or cut film | [[User Manual]] |
| Install or upgrade a server | [[Deployment]] |
| Run, back up, or monitor an instance | [[Operations]] |
| Fix something that is broken | [[Troubleshooting]] |
| Call the HTTP API | [[API Reference]] |
| Work on the code | [[Developer Guide]] |
| Understand the statistics | [[Mathematics]] |

## How the pieces fit

```mermaid
flowchart LR
    A[Upload video] --> B[Log Match<br/>tag sequences]
    B --> C[(Tagged video<br/>chapter metadata)]
    C --> D[Tabulate & Report]
    D --> E[(compiled database)]
    E --> F[Search]
    E --> G[Pattern Map]
    E --> H[Trends]
    E --> I[Combine Clips]
    C --> J[Review & Fix]
    E --> J
    F --> I
    G --> I
    D --> K[(Team_Stats.xlsx)]
```

The **tagged video is the source of truth**. Logging writes chapter metadata
into an MKV; tabulation reads those chapters back into rows in a local SQLite
database; search, pattern maps, trends, and reels all read that compiled
database. Editing a match means re-logging the video, then re-tabulating.

## The interface at a glance

| Tab | What it does | Guide |
| --- | --- | --- |
| **Log Match** | Upload video and log attacking/defending sequences | [[Log Match]] |
| **Tabulate & Report** | Compile rows into the database and build the Excel workbook | [[Tabulate & Report]] |
| **Combine Clips** | Find sequences and cut a highlight reel | [[Combine Clips]] |
| **Search** | Filter sequences and export CSV | [[Search]] |
| **Pattern Map** | PCA scatter of offensive/defensive move profiles | [[Pattern Map]] |
| **Trends** | Per-match points over a season | [[Trends]] |
| **Review & Fix** | Edit a logged match and re-embed metadata | [[Review & Fix]] |
| **Config Editor** (gear icon) | Moves, ties, wrestlers, teams, rulesets | [[Configuration Editor]] |

## Conventions used in this wiki

- **Data root** — the directory holding `cfg/`, `vids/`, `stats/`, and `tmp/`.
  Every path in the app is relative to it. Deployments set `MATSTAT_ROOT`; the
  NixOS module defaults it to `/var/lib/matstat`.
- **Synthetic examples** — screenshots use a fabricated six-wrestler roster
  (Falcons, Bears, Wolves) and test-pattern video. No real athlete data appears
  in this wiki.
- **Commands** — shell snippets assume you are in the repository root unless a
  step says otherwise. Deployment snippets show both the NixOS module and a
  plain systemd host.

## Development and deployment

- Development uses the flake dev shell: `nix develop`, then
  `MATSTAT_AUTH=off uvicorn scripts.web.app:app --reload --timeout-graceful-shutdown 10`.
- Deployment is the `nixosModules.default` NixOS module or `nix build .#default`
  plus your own service manager. There is no OCI image.
- MatStat always runs as **one process**. Jobs, cancellation, sessions, and
  in-flight transcodes live in memory.

See [[Deployment]] for the install paths and [[Developer Guide]] for the module
layout, job system, and test suite.

---

> This wiki is versioned as a git submodule at `wiki/` in the MatStat repository.
> Clone with `git submodule update --init`; changes are published to the wiki's
> `master` branch.
