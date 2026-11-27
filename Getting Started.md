# Getting Started

This page takes you from an empty app to your first logged match and report. It
is written for coaches and data-entry staff. If you run the server yourself,
[[Deployment]] covers installation.

## 1. Open MatStat

Open the address your administrator gave you and sign in with the staff
password. A local copy usually runs at <http://127.0.0.1:8000>.

Can't sign in? See [[Troubleshooting]]. Only one person can be signed in at a
time, so a second login is refused until the first session logs out or expires.

## 2. Set up the roster and vocabulary

Open the **Config Editor** with the gear icon in the header. Before logging a
match you need at least:

1. **Wrestlers** — the athletes you will log.
2. **Teams** — optional, used to narrow wrestler lists and group reports.
3. **Moves** and **Ties** — the words that appear in the tagging panel.
4. **Ruleset outcomes** — score codes and their point values.

The shipped configuration already has a full Folkstyle move list, tie list, and
ruleset. Change it only if your staff uses different words. The full walkthrough
is in [[Configuration Editor]].

## 3. Upload a match

1. Open **Log Match**.
2. Click **Upload** or drop one or more files onto the upload row.
3. Wait for the per-file result. A duplicate name is reported as a conflict and
   is not overwritten.

Accepted formats are `.mkv`, `.mp4`, `.mov`, `.webm`, and `.m4v`. A file that is
not really a video is rejected.

## 4. Log your first match

1. Select the uploaded film in the left-hand list.
2. Pick the **Main Wrestler**; optionally pick an **Opponent**.
3. Set the **Result** and **Match date**.
4. Play the film. For each scoring exchange:
   - press **S** to mark the start and **E** to mark the end, or type the times;
   - choose **Attacking** or **Defending**;
   - pick the **Tie/Position**, moves, and score codes;
   - press **Enter** or click **Add Sequence**, check the summary, then click
     **New Sequence**.
5. When the match is done, click **Finish & Log Match**.

Sequences cannot overlap or run backwards: a new sequence starts at or after the
end of the previous one. You do not have to tag every second, so long stretches
with nothing to record can be skipped.

The full walkthrough, dual-wrestler rules, and time limits are in
[[Log Match]].

## 5. Tabulate and generate the report

1. Open **Tabulate & Report**.
2. Click **Tabulate All Logged Matches** and wait for
   `Complete. N videos processed.`
3. Click **Generate Report** and wait for `Report generated: …`.
4. Download the workbook with **Download latest report**.

The workbook has a **Read Me** sheet, a **Team Summary**, a **Match Outcomes**
sheet, and one sheet per wrestler. Sheet details are in
[[Tabulate & Report]].

## 6. Look at the film and the numbers

Once a match has been tabulated, the analysis tabs work:

- **Search** — filter by wrestler, position, move, result, date, or points.
  Click a row to watch that exchange, or export the results as CSV.
- **Combine Clips** — turn the same filters into a highlight reel.
- **Pattern Map** — compare each wrestler's mix of moves.
- **Trends** — chart a wrestler's points across the season.
- **Review & Fix** — correct a logged match, then tabulate again.

## First-week checklist

- [ ] Roster names and teams match how your staff writes them.
- [ ] The move and tie lists cover what your staff calls during a match.
- [ ] The active ruleset is the one your league uses.
- [ ] A logged match plays back in the preview.
- [ ] The workbook downloads and its **Read Me** sheet names the ruleset and
      date range you expect.
- [ ] You know who backs up the server and how often; the routine is in
      [[Operations]].

Next: [[Log Match]].
