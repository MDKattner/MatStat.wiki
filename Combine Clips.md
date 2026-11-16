# Combine Clips

**Combine Clips** finds sequences with the shared query panel and cuts them into
a single highlight reel. It works for one wrestler at a time from the main
button, and for every selected wrestler with a batch job.

> **Audience:** Coaches and data-entry users.

![Combine Clips after finding double-leg sequences and generating a reel](images/combine-clips.png)

## Before you start

- Compiled data exists for the wrestlers you want. Run [[Tabulate & Report]]
  first.
- The tagged source videos are still in `vids/taged/`. Reels are cut from them;
  deleting a source video removes future clips for those rows.
- You have at least one **Tie Up**, **Team Move**, or **Opponent Move** filter
  set. Reel generation refuses an unfiltered "whole season" request.

## Workflow

```mermaid
flowchart LR
    A[Select wrestlers + filters] --> B[Find Clips]
    B --> C[Review matched sequences]
    C --> D[Generate Reel]
    D --> E[Play / Download / Delete]
    E --> F[Reel Versions list]
```

## 1. Select wrestlers and filters

The panel is the same one used by [[Search]]:

- **Wrestlers:** one or more athletes. The team dropdown narrows the list.
- **Attack/Defense:** `All`, `Attacking`, or `Defending`.
- **Tie Up:** exact main-wrestler position.
- **Team Move:** substring against main-wrestler moves.
- **Opponent Move:** substring against opponent moves.
- **Min Adj. Pts / Max Adj. Pts:** inclusive adjusted-points range; unbounded
  unless you enter a value.

## 2. Find clips

Click **Find Clips**. MatStat runs `POST /api/clips/find` and fills **Matched
Sequences** with rows such as:

```text
Alex Carter | demo_alex_vs_jordan.mkv [0:06-0:12] A | collar tie | double | +3 pts | W
```

The status reads `Found N matching sequence(s).` Click any row to preview that
exact sequence before committing to a reel. The count in the card legend is the
number of segments that will be extracted.

If nothing matches, the status names the wrestler and filter. Loosen the filter
or re-tabulate.

## 3. Generate a reel

Click **Generate Reel**.

- **One wrestler selected** — sends `POST /api/combine-clips` and builds one reel.
- **Two or more selected** — sends `POST /api/combine-clips/batch` and builds a
  reel per wrestler. The output lists `✓`/`✗` per athlete and a summary such as
  `Batch complete. 3 succeeded, 0 failed.`

The job extracts each matched sequence from its tagged source, concatenates the
segments, and writes the result to `vids/clips/`. Progress is reported per
segment. Cancelling the job stops extraction at the next segment.

### Output naming

```text
<Wrestler>_<FilterType>_<FilterItem>_<YYYYMMDD-HHMMSS>.mkv
```

`FilterType` is the first non-empty filter in this order: `Starting Tie`,
`Move Used`, `Move Defended`. For example:

```text
Alex_Carter_Move_Used_double_20261109-163919.mkv
```

Existing reels are never overwritten; a numeric suffix is added if two run in the
same second. On success MatStat also updates the **latest pointer**:

```text
<Wrestler>_<FilterType>_<FilterItem>_latest.mkv -> newest version
```

## 4. Play, download, delete

After a single reel:

- **Play Reel** streams the generated file through the same HLS player.
- **Download** saves the MKV.
- **Delete Reel** removes the file after confirmation.

For any generated reel, the **Reel Versions** panel groups files by base name and
marks the current one `(latest)`. Each version has **Play**, **Download**, and
**Delete**. Deleting a version leaves the other versions and the latest pointer
alone unless the pointer itself is removed.

## Stream copy vs. re-encode

The UI requests `use_stream_copy: true`. Extraction and concatenation then avoid
re-encoding, which is fast and lossless. If a source's codecs are incompatible
with the container, MatStat's ffmpeg pipeline may need to re-encode; the job
still produces a reel, but it takes longer. The API accepts
`use_stream_copy: false` when you need a normalized output.

## Batch reels

Batch mode is the fastest way to produce a film packet for a dual:

1. Select every wrestler on the team.
2. Set the shared filter, for example **Team Move:** `double`.
3. **Find Clips** to confirm the total.
4. **Generate Reel**.

Each wrestler gets an independent reel and independent latest pointer. One
athlete with no matching sequences fails only that athlete; the rest continue.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Select at least one wrestler." | Check a wrestler box. |
| Find returns no matches | Clear filters and retry; ties are exact, moves are substrings. |
| "Set a Tie Up, Team Move, or Opponent Move…" | Add at least one content filter. |
| "No compiled data for …" | Tabulate that wrestler's matches first. |
| Reel fails with "No clips were successfully extracted" | Source videos are missing from `vids/taged/`, or the time ranges are invalid. Re-tabulate. |
| Batch has partial failures | Read the per-wrestler `✗` line; usually no matching rows or missing compiled data. |
| Reel plays but the segment order looks wrong | Rows follow the query order; use a narrower filter or an origin-pinned API request to control order. |
| Disk fills up | Delete old reel versions; `tmp/clip_gen_*` is cleaned on success. See [[Operations]]. |

---

Next: [[Pattern Map]] or [[Trends]].
