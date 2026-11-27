# Tabulate & Report

**Tabulate & Report** has two cards. The first turns your logged matches into the
season's results. The second builds the Excel workbook from those results. Run
them in that order.

> **Who this page is for:** coaches and data-entry staff.

![Tabulate & Report after compiling six matches and generating a workbook](images/tabulate-report.png)

## Why tabulate?

Logging a match records what happened on one film. Tabulating gathers every
logged match into one set of per-wrestler results, adds the match result and
date, calculates points, and keeps the totals current. Until you tabulate, no
other tab sees a new or corrected match.

## Card 1 — Tabulate sequences

1. Click **Tabulate All Logged Matches**.
2. Watch the progress bar and the per-wrestler list.
3. Read the status:
   - `Complete. N videos processed.` means it worked.
   - `No logged matches found.` means nothing has been logged yet.
4. Read the **Tabulation Errors** block if one appears. It names the match that
   failed, and the failure stays visible until you fix it.

**Cancel** stops the run and keeps the previous results. A cancelled run never
leaves a half-updated season behind.

### What gets counted

- Every logged match in your library.
- In a dual match, both wrestlers get their own results when the opponent is on
  your roster.
- A name that is not on the roster is skipped with a warning. Results already
  held for that name are kept.

### If two matches disagree

Suppose an older result says Alex Carter lost a match, and the newly logged film
says Alex won. Tabulation stops and reports the conflict instead of quietly
turning the loss into a win. Correct the match in [[Review & Fix]] and run it
again.

### If you change the ruleset

Changing the active ruleset in the [[Configuration Editor]] does not rewrite
points that were already calculated. A banner on the page reminds you that the
results are out of date. Tabulate again to apply the new scoring.

## Card 2 — Generate report

1. Click **Generate Report**.
2. Wait for `Report generated: Team_Stats_<timestamp>.xlsx`.
3. Click **Download …** to save the workbook. **Download latest report** always
   fetches the newest one.

The freshness line shows when the workbook was generated, how many wrestlers it
covers, and which ruleset was active.

If a sheet fails, the run is reported as partial and the previous workbook is
kept. Cancelling also keeps the previous workbook, so a failed attempt never
costs you the last good report.

## What is in the workbook

| Sheet | Contents |
| --- | --- |
| **Read Me** | When the report was made, the app version, the active ruleset, the pin bonus, how many wrestlers and matches are included, the date range, and short column definitions. |
| **Team Summary** | One row per wrestler: matches, net and adjusted points per match, attacks and defences per match, pins, times pinned, and how each wrestler compares with the team. |
| **Match Outcomes** | Matches, wins, losses, matches without a result, win rate, pins made, and times pinned. |
| **`<Wrestler>`** | One sheet per wrestler with the initiation, rates, defence, and related blocks. |

Column meanings are explained in [[Mathematics]]. The **Read Me** sheet repeats
the short definitions so a workbook still makes sense when you share it.

The workbook covers the whole roster. For a filtered view, use [[Search]];
scoping by team, date, or result is not applied when the workbook is built.

## After every match day

1. Log the new matches in [[Log Match]].
2. Click **Tabulate All Logged Matches**.
3. Click **Generate Report**.
4. Check that **Read Me** shows the ruleset and date range you expect.
5. Download the workbook if it is going into a report or email.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "No logged matches found." | Nothing has been logged yet. Log a match first. |
| "No wrestler data files found…" | You clicked **Generate Report** before a successful tabulation. Tabulate first. |
| A wrestler shows `0 sequences (nothing stored)` | No logged match matches that roster name. Check the spelling of the name and of the match title. |
| Tabulation stops with a conflict | Two films disagree about the result. Open [[Review & Fix]] and correct one. |
| A banner says the results use another ruleset | Expected after a ruleset change. Tabulate again. |
| The report is "incomplete; previous report kept" | A sheet failed. Read the error, fix the cause, and generate again. |
| New matches are missing from the report | You did not tabulate, or you downloaded an older timestamped file. |

---

Next: [[Search]] to query the results, or [[Combine Clips]] to cut film.
