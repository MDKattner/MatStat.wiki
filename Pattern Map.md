# Pattern Map

**Pattern Map** projects each match or sequence into two dimensions using
principal component analysis (PCA). The x-axis summarizes the moves the wrestler
used; the y-axis summarizes the moves used against them. Dots are colored by
adjusted net points. You can brush a region, preview the underlying film, and
compile the selection into a reel.

> **Audience:** Coaches and data-entry users. The math is in [[Mathematics]].

![Pattern Map with a PCA scatter, controls, and a sequence selection panel](images/pattern-map.png)

## What the axes mean

MatStat runs **two independent PCAs**, not one joint offense/defense matrix:

- **x — off.** The first principal component of `Team Moves` (what the wrestler
  did).
- **y — def.** The first principal component of `Opponent Moves` (what was done
  to them).
- **color — adjusted net points.** Red is negative, gray is zero, green is
  positive. The color scale is symmetric around the largest absolute value in the
  view.
- **hover —** wrestler, video, time range, adjusted net points, and the top
  contributing offensive and defensive moves for that point.

The percentages in the axis labels (`off. (42.1%)`) are the share of variance
that axis explains. Higher is better: the view is capturing more of the
move-profile differences.

```mermaid
flowchart LR
    C[(Compiled database)] --> S{Scope}
    S -->|All| M[Move matrices]
    S -->|Team| M
    S -->|Wrestler| M
    M --> P[Two PCAs<br/>offense / defense]
    P --> F[Interactive scatter]
    F --> B[Brush selection]
    B --> R[Optional reel]
```

## Controls

| Control | Options | Meaning |
| --- | --- | --- |
| **Scope** | `All`, `Team`, `Wrestler` | Population included in the plot. `Team` shows a team dropdown; `Wrestler` shows a wrestler dropdown. |
| **Layout** | `Matches`, `Sequences` | One point per match, or one point per tagged sequence. |
| **Load Plot** | — | Re-fetch and redraw. |

### Matches vs. Sequences

| Layout | How rows are built | Why choose it |
| --- | --- | --- |
| **Matches** | Aggregate all sequences in a `(wrestler, video)` match, z-score move columns, then average per match. | Compares overall match styles without letting a heavily tagged match dominate. |
| **Sequences** | One row per sequence; row-normalize each sequence's move counts, then covariance PCA. | Shows within-match patterns and individual exchanges. |

Both layouts drop the literal `nothing` sentinel and filter rare moves: a move
must appear in at least `max(3, 5% of rows)` distinct rows (or distinct matches)
to be kept. That prevents one-off techniques from defining an axis.

## Read the plot

- **Right** — more of the wrestler's characteristic offense.
- **Up** — more of the opponent's characteristic offense (i.e. the wrestler
  faced that style).
- **Green + far from center** — productive sequences with distinctive move
  profiles. These are good reel candidates.
- **Red + far from center** — sequences where the exchange went badly. Also
  useful film.
- **Clustered center** — ordinary sequences; the axes do not separate them
  strongly.
- **Same wrestler in different quadrants** — their match plan or opponent quality
  varied; compare the hover details.

Axes are components, not counts, so absolute positions have no units. Direction
and grouping matter, not the numeric value of a coordinate.

The plotting window is **square** and both axes use the same number of pixels
per unit, so on-screen distances and diagonal directions are proportional to the
real ones. A square window keeps that true at any zoom level instead of
stretching one component relative to the other.

## Select and preview

- **Click a dot** — loads that match/sequence in the preview player at its start
  time.
- **Drag a box (brush)** — selects every dot inside it. The **Selected** card
  lists them as `video [start-end]`.
- **Click a selected row** — previews that item.
- **Click empty plot space** — clears the selection.

The plot uses Plotly's select drag mode. If the plot looks empty after switching
tabs, click **Load Plot**; the tab defers its first render until it is visible.

## Compile a reel from the selection

1. Brush the region you want.
2. Confirm the **Selected** count.
3. Click **Compile Reel**.

MatStat sends the selected `(wrestler, video, start, end)` items to
`POST /api/pca/compile` and builds a reel in `vids/clips/`. The output name is
derived from the current scope and layout, for example
`all-matches_<timestamp>.mkv`. When it finishes you can **Play Reel** or
**Download**.

Selections are **not** saved. Changing scope, layout, team, or wrestler reloads
the plot and clears the selection.

## Before the map is useful

- Compiled data must exist; run [[Tabulate & Report]].
- There must be enough move variety. A tiny dataset can fail with "Not enough
  move variety in the selected scope after filtering." Log more matches or widen
  the scope.
- Match dates are not used by Pattern Map; it works from move counts and points.

## Troubleshooting

| Symptom | Cause / fix |
| --- | --- |
| "No sequence data for the selected scope." | No compiled rows for that wrestler/team. Tabulate first. |
| "Not enough move variety…" | Too few distinct moves survive the rarity filter. Widen the scope or log more film. |
| Plot is blank | The first render happened while hidden. Click **Load Plot**. |
| Brushing selects nothing | Drag a box over dots; a click only previews one point. |
| Compile Reel is disabled | Nothing is selected, or a compile is already running. |
| Reel name collides | MatStat adds a timestamp; versions are listed in [[Combine Clips]]. |

---

Next: [[Trends]].
