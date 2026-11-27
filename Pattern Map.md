# Pattern Map

**Pattern Map** places each match or each exchange as a dot on a chart, so you
can see how similar or different they are. The horizontal axis reflects the
moves your wrestler used; the vertical axis reflects the moves used against them.
Dots are coloured by adjusted points. You can drag a box around a group, watch
the film behind it, and turn the selection into a reel.

> **Who this page is for:** coaches and data-entry staff. The statistics are
> explained in [[Mathematics]] if you want them.

![Pattern Map with a scatter plot, controls, and a sequence selection panel](images/pattern-map.png)

## What the chart shows

- **Left to right** — how much of the wrestler's own attacking style is in that
  match or exchange.
- **Bottom to top** — how much of the opponent's style appears in it.
- **Colour** — adjusted points. Red is negative, grey is zero, green is positive.
- **Hover over a dot** — wrestler, film, time range, adjusted points, and the
  moves that pushed the dot to that spot.

The percentages beside the axis names tell you how much of the difference
between matches that axis captures. A higher number means the chart is
separating the matches more clearly.

The plot is square, and both axes use the same scale, so the distance you see
between dots is the real distance.

## Controls

| Control | What it does |
| --- | --- |
| **Scope** | `All` wrestlers, one **Team**, or one **Wrestler**. The matching dropdown appears when you pick Team or Wrestler. |
| **Layout** | One dot per **Match**, or one dot per **Sequence** (a single logged exchange). |
| **Load Plot** | Redraws the chart. |

**Matches** compares overall styles without letting one busy match dominate.
**Sequences** shows individual exchanges and patterns within a match. Very rare
moves are left out of both, so a single unusual technique does not stretch the
whole chart.

## Read the plot

- **Far right** — a lot of the wrestler's usual offence.
- **High up** — the wrestler faced a lot of the opponent's usual offence.
- **Green and away from the middle** — productive exchanges with a distinct
  style. Good candidates for a reel.
- **Red and away from the middle** — exchanges that went badly. Also worth
  watching.
- **Bunched in the middle** — ordinary exchanges that the chart does not
  separate much.
- **The same wrestler in different corners** — their plan or the opposition
  changed from match to match.

The axes are not counts, so the numbers themselves mean nothing. Direction and
grouping are what matter.

## Select and preview

- **Click a dot** to watch that match or exchange from its start time.
- **Drag a box** around several dots to select them. The **Selected** card lists
  them as `video [start-end]`.
- **Click a row** in that card to preview it.
- **Click empty space** to clear the selection.

If the chart is blank after you switch to the tab, click **Load Plot**. The tab
waits until it is visible before drawing.

## Make a reel from a selection

1. Drag a box around the dots you want.
2. Check the **Selected** count.
3. Click **Compile Reel**.
4. When it finishes, use **Play Reel** or **Download**.

The selection is not saved. Changing the scope, layout, team, or wrestler
redraws the chart and starts a new selection.

## Before the map is useful

- The wrestlers have tabulated results. Run [[Tabulate & Report]] first.
- There is enough variety in the moves you have logged. A very small set can
  fail with "Not enough move variety…". Log more matches or widen the scope.
- Match dates are not needed here; Pattern Map works from moves and points.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "No sequence data for the selected scope." | That wrestler or team has no tabulated results. Tabulate first. |
| "Not enough move variety…" | Widen the scope or log more matches. |
| The chart is blank | Click **Load Plot**. |
| Dragging selects nothing | Drag a box across the dots; a single click only previews one. |
| **Compile Reel** is greyed out | Nothing is selected, or a reel is already being built. |
| You cannot find an older reel | Reels are versioned; see [[Combine Clips]]. |

---

Next: [[Trends]].
