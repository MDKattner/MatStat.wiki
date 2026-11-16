# Search

**Search** filters the compiled sequence rows across one or more wrestlers,
lists the matches, previews a sequence in place, and exports the current query
as CSV.

> **Audience:** Coaches and data-entry users.

![Search results for one wrestler, with a sequence previewing in the player](images/search.png)

## Before searching

Search reads `stats/wrestler_data/matstat.db`, not tagged videos. Run
**Tabulate All Logged Matches** in [[Tabulate & Report]] after logging or editing
matches. The wrestler list comes from `cfg/Wrestlers.json` (plus any compiled
names missing from the roster), so the selector is populated before the first
compile; a wrestler with no compiled rows simply returns no matches.

## Filters

The panel is shared with [[Combine Clips]], so the controls behave the same on
both pages.

| Control | Effect |
| --- | --- |
| **Wrestlers:** | One or more athletes. The team dropdown narrows the checkbox list. Empty selection is not allowed by Search. |
| **Attack/Defense:** | `All`, `Attacking`, or `Defending`. |
| **Tie Up:** | Exact tie/position match on the main wrestler's side. |
| **Team Move:** | Substring match against the main wrestler's moves by default. |
| **Opponent Move:** | Substring match against the opponent's moves. |
| **Min Adj. Pts / Max Adj. Pts:** | Inclusive range on adjusted net points (unbounded unless you enter a value). |

In dual-wrestler matches, `Tie Up:` filters the main wrestler's half of the
stored `yours:theirs` value. The API supports opponent tie, exact move matching,
date range, result, raw points, duration, sorting, pagination, and explicit
origins; the Search UI exposes the common subset. See [[API Reference]] for the
full `QuerySpec`.

## Run a search

1. Select at least one wrestler.
2. Set any filters.
3. Click **Search**.

The status line reports `Found N match(es)` or `No matches found.` Each result
row shows:

```text
Alex Carter | demo_alex_vs_jordan.mkv [0:06-0:12] A | collar tie | double | +3 pts | W
```

| Field | Meaning |
| --- | --- |
| Wrestler | Whose compiled row matched |
| Video | Source tagged file |
| `[start-end]` | Sequence time range |
| `A` / `D` | Attacking / defending |
| Tie-up | Main wrestler's starting position |
| Moves | First three main-wrestler moves |
| Points | Adjusted net points |
| Result | `W`, `L`, or blank |

Click a row to load the tagged video in the preview player and seek to the
sequence start. Rows from different videos swap the player source automatically.

## Export CSV

1. Run the search you want.
2. Click **Export CSV**.

The download is named `search_results.csv` and contains:

```text
wrestler,origin,video,start_time,end_time,attacking,tie_up,team_moves,opponent_moves,adjusted_net_points
```

Two details matter:

- Export **re-runs the current filters** against the server. If you change a
  filter after searching, the export reflects the new filter, not the old result
  list.
- `origin` is the stable row key (`video.mkv:chapter-index`). It is the safest
  column to join against another extract.

## Search strategy

- **Find a position:** leave moves blank and set only **Tie Up:**, then scan the
  list.
- **Find a technique:** set **Team Move:** to a substring such as `double`.
- **Find scoring runs:** narrow **Min Adj. Pts** to `1` or higher.
- **Compare athletes:** select several wrestlers; results are grouped by the
  order the server returns and include the wrestler name on every row.
- **Turn a search into film:** the same filters drive [[Combine Clips]]; use
  **Find Clips** there when you want the reel rather than the table.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Select at least one wrestler." | Check at least one box. |
| A wrestler is missing from the list | Check `cfg/Wrestlers.json`; the list is the roster plus compiled names. Tabulating does not add a name that is absent from both. |
| No results with an obviously valid match | Move filters are substrings but ties are exact. Clear filters and search again. |
| Export says "Run a search first." | Run a search before exporting. |
| Preview shows the wrong position | The preview seeks to the server's start time; confirm the row's time range. |
| Results do not change after editing a match | Re-tabulate; Search reads the compiled database, not videos. |

---

Next: [[Combine Clips]], [[Pattern Map]], or [[Trends]].
