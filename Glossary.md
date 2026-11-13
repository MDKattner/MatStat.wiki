# Glossary

Terms below use MatStat's meaning, which sometimes differs from everyday
wrestling usage. Each entry links to the page that explains the workflow.

## Film and files

| Term | Meaning |
| --- | --- |
| **Data root** | The directory containing `cfg/`, `vids/`, `stats/`, and `tmp/`. Set by `MATSTAT_ROOT`; the NixOS module calls it `stateDir`. |
| **Untagged video** | An uploaded file in `vids/untaged/`. It has no MatStat metadata yet. |
| **Tagged video** | A file in `vids/taged/`. Logging wrote chapter metadata into it; it is the source of truth for that match. |
| **Chapter** | An MKV chapter covering one sequence. MatStat also inserts filler chapters so the timeline has no gaps. |
| **Origin** | A row identifier shaped `video.mkv:chapter-index`, e.g. `demo_alex_vs_jordan.mkv:7`. Origins are used to pin an exact result set for export or reel generation. |
| **Reel** | A generated highlight video in `vids/clips/`, named `<base>_<timestamp>.mkv`. |
| **Latest pointer** | A symlink named `<base>_latest.mkv` pointing at the newest successful reel version. |
| **Preview** | A progressive HLS transcode under `tmp/preview/`. Previews are disposable and rebuilt on demand. |

## One match, one sequence

A **match** is one tagged video for one main wrestler (optionally with an
opponent in dual mode). A **sequence** is a scored slice of that match: a start
time, an end time, a position, moves by both wrestlers, and scorebook codes.

```mermaid
classDiagram
    class Match {
        filename
        main wrestler
        optional opponent
        W / L / blank
        YYYY-MM-DD
    }
    class Sequence {
        start_time seconds
        end_time seconds
        attacking bool
        tie_up
        opp_tie (dual only)
        team_moves list
        opponent_moves list
        team_scores list
        opponent_scores list
    }
    Match "1" --> "*" Sequence
```

| Term | Meaning |
| --- | --- |
| **Main wrestler** | The athlete whose perspective the match is logged from. Their tabulation goes into their compiled rows. |
| **Opponent** | The other athlete. Supplying one enables **dual-wrestler mode**. |
| **Dual-wrestler mode** | Logging both wrestlers in one pass. The video title becomes `main / opponent`, with `(W)` on the winner. |
| **Attacking** | The main wrestler is the aggressor in this sequence (shot, chain, finish). |
| **Defending** | The main wrestler is countering or escaping. |
| **Tie-up / position** | The starting position, e.g. `collar tie`, `underhook`, `front headlock`. In dual mode it is stored as `yours:theirs`. |
| **Move** | A technique from the configured move list, e.g. `double`, `sprawl`, `go behind`. Empty selections are stored as `nothing`. |
| **Scorebook code** | A ruleset outcome code, e.g. `T` (takedown), `E` (escape), `N2` (two nearfall), `PIN`. Empty selections are stored as `None`. |
| **Count / multiplicity** | A selected move or score can be logged more than once in one sequence with the count spinner. It is stored as repeated entries. |

## Scoring and data

| Term | Meaning |
| --- | --- |
| **Ruleset** | A named map of outcome code → points, plus `pin_points`. The default ruleset is **Folkstyle**. |
| **Active ruleset** | The ruleset selected in the Config Editor. It is used for new tabulations. |
| **Net points** | The sum of the main wrestler's scoring codes minus the opponent's, per sequence. |
| **Adjusted net points** | Net points plus situational adjustments such as the pin bonus. See [[Mathematics]]. |
| **Pin bonus** | Extra points added to the winner of a pin, configured per ruleset (`pin_points`, default 13). |
| **Compiled data** | Rows in `stats/wrestler_data/matstat.db`, one row per sequence per wrestler. Written by **Tabulate & Report**. |
| **Tabulate / compile** | Read every tagged video, parse chapters, and rebuild every wrestler's rows in the database. |
| **Stale** | The compiled manifest records a different ruleset hash than the active ruleset. A banner appears; stored points are **not** rewritten automatically. |
| **Provenance** | Metadata about when the report or compiled data was generated, with which ruleset and app version. |
| **Report** | `stats/reports/Team_Stats_<timestamp>.xlsx`, with `Team_Stats_latest.xlsx` as a symlink. |
| **Unrecorded** | A match with no `W`/`L` result. It is excluded from win-rate denominators. |

## Analysis and film

| Term | Meaning |
| --- | --- |
| **PCA** | Principal component analysis. **Pattern Map** projects move-count profiles into two dimensions. |
| **Offensive / defensive variance** | The share of variance explained by each axis of the Pattern Map. Shown in the status line. |
| **Scope** | Pattern Map population: `All`, `Team`, or `Wrestler`. |
| **Layout** | Pattern Map unit: one point per **match**, or one point per **sequence**. |
| **Rolling average window** | The number of matches averaged in the **Trends** line. |
| **Stream copy** | Cutting clips without re-encoding. Fast and lossless, but only valid when codecs are compatible. |

## Jobs and operations

| Term | Meaning |
| --- | --- |
| **Job** | A background task (tag, compile, report, reel, retag, PCA compile, preview transcode). Jobs run in a thread pool and expose progress over HTTP and WebSocket. |
| **Job status** | One of `queued`, `running`, `done`, `failed`, `cancelled`. Finished jobs are pruned after 5 minutes. |
| **Re-log / retag** | Rewrite a tagged video's metadata. Sequence-free edits use `mkvpropedit`; sequence edits rewrite the file with ffmpeg stream copy. |
| **Probe** | Public health endpoints: `/healthz` (liveness) and `/readyz` (data root, config, ffmpeg). |
| **Session** | A single active login cookie. A second login is rejected until the first logs out or expires. |

---

See also: [[Getting Started]] for the first-run walkthrough, [[Mathematics]] for
the formulas, and [[API Reference]] for the exact field names.
