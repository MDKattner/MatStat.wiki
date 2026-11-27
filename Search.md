# Search

**Search** finds exchanges across one or more wrestlers. It lists what matched,
plays a matched exchange in place, and can save the results as a spreadsheet.

> **Who this page is for:** coaches and data-entry staff.

![Search results for one wrestler, with a sequence previewing in the player](images/search.png)

## Before you search

Search works from tabulated results, not from the film. If you have just logged
or corrected a match, run **Tabulate All Logged Matches** in
[[Tabulate & Report]] first.

The wrestler list comes from your roster. A wrestler with no tabulated matches
will appear but return nothing.

## Filters

The filter panel is shared with [[Combine Clips]], so the controls work the same
on both pages.

| Control | What it does |
| --- | --- |
| **Wrestlers:** | One or more athletes. The team dropdown narrows the checkbox list. Search needs at least one. |
| **Attack/Defense:** | `All`, `Attacking`, or `Defending`. |
| **Tie Up:** | The main wrestler's starting position. Must match exactly. |
| **Team Move:** | Part of a move name used by the main wrestler. |
| **Opponent Move:** | Part of a move name used by the opponent. |
| **Min Adj. Pts / Max Adj. Pts:** | An optional range of adjusted points. Leave a box empty for no limit on that end. |

Move filters match part of a name, so `double` also finds `blast double`. Tie
filters are exact, so `collar tie` will not find `collar tie (left)`.

## Run a search

1. Select at least one wrestler.
2. Set any filters you need.
3. Click **Search**.

The status line reports `Found N match(es)` or `No matches found.` Each result
row looks like this:

```text
Alex Carter | demo_alex_vs_jordan.mkv [0:06-0:12] A | collar tie | double | +3 pts | W
```

| Part | Meaning |
| --- | --- |
| Wrestler | Whose result matched |
| Video | The match film |
| `[start-end]` | The exchange's time range |
| `A` / `D` | Attacking / defending |
| Tie-up | The main wrestler's starting position |
| Moves | The first three moves by the main wrestler |
| Points | Adjusted net points |
| Result | `W`, `L`, or blank |

Click any row to open that match in the player and jump to the start of the
exchange. Rows from a different film reload the player automatically.

## Save the results as CSV

1. Run the search you want.
2. Click **Export CSV**.

The file is called `search_results.csv`. It contains the wrestler, the video, the
time range, attacking or defending, the tie-up, both move lists, and adjusted
points.

The export repeats the filters you currently have set, so check the panel before
clicking. If you changed a filter after searching, the file will follow the new
filter rather than the list on screen.

## Ways to search

- **Find a position:** leave the moves blank, set only **Tie Up:**, and read
  down the list.
- **Find a technique:** put part of the name in **Team Move:**, such as `double`.
- **Find scoring exchanges:** set **Min Adj. Pts** to `1` or higher.
- **Compare athletes:** select several wrestlers. Every row still names the
  wrestler it belongs to.
- **Turn a search into film:** [[Combine Clips]] uses the same filters. Use
  **Find Clips** there when you want a reel rather than a table.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "Select at least one wrestler." | Tick at least one box. |
| A wrestler is missing from the list | Add them in the [[Configuration Editor]] and reload. |
| No results for a match you know exists | Clear the filters and try again. Ties must match exactly. |
| "Run a search first." when exporting | Run a search before clicking **Export CSV**. |
| The preview starts in the wrong place | Check the time range on the row you clicked. |
| Results do not change after editing a match | Tabulate again. Search reads the tabulated results, not the film. |

---

Next: [[Combine Clips]], [[Pattern Map]], or [[Trends]].
