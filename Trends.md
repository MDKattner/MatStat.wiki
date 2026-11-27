# Trends

**Trends** charts one wrestler's points match by match through the season. Each
match is a dot. Two lines sit on top: the season average so far, and a rolling
average over the last few matches. Together they show whether a wrestler is
improving, holding steady, or slipping.

> **Who this page is for:** coaches and data-entry staff. The formulas are in
> [[Mathematics]].

![Trends showing per-match points, a season average, and a five-match rolling average](images/trends.png)

## Before you chart

- The wrestler has tabulated results. Run [[Tabulate & Report]].
- Their matches have a **match date**. Matches without one are left out, and the
  status line tells you how many were skipped.
- You know whether you want **net points** or **adjusted points**.

## Controls

| Control | What it does |
| --- | --- |
| **Wrestler** | Athletes with tabulated results. Changing the pick reloads the chart. |
| **Metric** | `Net points`, or `Adjusted points` (net plus the pin bonus). |
| **Rolling avg window** | How many matches the rolling average covers. Minimum `1`; the default is `5`. |
| **Load Chart** | Redraws the chart. |

The tab loads the first wrestler in the list as soon as it can. Changing a
control reloads the chart straight away.

## What is plotted

- **Dots** — one per match, coloured red for negative, grey for zero, and green
  for positive. Hover over a dot to see the date, the film, and the exact points.
- **Blue line** — the average of every match so far.
- **Orange line** — the average of the last few matches, as set by the window.
- **Across the bottom** — match number in date order, not calendar spacing.
- **Up the side** — the points for the metric you chose.

Each film counts as one match. If a match has several logged exchanges, their
points are added together. Two films with the same date are ordered by file name.

The status line reads something like:

```text
5 matches plotted (net, 5-match avg) (2 rows without a date skipped)
```

## Reading form

| What you see | What it suggests |
| --- | --- |
| Dots mostly above the season average | Steady improvement; the rolling line follows. |
| Rolling average crosses above the season average | Recent form is better than the season as a whole. |
| One big positive dot | A single dominant match. Check the film before calling it a trend. |
| Negative points bunched at the end | Opponent quality or match plan changed. Compare with [[Pattern Map]]. |
| Rolling line stays flat | Consistent output. Look at the spread of the dots, not just the line. |

Points are per match, not per minute, so a long match with many exchanges can
score more than a short one. That is deliberate: the chart shows output, not
pace.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "No compiled data for …" | Tabulate that wrestler's matches. |
| "No matches with a recorded date for …" | Add match dates in [[Log Match]] or [[Review & Fix]], then tabulate again. |
| "Rolling window must be at least 1." | Enter `1` or higher. |
| The status says rows were skipped | Those exchanges have no match date. Add one and tabulate again. |
| The chart looks unchanged after an edit | Tabulate, then click **Load Chart**. |
| Net and adjusted lines are identical | No pins in this sample, so the metrics really do match. |
| The chart is blank | Click **Load Chart**. If it stays blank, see [[Troubleshooting]]. |

---

Next: [[Review & Fix]] or back to [[User Manual]].
