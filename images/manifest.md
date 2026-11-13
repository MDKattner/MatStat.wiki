# Image manifest

Every screenshot in `images/` is captured from a **synthetic demo dataset**:
fabricated wrestlers, fabricated teams, and test-pattern video. No real athlete
names, film, or PII appear anywhere in this wiki.

## Dataset

| Item | Values |
| --- | --- |
| Wrestlers | Alex Carter, Casey Brooks, Jordan Lee, Morgan Hale, Riley Quinn, Sam Rivera |
| Teams | Falcons, Bears, Wolves |
| Matches | Six tagged dual/single matches plus one untagged upload |
| Ruleset | Folkstyle (default) |
| Machine | Playwright Chromium, viewport 1440 × 900, device scale 1 |
| Data root | A throwaway tree pointed to by `MATSTAT_ROOT`; never the real `vids/`, `stats/`, or `cfg/` |

The data root contained `cfg/`, `vids/{untaged,taged,clips}`,
`stats/{wrestler_data,reports}`, and `tmp/`, with a compiled SQLite database
(`stats/wrestler_data/matstat.db`) and a generated `Team_Stats` report so the
analysis tabs had real rows to render.

## Files

| File | Page | Shows |
| --- | --- | --- |
| `log-match.png` | [[Log Match]] | Dual-wrestler setup, two logged sequences, live preview |
| `tabulate-report.png` | [[Tabulate & Report]] | Successful compile and a generated workbook |
| `combine-clips.png` | [[Combine Clips]] | Filter panel, matched sequences, generated reel |
| `search.png` | [[Search]] | Result list with a sequence previewing in the player |
| `pattern-map.png` | [[Pattern Map]] | PCA scatter on square, equal-scale axes |
| `trends.png` | [[Trends]] | Per-match points, cumulative and rolling averages |
| `review-fix.png` | [[Review & Fix]] | Tagged match loaded with its sequence list |
| `config-editor.png` | [[Configuration Editor]] | Moves, ties, wrestlers, teams, and ruleset outcomes |

All images are PNG, `1440 × 900`, 8-bit RGB, and unretouched browser captures.

## Reproducing

The capture script lives at
`.opencode/skills/update-wiki/scripts/capture_screenshots.py` and needs the
Playwright browsers from the Nix dev shell. The recipe is:

1. Build a synthetic data root with `cfg/config.json`,
   `cfg/Wrestlers.json`, the MKV fixtures, and a report (the compile endpoint
   creates `stats/wrestler_data/matstat.db`).
2. Start the app against it:
   `MATSTAT_ROOT=<demo> MATSTAT_AUTH=off uvicorn scripts.web.app:app`.
3. Use Playwright to open each tab, perform the interaction the page documents,
   and screenshot the viewport at 1440 × 900.
4. Save into `wiki/images/` with the names above.

If you regenerate a screenshot, keep the filename and dimensions so the wiki
pages do not need edits. Never point the capture at a real deployment.

---

See [[Home]] for the wiki index.
