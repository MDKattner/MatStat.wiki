# User Manual

This is the guide for coaches, film coordinators, and data-entry staff. It
covers the browser workflows only. Installation and server maintenance live in
[[Deployment]] and [[Operations]]; the HTTP API is documented in
[[API Reference]].

New here? Read [[Getting Started]] first, then come back for the workflow page
you need.

## The daily loop

```mermaid
flowchart LR
    A[Upload match video] --> B[Log Match]
    B --> C[Tabulate]
    C --> D[Generate Report]
    C --> E[Search / Reels]
    C --> F[Pattern Map / Trends]
    B --> G[Review & Fix]
    G --> C
```

1. **Upload** the match into the untagged pool.
2. **Log Match** to embed sequence chapters into the video.
3. **Tabulate & Report** to rebuild the compiled database and the Excel workbook.
4. **Search**, **Combine Clips**, **Pattern Map**, and **Trends** to study the
   result.
5. **Review & Fix** when a sequence was mistimed or miscoded; then re-tabulate.

## Workflow pages

| Page | Use it when… | Main output |
| --- | --- | --- |
| [[Log Match]] | A new match needs tagging | Tagged MKV in `vids/taged/` |
| [[Tabulate & Report]] | Tagged matches changed, or you need the workbook | Compiled rows + `Team_Stats_*.xlsx` |
| [[Combine Clips]] | You need film of a position or move | Reel in `vids/clips/` |
| [[Search]] | You need to find and export sequences | On-screen results / CSV |
| [[Pattern Map]] | You want to compare move profiles | PCA scatter / optional reel |
| [[Trends]] | You want a season points chart | Line chart |
| [[Review & Fix]] | A logged match needs editing | Rewritten tagged MKV |
| [[Configuration Editor]] | The roster or vocabulary changed | Updated `cfg/` JSON |

## What each tab needs before it works

| Tab | Requires |
| --- | --- |
| Log Match | Roster, moves, ties, ruleset outcomes |
| Tabulate & Report | At least one tagged video; roster |
| Search | Compiled data |
| Combine Clips | Compiled data |
| Pattern Map | Compiled data |
| Trends | Compiled data with match dates |
| Review & Fix | Tagged videos |
| Config Editor | Nothing beyond a reachable server |

If a tab looks empty, run **Tabulate & Report** first. If it is still empty,
see [[Troubleshooting]].

## The data model in one picture

```mermaid
flowchart TB
    subgraph Source of truth
        V[Tagged video<br/>chapter per sequence]
    end
    subgraph Derived
        C[Compiled database]
        R[Team_Stats workbook]
        S[Search results]
        P[PCA figure]
        T[Trend figure]
        H[Highlight reel]
    end
    V -->|Tabulate| C
    C -->|Generate Report| R
    C --> S
    C --> P
    C --> T
    C --> H
```

- The **video is authoritative**. Compiled rows are not edited directly; fix the video
  through **Review & Fix** and re-tabulate.
- **Points are stored, not recomputed on load.** Changing the active ruleset
  does not rewrite old rows; it marks the data stale until the next tabulation.
- **Origins** (`video.mkv:chapter`) identify rows across search, export, and
  reel generation.

## Keyboard and browser conventions

| Action | Shortcut |
| --- | --- |
| Play / pause preview | **Space** |
| Mark sequence start | **S** |
| Mark sequence end | **E** |
| Add sequence (Log Match) | **Enter** |
| Add or update sequence (Review & Fix) | **Enter** |

Shortcuts are ignored while typing in an input, and while the tab is hidden.
The video player uses progressive HLS, so playback can begin a few seconds after
you select a video even while the rest of the file is still transcoding.

Controls show a visible outline when reached with **Tab**, so keyboard focus is
easy to follow. Long jobs report progress in the status line as well as in the
progress bar.

**Readability.** The theme selector lives in **Config Editor → Appearance** and
changes only your browser. Besides the colour themes it offers **High Contrast
(dark)** and **High Contrast (light)**, which use black or white backgrounds and
hard borders and clear WCAG AA by a wide margin. If your operating system has
"increase contrast" switched on, the app picks the matching High Contrast theme
automatically until you choose something else. See
[[Configuration Editor#Appearance]] for the full behaviour.

## Logging out and sessions

Only one session is active at a time. Signing in on a second device is rejected
until the first session logs out or expires (default 12 hours). The **Log out**
button is in the header.

---

Next: [[Log Match]].
