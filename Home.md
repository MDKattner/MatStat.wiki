# MatStat Wiki

MatStat is a browser app for a wrestling staff. It turns match film into
per-wrestler numbers, an Excel report, searchable video, and highlight reels for
a move or position.

You upload a match, mark each scoring exchange as you watch, and save. From
there you can tabulate the season, pull a report, and cut film. One installation
serves one coaching staff.

## Choose your path

| I want to… | Start here |
| --- | --- |
| Learn the app and tag my first match | [[Getting Started]] |
| Look up a term ("tie-up", "adjusted points") | [[Glossary]] |
| Log a match, tabulate, report, or cut film | [[User Manual]] |
| Install or upgrade a server | [[Deployment]] |
| Run, back up, or monitor an instance | [[Operations]] |
| Fix something that is broken | [[Troubleshooting]] |
| Call the HTTP API | [[API Reference]] |
| Work on the code | [[Developer Guide]] |
| Understand the statistics | [[Mathematics]] |

## The tabs

| Tab | What it does | Guide |
| --- | --- | --- |
| **Log Match** | Upload film and mark attacking and defending exchanges | [[Log Match]] |
| **Tabulate & Report** | Turn logged matches into report data and build the workbook | [[Tabulate & Report]] |
| **Combine Clips** | Find exchanges and cut a highlight reel | [[Combine Clips]] |
| **Search** | Filter sequences and export CSV | [[Search]] |
| **Pattern Map** | Compare each wrestler's mix of moves on a scatter plot | [[Pattern Map]] |
| **Trends** | Chart one wrestler's points across the season | [[Trends]] |
| **Review & Fix** | Correct a logged match, then tabulate again | [[Review & Fix]] |
| **Config Editor** (gear icon) | Moves, ties, wrestlers, teams, score codes, theme | [[Configuration Editor]] |

## How a match moves through MatStat

1. Upload the film in **Log Match**.
2. Mark each scoring exchange, describe it, and click **Finish & Log Match**.
3. Open **Tabulate & Report** so the match becomes part of the season's data.
4. Use **Search**, **Pattern Map**, **Trends**, and **Combine Clips** on the
   tabulated results.

If a match was logged wrong, correct it in **Review & Fix** and tabulate again.
The report and every analysis page read from the tabulated results, not from
the film directly.

## About this wiki

- Screenshots use a made-up six-wrestler roster (Falcons, Bears, Wolves) and
  test-pattern video. No real athlete data appears here.
- **Mathematics** explains how points are calculated; the workflow pages assume
  you only need the results.
- **Deployment** and **Operations** are for whoever runs the server. Everyone
  else can ignore them.
