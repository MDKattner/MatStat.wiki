# Log Match

**Log Match** is where match film becomes data. You upload a file, mark each
scoring exchange, describe what happened, and save the match. Everything later —
reports, search, reels — comes from what you record here.

> **Who this page is for:** coaches and data-entry staff.

![Log Match with a dual-wrestler match, two logged sequences, and a live preview](images/log-match.png)

## Before you start

- Your roster, moves, ties, and score codes are set up. See
  [[Configuration Editor]].
- You know the match date and the result, or you know that you are leaving the
  result blank.
- The film is uploaded. If it isn't, this tab has the upload row.

## The screen at a glance

| Area | What it does |
| --- | --- |
| **Select Video** | Lists the film waiting to be logged, with **Upload**, **Change Video**, and **Delete Video**. |
| **Main Wrestler** | The athlete whose side of the match you are logging. Required. |
| **Opponent (optional)** | Adds the other athlete so one pass logs both sides. |
| **Result / Match date** | `No Result` / `Win` / `Loss`, and a `YYYY-MM-DD` date. |
| **Preview player** | Plays the selected film so you can find times. |
| **Timing** | `Start:` and `End:` fields with **Mark** buttons and shortcuts. |
| **Sequence Details** | Attacking or defending, position, moves, and score codes. |
| **Actions** | **Add Sequence**, **Finish & Log Match**, progress, status. |
| **Logged Sequences** | The exchanges you have added so far. |

## Upload film

1. Click **Upload** and choose one or more files, or drop them on the upload
   row.
2. Read the result for each file. A duplicate name is reported as a conflict and
   is not overwritten. A file that isn't a video is rejected.
3. Select the new file in the list.

Accepted formats are `.mkv`, `.mp4`, `.mov`, `.webm`, and `.m4v`. Very large
files may be refused if the server is short of space; your administrator can
raise the limits ([[Deployment]]).

## Set up the match

1. Select the **Main Wrestler**. The film list locks once you add a sequence, so
   check that you picked the right file first.
2. Optionally select an **Opponent**.
3. Choose the **Result** from the main wrestler's point of view.
4. Enter the **Match date**.

The **Will log as:** line shows the name the match will be given:

| Setup | Name |
| --- | --- |
| Single, no result | `Alex Carter` |
| Single, win | `Alex Carter (W)` |
| Single, loss | `Alex Carter (L)` |
| Dual, main wins | `Alex Carter (W) / Jordan Lee` |
| Dual, main loses | `Alex Carter / Jordan Lee (W)` |
| Dual, no result | `Alex Carter / Jordan Lee` |

In dual mode the `(W)` marks the winner, which is not always the main wrestler.

## Play and mark times

- **Space** plays or pauses the preview.
- **S** puts the current position in `Start:`.
- **E** puts it in `End:`.
- You can also type a time as `m:ss` and click **Mark** to capture the current
  position.

A preview can take a few seconds to start. If it does not begin, select the film
again to restart it.

## Describe one sequence

For each scoring exchange:

1. Set **Start:** and **End:**. The start must be before the end.
2. Choose **Attacking** or **Defending**.
3. Pick the **Main Tie/Position**. In dual mode, also pick the opponent's
   position.
4. Select one or more **Main Wrestler Moves** and **Opponent Moves**. Use the
   filter box to narrow long lists. The number beside a checked move records how
   many times it happened in the exchange, so two `double` attempts can be
   logged as `double ×2`.
5. Select the **Main Wrestler Scores** and **Opponent Scores**. The codes (`T`,
   `E`, `N2`, `PIN`, and so on) come from the active ruleset.
6. Click **Add Sequence** or press **Enter**.

Leaving a move list empty records `nothing`, and leaving a score list empty
records `None`. That is deliberate: an exchange where nothing was scored is
still an exchange.

### Rules for sequences

- **No overlaps.** A new start must be at or after the previous sequence's end.
- **Chronological order.** Add sequences as you move forward through the film.
- **Gaps are fine.** You do not have to cover every second of the match.

## Review and save each sequence

After **Add Sequence**, a **Sequence Review** dialog shows what will be recorded:

```text
Sequence Info
Start Time          : 0:06
End Time            : 0:12
Attacking           : true
Tie/Position        : collar tie:underhook
Main wrestler moves : double
Opponent moves      : sprawl
Main wrestler scoring : T
Opponent scoring    : None
```

- **Re-do Sequence** closes the dialog and returns you to the editor with the
  values still filled in.
- **New Sequence** saves the exchange and clears the detail controls for the
  next one.

Saved exchanges appear under **Logged Sequences**. Hover over one to read the
full summary.

## Finish the match

Click **Finish & Log Match** when the list is complete. MatStat saves a logged
copy of the match in the background; for a full match this can take a minute or
two. When the status reads `Logged: <file>`, the match is in your logged list and
the tab resets for the next one.

If a match with the same name is already logged, the request is refused. Use
[[Review & Fix]] to correct that match, or delete it there first.

## Change or delete the film

- **Change Video** clears the exchanges you have added, after a confirmation.
  Use it when you picked the wrong file before saving anything.
- **Delete Video** removes the uploaded film.

Deleting a *logged* match happens in [[Review & Fix]], not here.

## Worked example

A dual match, Alex Carter against Jordan Lee, Alex wins 6–2:

1. Select `demo_alex_vs_jordan.mkv`.
2. Main wrestler **Alex Carter**, opponent **Jordan Lee**, result **Win**, date
   `2025-01-11`.
3. Sequence 1 — `0:06`–`0:12`, **Attacking**, `collar tie:underhook`, main move
   `double`, main score `T`, opponent move `sprawl`.
4. Sequence 2 — `0:20`–`0:28`, **Defending**, `front headlock:front headlock`,
   main move `sprawl`, main score `E`, opponent move `double`.
5. Continue through the match, then click **Finish & Log Match**.

Next: compile the result in [[Tabulate & Report]].

## If something goes wrong

| What you see | What to do |
| --- | --- |
| **Add Sequence** is disabled | Select a film and a main wrestler first. |
| "Start time must be before end time" | Set `End:` later than `Start:`. |
| "Start time must be at or after…" | You are overlapping the previous exchange. |
| "Tagged video already exists" | Correct it in [[Review & Fix]], or delete it there first. |
| The preview never starts | Select the film again. If it still fails, tell your administrator the server may need attention. |
| An upload is refused | Check the format. If the format is right, the file may be too large or the server may be short of space. |
| A move or score is missing | Add it in the [[Configuration Editor]] and reload the page. |

---

Next: [[Tabulate & Report]].
