# Configuration Editor

The **Config Editor** is the gear dialog in the header. It owns the vocabulary
and roster that every other tab reads: moves, ties, wrestlers, teams, rulesets,
and the active ruleset.

> **Audience:** Coaches and data-entry users with permission to change the
> shared configuration.

![Config Editor dialog with moves, ties, wrestlers, teams, and ruleset outcomes](images/config-editor.png)

## Open and save

1. Click the **gear** icon.
2. Edit one or more sections.
3. Click **Save**.

**Cancel** discards the dialog's unsaved edits. Saving writes two files:

| File | Contents |
| --- | --- |
| `cfg/config.json` | `active_ruleset`, `moves`, `ties`, and `rulesets` (outcomes + `pin_points`). |
| `cfg/Wrestlers.json` | `wrestlers` and `teams`. This is PII; never commit a real roster. |

The save is two requests: `PUT /api/config`, then
`PUT /api/config/wrestlers`. If the first succeeds and the second fails, the
dialog warns you that config changes were saved but the roster was not, and
reloads the roster from disk so a retry is meaningful.

On success the app broadcasts `configs-updated`; every tab reloads its lists
without a page refresh.

## Appearance

The **Theme** selector at the top of the dialog changes the look of the web app
for the current browser only. It is applied immediately and saved to
`localStorage`, so it survives reloads but does not change the server, the
stored config, or what other users and devices see.

Until you pick a theme, the app follows the operating system: **Catppuccin
Mocha** when the desktop is in dark mode and **Catppuccin Latte** when it is in
light mode. If the OS switches mode and you have never chosen a theme, the app
switches with it. Picking any theme in the list, including one of the
Catppuccin options, pins that choice until you pick another.

**High Contrast (dark)** and **High Contrast (light)** are the accessibility
choices, modelled on VS Code's Default High Contrast themes. They use pure black
or white backgrounds, hard borders, and saturated accents so every text pair
clears WCAG AA with room to spare (the dark variant stays above 8:1 throughout).
Pick one if the regular palettes are hard to read, for example on a projector,
in a bright room, or when you use a high-contrast display setting.

You do not have to pick one manually. With no saved theme, the app also follows
the operating system's **increase contrast** setting: when the desktop asks for
more contrast, the app starts in the High Contrast theme that matches the
current light/dark mode, and it switches to it live if you turn that setting on
while the app is open. An explicit theme choice always wins over the OS
setting; choose one of the regular themes to get them back.

The other choices are Neofusion, Dracula, Nord, Gruvbox Dark, Tokyo Night, One
Dark, Solarized Dark, and GitHub Dark. The choice also carries over to the login
page on the same browser. Charts re-render with the active theme when they are
loaded again.

## Moves

The technique vocabulary used by **Main Wrestler Moves** and **Opponent
Moves**.

- **Add** — enter a new move.
- **Edit** — select an entry, then rename it.
- **Delete** — select an entry, confirm.

Moves are matched as substrings by default in Search and Combine Clips, so
`double` also finds `blast double` unless exact matching is requested through the
API. Prefer distinct, unambiguous names.

## Ties

The starting-position vocabulary used by **Main Tie/Position** and the opponent
tie in dual mode.

- **Add**, **Edit**, **Delete** behave like moves.
- Tie filters are **exact**, not substring.
- Keep names consistent with how your staff talks: `collar tie`, `underhook`,
  `front headlock`.

## Wrestlers

The roster used for tagging, reports, and team membership.

- **Add** an athlete before logging their first match.
- **Edit** renames the roster entry.
- **Delete** removes it from the roster.

> Renaming or deleting a wrestler does **not** rewrite existing tagged video
> titles or compiled rows. Those keep the old name until you re-log the match
> (or remove the old compiled rows). Plan roster renames between seasons, or use
> [[Review & Fix]] on affected matches.

## Teams

Teams group wrestlers for filtering and reporting.

- **Add** — create a team.
- **Rename** — select a team, then enter a new name.
- **Delete** — remove the team. Wrestlers stay in the roster.
- **Members** — select a team, then edit a comma-separated member list.

