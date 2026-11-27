# User Manual

This is the guide for coaches, film coordinators, and data-entry staff. It covers
the browser workflows only. Installation and server care live in [[Deployment]]
and [[Operations]]; the HTTP API is documented in [[API Reference]].

New here? Read [[Getting Started]] first, then come back to the page you need.

## A normal week

1. **Upload** the new match film in **Log Match**.
2. **Log Match** to mark each scoring exchange.
3. **Tabulate & Report** to add the new matches to the season's results and
   build the workbook.
4. **Search**, **Combine Clips**, **Pattern Map**, and **Trends** to study the
   results.
5. **Review & Fix** when something was mistimed or miscoded, then tabulate
   again.

Most staff do steps 1 to 3 after every dual or practice, then dip into the
analysis tabs before the next one.

## Where each job lives

| Page | Use it when… | What you get |
| --- | --- | --- |
| [[Log Match]] | A new match needs tagging | A logged match in your video list |
| [[Tabulate & Report]] | Logged matches changed, or you need the workbook | Refreshed results and a report |
| [[Combine Clips]] | You need film of a position or move | A highlight reel |
| [[Search]] | You need to find and export exchanges | On-screen results or a CSV file |
| [[Pattern Map]] | You want to compare move profiles | A scatter plot, with an optional reel |
| [[Trends]] | You want a season chart | A points chart |
| [[Review & Fix]] | A logged match needs editing | A corrected logged match |
| [[Configuration Editor]] | The roster or vocabulary changed | Updated shared setup |

## What each tab needs before it shows anything

| Tab | Needs |
| --- | --- |
| Log Match | A roster, moves, ties, and score codes |
| Tabulate & Report | At least one logged match |
| Search | Tabulated results |
| Combine Clips | Tabulated results |
| Pattern Map | Tabulated results |
| Trends | Tabulated results with match dates |
| Review & Fix | At least one logged match |
| Config Editor | Nothing beyond a reachable server |

If a tab looks empty, run **Tabulate & Report** first. If it is still empty, see
[[Troubleshooting]].

## Keyboard and browser conventions

| Action | Shortcut |
| --- | --- |
| Play / pause preview | **Space** |
| Mark sequence start | **S** |
| Mark sequence end | **E** |
| Add sequence (Log Match) | **Enter** |
| Add or update sequence (Review & Fix) | **Enter** |

Shortcuts are ignored while you are typing in a field, and while the browser tab
is in the background. A preview can take a few seconds to start while MatStat
prepares the film for streaming.

Controls show an outline when you reach them with **Tab**, so keyboard focus is
easy to follow. Long jobs report progress in the status line as well as in the
progress bar.

**Readability.** The theme selector sits at the top of the **Config Editor** and
changes only your browser. It includes **High Contrast (dark)** and **High
Contrast (light)** for projectors, bright rooms, and anyone who finds the regular
themes hard to read. The app also follows your computer's dark-mode and
"increase contrast" settings until you pick a theme yourself. See
[[Configuration Editor#Appearance]].

## Logging out and sessions

Only one session is active at a time. Signing in on a second device is refused
until the first session logs out or expires (12 hours by default). The **Log
out** button is in the header.

---

Next: [[Log Match]].
