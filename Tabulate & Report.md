# Tabulate & Report

**Tabulate & Report** has two cards. The first rebuilds the compiled-data
database from every tagged video. The second builds the multi-sheet Excel
workbook from that database. Run them in that order.

> **Audience:** Coaches and data-entry users.

![Tabulate & Report after compiling six matches and generating a workbook](images/tabulate-report.png)

## Why tabulate?

Tagging stores data in video chapters. Analysis needs rows. Tabulation reads each
tagged video's title and chapters, enriches every sequence with match result,
match date, net points, and adjusted net points, then stores the rows in one
SQLite database per installation.

```mermaid
flowchart LR
    V[Tagged videos] --> P[Parse title + chapters]
    P --> S[Split by wrestler]
    S --> D[Dual mode?<br/>swap perspective]
    D --> E[Enrich points + date + result]
    E --> C[(stats/wrestler_data/matstat.db)]
    C --> R[Team_Stats workbook]
```

## Card 1 — Tabulate Sequences

1. Click **Tabulate All Logged Matches**.
2. Watch progress and the per-wrestler result list.
3. Read the status:
   - `Complete. N videos processed.` — success.
   - `No logged matches found.` — `vids/taged/` is empty.
4. Review the **Tabulation Errors** block if present. Errors name the file that
   failed and do not silently disappear.

**Cancel** requests cancellation. A cancelled run writes no rows: the database
keeps the previous successful compile.

### What gets included

- Every non-hidden file in `vids/taged/`.
- The title is parsed into main wrestler, optional opponent, and result.
- In dual mode, each sequence is also perspective-swapped and added to the
  opponent's rows **when the opponent is in the roster**.
- A wrestler named in a video but absent from `cfg/Wrestlers.json` is skipped
  with a warning; existing data for that name is preserved.

### Conflict protection

Before committing, MatStat compares existing rows with the new results. If an
existing row contradicts the new match result for the same match, tabulation
aborts and reports a `MatchOutcomeConflictError` rather than silently flipping a
`W` to an `L`. Fix the tagged video in [[Review & Fix]], then re-tabulate.

The API exposes a `force` flag (`POST /api/compile-stats {"force": true}`) for
deliberate overrides; the UI always runs the safe path.

### Ruleset provenance

Tabulation records the active ruleset name and hash in the database (and in
`stats/wrestler_data/manifest.json`). If you later change the active ruleset, the
header banner warns that compiled data is stale. **Stored points are not
rewritten**; re-tabulate to apply the new ruleset.

## Card 2 — Generate Report

1. Click **Generate Report**.
2. Wait for `Report generated: Team_Stats_<timestamp>.xlsx`.
3. Click **Download …** to save the workbook. A **Download latest report** link
   also appears for the current `Team_Stats_latest.xlsx`.

The freshness line shows when the latest report was generated, how many
wrestlers it contains, and which ruleset was active.

Reports are written to `stats/reports/` with a timestamp, and
`Team_Stats_latest.xlsx` is a symlink to the newest successful workbook. If a
sheet fails, the run is **partial**, the previous report is kept, and the failed
sheets are listed. Cancelling also keeps the previous report.

## Workbook contents

| Sheet | Contents |
| --- | --- |
| **Read Me** | Generated-at timestamp, app version, active ruleset and hash, pin bonus, wrestler/match counts, date range, source wrestlers, and column definitions. |
| **Team Summary** | One row per wrestler: matches, net and adjusted points per match, attacks/defenses per match, pins, times pinned, plus population z-scores, and a **Team Mean** row. |
| **Match Outcomes** | Matches, W/L, unrecorded, recorded, win rate, pins by the wrestler, and times the wrestler was pinned. |
| **`<Wrestler>`** | One sheet per wrestler with the Initiation, Rates, Defense, and related report blocks. |

Column meanings are defined in [[Mathematics]]. The **Read Me** sheet repeats
the short definitions so a workbook is self-describing when shared.

### Freshness and scope

- The workbook covers the **full roster** by default. Team/date/result scope
  filters are not applied at generation time; filter the sheet or use
  [[Search]] for a scoped view.
- `GET /api/reports/latest` returns the metadata shown in the freshness line.
- `GET /api/reports/{file}` downloads a workbook; `Team_Stats_latest.xlsx` is a
  valid target.

## Recommended routine

After every practice or dual:

1. Tag the new matches in [[Log Match]].
2. **Tabulate All Logged Matches**.
3. **Generate Report**.
4. Spot-check **Read Me** for the expected ruleset and date range.
5. Download or archive the workbook if it is going into a report.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| "No logged matches found." | `vids/taged/` is empty; log a match first. |
| "No wrestler data files found…" | You clicked **Generate Report** before a successful tabulation. |
| A wrestler shows `0 sequences (nothing stored)` | No tagged video maps to that roster name. Check spelling and the video title. |
| Tabulation aborts with a conflict | Two videos disagree about a match result. Open [[Review & Fix]]. |
| Banner says compiled data uses another ruleset | Expected after a ruleset change; re-tabulate to apply it. |
| Report is "incomplete; previous report kept" | One or more sheets failed. Read the errors, fix the source data, and regenerate. |
| Report shows old dates after tagging | You did not re-tabulate, or you are looking at an older timestamped file. |

---

Next: [[Search]] to query the compiled rows, or [[Combine Clips]] to cut film.