Member names are trimmed, deduplicated, and emptied entries dropped. A member
who is **not** in the wrestler list is dropped on save. Team membership does not
restrict who can be logged against whom.

## Ruleset outcomes

This section defines the scorebook.

1. Pick a **Ruleset**.
2. Set **Pin points** (the pin bonus; default `13`).
3. Select an outcome entry and **Edit**, or **Add** a new one.

An outcome has:

| Field | Meaning |
| --- | --- |
| **Code** | The scorebook code stored in the video and compiled rows, e.g. `T`, `E`, `N2`, `PIN`. |
| **Points** | Integer points for the main wrestler when this code is recorded. |
| **Description** | Human label shown in reports. |
| **Counts as pin** | Marks the outcome as a pin for pin counting and the adjusted-points bonus. |

Codes and names cannot contain `:`, `,`, `/`, `\`, or control characters,
because those delimit chapter titles and stored move/score fields. Points must fit in a signed
16-bit integer.

## Active ruleset

The **Active Ruleset** dropdown selects the ruleset used for new tabulations and
for the outcome list in the tagging tabs.

Changing it does **not** rewrite stored points. Instead:

1. `manifest.json` still records the old ruleset hash.
2. The header banner appears: compiled data uses another ruleset.
3. Re-tabulate in [[Tabulate & Report]] to apply the new points.

```mermaid
flowchart LR
    A[Edit config] --> B[PUT /api/config]
    B --> C[PUT /api/config/wrestlers]
    C --> D[configs-updated event]
    D --> E[All tabs reload lists]
    B --> F{Active ruleset changed?}
    F -->|Yes| G[Banner: compiled data stale]
    G --> H[Re-tabulate]
```

## File format

`cfg/config.json` is a single object:

```json
{
  "active_ruleset": "Folkstyle",
  "moves": ["double", "high crotch", "sprawl"],
  "ties": ["collar tie", "underhook", "front headlock"],
  "rulesets": {
    "Folkstyle": {
      "description": "NCAA folkstyle",
      "pin_points": 13,
      "outcomes": {
        "T": {"points": 3, "description": "Takedown", "counts_as_pin": false},
        "E": {"points": 1, "description": "Escape (earned only)", "counts_as_pin": false},
        "PIN": {"points": 0, "description": "Pin", "counts_as_pin": true}
      }
    }
  }
}
```

`cfg/Wrestlers.json` is:

```json
{
  "wrestlers": ["Alex Carter", "Jordan Lee"],
  "teams": {"Falcons": ["Alex Carter"], "Bears": ["Jordan Lee"]}
}
```

If `Wrestlers.json` is absent, the loader falls back to a bundled example. The
NixOS module seeds packaged `cfg/` files only when they do not already exist, so
upgrades never overwrite your edits.

## Rules of thumb

- Add vocabulary **before** a tagging session, not during it.
- Do not rename a move mid-season unless you accept that old compiled rows keep the old
  spelling.
- Keep one canonical spelling per technique; substring matching is literal.
- Back up `cfg/` before large edits. It is small and irreplaceable.
- Use a ruleset change as a deliberate, documented event, followed by a full
  re-tabulation.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Could not save config." | Check that `cfg/config.json` is writable by the service user. |
| "Could not save wrestlers. Config changes were saved." | The roster write failed; fix permissions and retry. |
| "must not contain ':' …" | Remove delimiters from names, codes, or teams. |
| A team member disappeared | Members not in the wrestler list are dropped by design. Add the wrestler first. |
| New move does not appear in Log Match | Reload after saving; the `configs-updated` event should refresh it automatically. |
| Old matches show an old wrestler or move name | Configuration changes do not rewrite tagged videos or compiled rows. Re-log or re-tabulate as needed. |
| Banner says compiled data is stale | Expected after a ruleset change. Re-tabulate. |

---

Next: [[Deployment]] if you administer the server, or [[User Manual]] for the
workflow index.
