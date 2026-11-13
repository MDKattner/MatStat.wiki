# Trends

**Trends** charts a wrestler's per-match points across the season. Each match is
one point; the chart overlays a cumulative average and a rolling average so you
can see form, not just totals.

> **Audience:** Coaches and data-entry users. Formulas are in [[Mathematics]].

![Trends showing per-match points, a cumulative average, and a five-match rolling average](images/trends.png)

## Before charting

- The wrestler has compiled data. Run [[Tabulate & Report]].
- Their matches have a **match date**. Rows without a date are skipped, and the
  status line tells you how many.
- You know whether you want **net points** or **adjusted points**.

## Controls

| Control | Meaning |
| --- | --- |
| **Wrestler** | Athletes with compiled data. Changing the selection reloads the chart. |
| **Metric** | `Net points` or `Adjusted points` (net plus the pin bonus). |
| **Rolling avg window** | Number of matches in the rolling average. Minimum `1`; default `5`. |
| **Load Chart** | Re-fetch and redraw. |

The tab auto-loads the first wrestler alphabetically when the list arrives.
Changing any control also reloads immediately.

## What is plotted

- **Points** — one marker per match, colored red (negative), gray (zero), or
  green (positive). Hover shows the date, video, and exact points.
- **Cumulative avg** — blue line, the running mean of all matches so far.
- **`N`-match avg** — orange line, the rolling mean over the last `N` matches.
- **x-axis** — match number in date order, not calendar spacing.
- **y-axis** — points for the chosen metric.

```mermaid
flowchart LR
    C[(Compiled database)] --> F[Keep rows with a date]
    F --> G[Group by date + video]
    G --> S[Sum points per match]
    S --> O[Sort by date]
    O --> P[Points + cumulative + rolling]
```

Each **video is one match**. If a match has multiple tagged sequences, their
points are summed. Two videos with the same date are ordered by filename.

The status line reads:

```text
5 matches plotted (net, 5-match avg) (2 rows without a date skipped)
```

## Reading form

| Pattern | Interpretation |
| --- | --- |
| Points above the cumulative average, repeatedly | Sustained improvement; the rolling line follows. |
| Rolling average crosses above cumulative | Recent form is better than the season baseline. |
| One large positive outlier | A single dominant match; check the hover and the match film before concluding a trend. |
| Negative points clustered late | Opponent quality or match plan changed; compare with [[Pattern Map]]. |
| Flat rolling line | Consistent output; look at variance, not just the mean. |

Points are **per match**, not per minute. A long match with many sequences can
accumulate more points than a short one. Use [[Search]] duration filters if you
need pace-adjusted comparisons; the trend itself is intentionally raw.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "No compiled data for …" | Tabulate that wrestler's matches. |
| "No matches with a recorded date for …" | Add match dates in [[Log Match]] or [[Review & Fix]], then re-tabulate. |
| "Rolling window must be at least 1." | Enter `1` or more. |
| Status says rows were skipped | Those sequences have no match date. Re-tag with a date and re-tabulate. |
| Chart looks unchanged after editing a match | Re-tabulate, then click **Load Chart**. |
| Adjusted and net lines are identical | No pins (or no pin bonus) in this sample; the metrics legitimately match. |
| Chart is blank | Click **Load Chart**; ensure Plotly's vendored file is available. See [[Troubleshooting]]. |

---

Next: [[Review & Fix]] or back to [[User Manual]].
