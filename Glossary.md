# Glossary

These are the words MatStat uses. A few of them mean something slightly
different here than they do in the room, so each entry links to the page that
explains the job.

## Matches and exchanges

A **match** is one film logged from one wrestler's point of view, optionally with
their opponent. An **exchange** (also called a sequence) is one scored slice of
that match: a start time, an end time, a position, moves by both wrestlers, and
score codes.

| Term | Meaning |
| --- | --- |
| **Main wrestler** | The athlete whose side of the match you are logging. Their results are the ones the match counts toward. |
| **Opponent** | The other athlete. Adding one turns on dual-wrestler mode. |
| **Dual-wrestler mode** | Logging both wrestlers in one pass. The match is named `main / opponent`, with `(W)` on whoever won. |
| **Attacking** | The main wrestler is pressing the action in this exchange. |
| **Defending** | The main wrestler is countering or escaping. |
| **Tie-up / position** | The starting position, such as `collar tie`, `underhook`, or `front headlock`. |
| **Move** | A technique from the move list, such as `double`, `sprawl`, or `go behind`. Leaving the list empty records `nothing`. |
| **Score code** | A code from the active ruleset, such as `T` (takedown), `E` (escape), `N2` (nearfall), or `PIN`. Leaving the list empty records `None`. |
| **Count** | How many times a move or score happened in one exchange. Two attempts at the same move are logged with a count of 2. |
| **Untagged video** | A film you have uploaded but not yet logged. |
| **Tagged video** | A match you have logged. It appears under **Logged Videos** in [[Review & Fix]]. |
| **Reel** | A highlight film built from matched exchanges or a Pattern Map selection. |
| **Preview** | The player inside MatStat. It takes a few seconds to prepare a film the first time. |

## Scoring and results

| Term | Meaning |
| --- | --- |
| **Ruleset** | A named set of score codes and point values, plus the pin bonus. The default is **Folkstyle**. |
| **Active ruleset** | The ruleset chosen in the [[Configuration Editor]]. New tabulations use it. |
| **Net points** | The main wrestler's points minus the opponent's, exchange by exchange. |
| **Adjusted net points** | Net points plus extras such as the pin bonus. See [[Mathematics]]. |
| **Pin bonus** | Extra points added to the winner of a pin. Set per ruleset; the default is 13. |
| **Tabulate** | Turn every logged match into the season's per-wrestler results. Until you tabulate, other tabs do not see a new match. |
| **Out of date (stale)** | The results were built before a setup change, usually a new ruleset. Tabulate again to refresh them. |
| **Unrecorded** | A match with no result recorded. It counts as neither a win nor a loss. |
| **Report** | The Excel workbook made by [[Tabulate & Report]], with a summary sheet, outcomes, and one sheet per wrestler. |

## Analysis

| Term | Meaning |
| --- | --- |
| **Pattern Map** | A chart that places matches or exchanges by the moves in them, so similar ones sit close together. |
| **Scope** | Which wrestlers the Pattern Map includes: all of them, one team, or one wrestler. |
| **Layout** | Whether the Pattern Map draws one dot per match or one per exchange. |
| **Rolling average** | The average of the last few matches, used on the [[Trends]] chart. The window sets how many matches it covers. |

## Using the app

| Term | Meaning |
| --- | --- |
| **Session** | Your login. Only one is active at a time, so a second login is refused until the first logs out or expires. |
| **Re-log** | Save changes to a match you have already logged, from [[Review & Fix]]. |

---

See also: [[Getting Started]] for the first walkthrough, and [[Mathematics]] for
how points are worked out.
