# Combine Clips

**Combine Clips** finds exchanges that match your filters and cuts them into one
highlight reel. It works for a single wrestler, or for a whole team in one batch.

> **Who this page is for:** coaches and data-entry staff.

![Combine Clips after finding double-leg sequences and generating a reel](images/combine-clips.png)

## Before you start

- The wrestlers have tabulated results. Run [[Tabulate & Report]] first.
- Their film is still logged. Reels are cut from your logged matches, so
  deleting a match removes those exchanges from future reels.
- You have set at least one of **Tie Up**, **Team Move**, or **Opponent Move**.
  The app will not cut an unfiltered "whole season" reel.

## Choose wrestlers and filters

The panel is the same one used by [[Search]], so it behaves the same on both
pages:

- **Wrestlers:** one or more athletes. The team dropdown narrows the list.
- **Attack/Defense:** `All`, `Attacking`, or `Defending`.
- **Tie Up:** the main wrestler's starting position. Matches must be exact.
- **Team Move:** part of a move name used by the main wrestler.
- **Opponent Move:** part of a move name used by the opponent.
- **Min Adj. Pts / Max Adj. Pts:** an optional range of adjusted points.

## Find the clips

Click **Find Clips**. The **Matched Sequences** card fills with rows such as:

```text
Alex Carter | demo_alex_vs_jordan.mkv [0:06-0:12] A | collar tie | double | +3 pts | W
```

The status tells you how many exchanges were found. The number in the card
legend is the number of segments the reel will contain. Click a row to watch that
exchange before you commit to a reel.

If nothing matches, the status names the wrestler and filter. Loosen the filter,
or tabulate again if the match is new.

## Generate the reel

Click **Generate Reel**.

- **One wrestler selected** builds one reel.
- **Two or more selected** builds a reel per wrestler. The output lists each
  athlete with a tick or a cross and a summary such as
  `Batch complete. 3 succeeded, 0 failed.`

Progress is reported exchange by exchange. Cancelling stops at the next segment
and keeps the reels that are already finished.

### Reel names

Each reel is named after the wrestler, the filter that produced it, and the date
and time, for example
`Alex_Carter_Move_Used_double_20261109-163919.mkv`. Because the time is part of
the name, a new reel never overwrites an old one. The newest version of each reel
is marked **latest**.

## Play, download, delete

After a single reel:

- **Play Reel** opens it in the preview player.
- **Download** saves the file.
- **Delete Reel** removes it, after a confirmation.

The **Reel Versions** panel lists every version of every reel, grouped by name.
Each version has **Play**, **Download**, and **Delete**. Deleting one version
does not touch the others.

## Batch reels for a dual

1. Select every wrestler on the team.
2. Set the shared filter, for example **Team Move:** `double`.
3. Click **Find Clips** to check the total.
4. Click **Generate Reel**.

Each wrestler gets an independent reel. If one athlete has no matching
exchanges, only that athlete is marked failed; the rest still finish.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "Select at least one wrestler." | Tick a wrestler box. |
| Find returns no matches | Clear the filters and try again. Ties must match exactly; move filters match part of a name. |
| "Set a Tie Up, Team Move, or Opponent Move…" | Add at least one content filter. |
| "No compiled data for …" | Tabulate that wrestler's matches first. |
| "No clips were successfully extracted" | The source film is missing, or the time ranges no longer make sense. Tabulate again. |
| Part of a batch failed | Read the per-wrestler line. Usually that athlete has no matching exchanges or no tabulated data. |
| The segments are in an unexpected order | The reel follows the order of the matched list. Use a narrower filter to shorten it. |
| The disk fills up | Delete old reel versions, and ask your administrator to check free space. See [[Operations]]. |

---

Next: [[Pattern Map]] or [[Trends]].
