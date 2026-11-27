# Configuration Editor

The **Config Editor** is the gear dialog in the header. It holds the shared
vocabulary and roster that every other tab uses: moves, ties, wrestlers, teams,
and score codes. Only one person should change it at a time, because everyone
else sees the result.

> **Who this page is for:** staff allowed to change the shared setup.

![Config Editor dialog with moves, ties, wrestlers, teams, and ruleset outcomes](images/config-editor.png)

## Open and save

1. Click the **gear** icon.
2. Edit any of the sections.
3. Click **Save**.

**Cancel** throws away whatever you have not saved. When the save finishes, the
lists in every open tab refresh on their own, so there is no need to reload the
page.

If the dialog says the roster could not be saved but the rest was, your wrestler
and team changes did not go through. Press **Save** again; the list will reload
so you can see what is still missing.

## Appearance

The **Theme** picker at the top of the dialog changes how the app looks in your
browser only. It takes effect straight away and is remembered the next time you
open the app on the same computer. It does not change anything for other staff.

Until you choose a theme, the app follows your computer: the dark theme when
your desktop is in dark mode, the light theme when it is in light mode, and it
switches when your desktop does.

**High Contrast (dark)** and **High Contrast (light)** are for anyone who finds
the regular themes hard to read, such as on a projector, in a bright room, or
when the display is set to increase contrast. They use pure black or white
backgrounds, strong borders, and bright colours.

You do not have to pick one by hand. If your computer is set to increase
contrast and you have not chosen a theme, the app opens in the matching High
Contrast theme and changes to it while it is running. Choosing any theme
yourself overrides that until you choose another.

The other choices are Neofusion, Dracula, Nord, Gruvbox Dark, Tokyo Night, One
Dark, Solarized Dark, and GitHub Dark. Your choice also applies to the login page
in the same browser.

## Moves

The list of techniques that appears under **Main Wrestler Moves** and
**Opponent Moves**.

- **Add** a new move.
- **Edit** the selected move.
- **Delete** the selected move.

Move filters in [[Search]] and [[Combine Clips]] match part of a name, so
`double` also finds `blast double`. Keep names distinct so a search brings back
what you expect.

## Ties

The list of starting positions that appears under **Main Tie/Position** and, in
dual mode, for the opponent.

- **Add**, **Edit**, and **Delete** work the same way as moves.
- Tie filters must match exactly, so spelling and capitalisation should be
  consistent.

Use the words your staff actually say: `collar tie`, `underhook`,
`front headlock`.

## Wrestlers

The roster used for logging, reports, and team membership.

- **Add** an athlete before logging their first match.
- **Edit** renames the roster entry.
- **Delete** removes it from the roster.

Renaming or deleting a wrestler does not change matches you have already logged
or results you have already tabulated. Those keep the old name until you re-log
the match in [[Review & Fix]]. Plan renames for the off-season, or fix the
affected matches one by one.

## Teams

Teams group wrestlers so lists and reports can be narrowed.

- **Add** a team.
- **Rename** the selected team.
- **Delete** a team. The wrestlers stay on the roster.
- **Members** edits the team's list of names, separated by commas.

Names not on the wrestler list are dropped when you save, so add the wrestler
first. Being on a team does not limit who a wrestler can be logged against.

## Score codes

This section sets the scorebook.

1. Pick a **Ruleset**.
2. Set **Pin points**, the bonus added for a pin. The default is `13`.
3. Select a code and click **Edit**, or click **Add** for a new one.

Each code has:

| Field | Meaning |
| --- | --- |
| **Code** | The scorebook code, such as `T`, `E`, `N2`, or `PIN`. |
| **Points** | Whole points for the main wrestler when this code is recorded. |
| **Description** | The label shown in reports. |
| **Counts as pin** | Marks the code as a pin, for pin counts and the pin bonus. |

Codes and names cannot contain `:`, `,`, `/`, or `\`.

## Active ruleset

The **Active Ruleset** dropdown decides which ruleset new tabulations use and
which codes appear when you log a match.

Changing it does not change points that have already been calculated. A banner
appears to say the results were built with a different ruleset. Run **Tabulate
All Logged Matches** in [[Tabulate & Report]] to apply the new scoring.

## Good habits

- Add moves, ties, and wrestlers **before** a logging session, not during one.
- Do not rename a move mid-season unless you accept that already-tabulated
  results keep the old spelling.
- Pick one spelling per technique and stick to it.
- Treat a ruleset change as a planned step, followed by a full tabulation.
- Ask whoever runs your server to back up the setup before large changes. It is
  small and hard to recreate.

## If something goes wrong

| What you see | What to do |
| --- | --- |
| "Could not save config." | The server could not write the shared setup. Tell your administrator. |
| "Could not save wrestlers." | The roster did not save. Fix the problem, then save again. |
| An error about `:` or another character | Remove that character from the name or code. |
| A team member disappeared | They were not on the wrestler list. Add the wrestler, then the team member. |
| A new move is missing in Log Match | Reload the page if the lists did not refresh. |
| Old matches show an old name | Changing the setup does not rewrite logged matches or results. Re-log or tabulate as needed. |
| A banner says the results are out of date | The ruleset changed. Tabulate again. |

---

Next: [[Deployment]] if you run the server, or back to [[User Manual]].
