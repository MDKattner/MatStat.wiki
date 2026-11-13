# Review & Fix

**Review & Fix** edits already-tagged matches. Use it when a sequence was
mistimed, miscoded, missing, or when the match result/date is wrong. It rewrites
the tagged video's metadata and can re-tabulate immediately.

> **Audience:** Coaches and data-entry users.

![Review & Fix with a tagged match selected and its sequences listed](images/review-fix.png)

## What you can change

- Main wrestler, opponent, result, and match date.
- Sequence times, attacking/defending, ties, moves, and scores.
- Add, update, or delete individual sequences.
- Delete the tagged video entirely.

You cannot edit the compiled database directly. Fix the tagged video, then
re-tabulate.

## Open a match

1. Open **Review & Fix**.
2. Pick a video under **Logged Videos**. The list comes from `vids/taged/`, not
   from the compiled database.
3. The tab loads the embedded title, result, date, and all sequences into the
   editor. The player loads the tagged preview.

The status line reports how many logged videos exist.

## Edit match metadata

Change **Main Wrestler**, **Opponent**, **Result**, or **Match date** in the
right-hand card. The **Will log as:** preview updates immediately and shows the
title that will be embedded, using the same rules as [[Log Match]].

Metadata edits alone do not require sequence changes.

## Edit a sequence

1. Click a sequence under **Logged Sequences**.
2. Its values load into **Sequence Details**; the row is highlighted.
3. Change times, position, moves, or scores.
4. Click **Update Sequence** or press **Enter**.

The sequence list re-sorts by start time after an update.

### Add a sequence

Set the times and details, then click **Add Sequence** (or press **Enter** with
no row selected). The **Sequence Review** dialog lets you **Re-do Sequence** or
**New Sequence**.

### Delete a sequence

Select it and click **Delete Sequence**. Confirm the dialog.

### Constraints

- Start must be before end.
- A sequence may not overlap any other sequence in the match.
- Times must stay inside the video duration.
- A new sequence is inserted in chronological order.

## Re-log the match

Click **Re-log Match**. The job chooses one of two modes:

| Situation | Mode | What happens |
| --- | --- | --- |
| You changed sequences | `ffmpeg_copy` | Rebuilds filler and real chapters, then stream-copy remuxes the video with the new metadata. |
| No sequences in the editor | `mkvpropedit` (or fallback) | Edits title/date/result only, preserving existing chapters. |

The status line names the mode, for example:

```text
Re-logged: demo_alex_vs_jordan.mkv via metadata-only edit (run Tabulate to refresh stats)
```

### Re-tabulate after re-logging

Two checkboxes control follow-up work:

- **Re-tabulate all sequences after re-logging** — runs a full compile when the
  re-log finishes.
- **Re-tabulate stats after deleting this video** — runs a full compile after a
  delete.

If you leave **Re-tabulate** unchecked, the status says stats are stale. Run
**Tabulate All Logged Matches** in [[Tabulate & Report]] before searching or
reporting.

```mermaid
flowchart LR
    A[Select tagged video] --> B{What changed?}
    B -->|Metadata only| C[mkvpropedit edit]
    B -->|Sequences| D[ffmpeg stream-copy remux]
    C --> E{Re-tabulate checked?}
    D --> E
    E -->|Yes| F[Compile stats]
    E -->|No| G[Stats stale]
```

## Delete a tagged video

1. Select the video.
2. Click **Delete Video**.
3. Decide whether to check **Re-tabulate stats after deleting this video**.
4. Confirm.

The video and its cached preview are removed. If you did not re-tabulate, the
compiled database still contains that match until the next tabulation. The
confirmation dialog warns you.

Deleting a tagged video is permanent. Keep a backup if the film matters; see
[[Operations]].

## When to use Review & Fix vs. re-logging from scratch

| Situation | Best tool |
| --- | --- |
| One sequence has the wrong move | **Review & Fix** |
| Match date or result was wrong | **Review & Fix** |
| The tagged title has the wrong wrestler | **Review & Fix** |
| The source video was replaced with a better encode | Delete the tagged file, upload the new source, log again |
| The upload itself was wrong | Delete the untagged file in [[Log Match]], then upload again |

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| No videos listed | `vids/taged/` is empty, or you are pointed at the wrong data root. |
| "Sequence overlaps another sequence." | Adjust the times so ranges do not intersect. |
| Re-log succeeds but analysis is unchanged | Re-tabulate; only the video changed. |
| Re-log fails with a duration error | The tagged file is corrupt or truncated. Restore it from backup and re-tag from the original source. |
| Re-log chooses metadata-only unexpectedly | The editor had zero sequences. Add sequences before re-logging if you intended a rewrite. |
| Delete succeeded but report still shows the match | The report/compiled data is stale; tabulate and regenerate. |
| "Tagged video already exists" when logging | The match is still in `vids/taged/`. Re-tag here or delete it first. |

---

Next: [[Configuration Editor]].
