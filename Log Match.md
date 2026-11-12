# Log Match

**Log Match** turns raw match video into structured data. You upload a file, mark
each scoring sequence, describe what happened, and finish. MatStat embeds the
sequences as MKV chapters, so the tagged video becomes the source of truth for
every later report, search, and reel.

> **Audience:** Coaches and data-entry users.

![Log Match with a dual-wrestler match, two logged sequences, and a live preview](images/log-match.png)

## Before you start

- The roster, moves, ties, and ruleset outcomes are configured. See
  [[Configuration Editor]].
- You know the match date and the result (`W`, `L`, or leave it blank).
- The video is uploaded to `vids/untaged/` (this tab has the upload control).

## Screen layout

| Area | What it does |
| --- | --- |
| **Select Video** | Lists untagged videos, plus **Upload**, **Change Video**, and **Delete Video**. |
| **Main Wrestler** | Pick the athlete whose perspective you are logging. Required. |
| **Opponent (optional)** | Pick the other athlete to enable dual-wrestler mode. |
| **Result / Match date** | `No Result` / `Win` / `Loss`, and a `YYYY-MM-DD` date. |
| **Preview player** | Streams the selected video over HLS; play/pause, seek, and mark times. |
| **Timing** | `Start:` and `End:` fields with **Mark** buttons and keyboard shortcuts. |
| **Sequence Details** | Attacking/Defending, tie/position, moves, and scorebook codes. |
| **Actions** | **Add Sequence**, **Finish & Log Match**, progress, status. |
| **Logged Sequences** | The sequences staged for this match. |

## Upload video

1. Click **Upload** and choose one or more files, or drop files on the upload
   row.
2. Read the per-file result. A duplicate name is a **conflict** and is not
   overwritten; an unreadable file is rejected.
3. Select the new file in the video list.

Allowed extensions are `.mkv`, `.mp4`, `.mov`, `.webm`, and `.m4v`. Uploads must
fit the per-file and per-request limits, pass an `ffprobe` video check, and leave
the configured free-space reserve intact. Limits and environment variables are
in [[Deployment]].

## Choose the match setup

1. Select the **Main Wrestler**. The video list locks once you add a sequence,
   so confirm the correct file first.
2. Optionally select an **Opponent**.
3. Choose the **Result** from the main wrestler's perspective.
4. Enter the **Match date**.

The **Will log as:** preview shows the title that will be embedded:

| Setup | Stored title |
| --- | --- |
| Single, no result | `Alex Carter` |
| Single, win | `Alex Carter (W)` |
| Single, loss | `Alex Carter (L)` |
| Dual, main wins | `Alex Carter (W) / Jordan Lee` |
| Dual, main loses | `Alex Carter / Jordan Lee (W)` |
| Dual, no result | `Alex Carter / Jordan Lee` |

In dual mode the title marks the **winner**, not necessarily the main wrestler.

## Play and mark time

- **Space** plays or pauses the preview.
- **S** writes the current player position into `Start:`.
- **E** writes it into `End:`.
- You can also type times as `m:ss` and click **Mark** to capture the player
  position.

Previews are transcoded progressively. If the stream is not ready yet, MatStat
waits for the first segment and then starts playback automatically.

## Describe one sequence

For each scoring slice:

1. Set **Start:** and **End:**. The start must be strictly before the end.
2. Choose **Attacking** or **Defending**.
3. Pick the **Main Tie/Position**.
   In dual mode, also pick the **Opponent Tie/Position**. The stored value is
   `yours:theirs`.
4. Select one or more **Main Wrestler Moves** and **Opponent Moves**. Use the
   filter box to narrow long lists. The count spinner on the right of a checked
   move records multiplicity (for example, two `double` attempts in one
   sequence).
5. Select the **Main Wrestler Scores** and **Opponent Scores** by ruleset code.
   `T`, `E`, `N2`, `PIN`, and the other codes come from the active ruleset.
6. Click **Add Sequence** or press **Enter**.

An empty move list is stored as `nothing`; an empty score list is stored as
`None`. That is deliberate: "nothing happened" is data, not a missing value.

### Sequence rules

- **No overlaps.** A new start must be at or after the previous sequence's end.
- **Chronological order.** Add sequences as you move forward through the video.
- **Filler chapters are automatic.** MatStat pads the gaps so ffmpeg keeps
  correct chapter timing.

## Review and commit the sequence

After **Add Sequence**, a **Sequence Review** dialog shows exactly what will be
written:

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
  current values intact.
- **New Sequence** commits the sequence and clears the detail controls for the
  next one.

The committed sequence appears under **Logged Sequences**. Hover it to see the
full chapter text.

## Finish and log the match

Click **Finish & Log Match** when the sequence list is complete. MatStat queues
a background job that:

1. Reads the source video duration.
2. Interleaves your sequences with filler chapters.
3. Writes an ffmpeg metadata file with the title, match date, and chapters.
4. Stream-copies the untagged source into `vids/taged/<name>.mkv`.
5. Warms the tagged preview cache.

When the status reads `Logged: <file>.mkv`, the match is in the tagged pool. The
tab resets so you can log the next match.

> If a tagged file with the same name already exists, the request is rejected.
> Use [[Review & Fix]] to re-tag it, or delete the old tagged file first.

## Delete or change the video

- **Change Video** clears the staged sequences after a confirmation. Use it when
  you selected the wrong file before logging.
- **Delete Video** removes the selected untagged file from disk.

Deleting a *tagged* video happens in [[Review & Fix]], not here.

## Worked example

A dual-wrestler match, Alex Carter vs Jordan Lee, Alex wins 6–2:

1. Select `demo_alex_vs_jordan.mkv`.
2. Main wrestler **Alex Carter**, opponent **Jordan Lee**, result **Win**, date
   `2025-01-11`.
3. Sequence 1 — `0:06`–`0:12`, **Attacking**, `collar tie:underhook`, main move
   `double`, main score `T`, opponent move `sprawl`.
4. Sequence 2 — `0:20`–`0:28`, **Defending**, `front headlock:front headlock`,
   main move `sprawl`, main score `E`, opponent move `double`.
5. Continue through the match, then **Finish & Log Match**.

Next: compile the result in [[Tabulate & Report]].

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| **Add Sequence** is disabled | Select a video and a main wrestler first. |
| "Start time must be before end time" | Set `End:` later than `Start:`. |
| "Start time must be at or after…" | You are overlapping the previous sequence. |
| "Tagged video already exists" | Re-tag it in [[Review & Fix]] or delete the old file. |
| Preview never starts | Check `/readyz`; ffmpeg must be on the service path. Re-select the video to restart the transcode. |
| Upload rejected | Check extension, size limits, and free space; see [[Troubleshooting]]. |
| Moves or scores are missing | Add them in the [[Configuration Editor]] and reload the page. |

---

Next: [[Tabulate & Report]].
