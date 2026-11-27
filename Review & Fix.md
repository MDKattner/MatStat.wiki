# Review & Fix

**Review & Fix** changes a match you have already logged. Use it when an exchange
was mistimed or miscoded, when one is missing, or when the result or date is
wrong. You can save the correction on its own, and tabulate again from the same
page.

> **Who this page is for:** coaches and data-entry staff.

![Review & Fix with a logged match selected and its exchanges listed](images/review-fix.png)

## What you can change

- Main wrestler, opponent, result, and match date.
- The times, attacking or defending, position, moves, and scores of any exchange.
- Add, change, or remove individual exchanges.
- Delete the logged match entirely.

Tabulated results are never edited directly. Fix the logged match, then tabulate.

## Open a match

1. Open **Review & Fix**.
2. Pick a match under **Logged Videos**. This list is every match you have
   logged, not just the ones in the latest report.
3. The title, result, date, and all exchanges load into the editor, and the
   player loads the film.

The status line tells you how many logged matches you have.

## Change the match details

Change **Main Wrestler**, **Opponent**, **Result**, or **Match date** in the
right-hand card. The **Will log as:** preview updates as you type and shows the
name the match will carry, using the same rules as [[Log Match]].

Changing only these details is fine; you do not have to touch the exchanges.

## Change an exchange

1. Click an exchange under **Logged Sequences**.
2. Its values load into **Sequence Details**, and the row is highlighted.
3. Change the times, position, moves, or scores.
4. Click **Update Sequence** or press **Enter**.

The list re-sorts by start time after the update.

### Add an exchange

Set the times and details, then click **Add Sequence**, or press **Enter** with
no row selected. The **Sequence Review** dialog gives you **Re-do Sequence** to
go back and adjust, or **New Sequence** to keep it.

### Remove an exchange

Select it, click **Delete Sequence**, and confirm.

### Rules for times

- The start must be before the end.
- An exchange cannot overlap another one in the same match.
- Every time must fall inside the film's length.
- New exchanges are inserted in time order.

## Save the corrected match

Click **Re-log Match**. The app rebuilds the logged match with your changes. If
you changed any exchange, it rewrites the match's recorded exchanges as well. If
you changed only the match details, it updates those and leaves the exchanges
alone.

This can take a minute or two on a full match. The status line says when it is
done and reminds you to tabulate.

### Re-tabulate after saving

Two checkboxes decide whether the app tabulates for you:

- **Re-tabulate all sequences after re-logging** — tabulates as soon as the save
  finishes.
- **Re-tabulate stats after deleting this video** — tabulates after a delete.

If you leave **Re-tabulate** off, the status warns that the results are out of
date. Run **Tabulate All Logged Matches** in [[Tabulate & Report]] before you
search or produce a report.

## Delete a logged match

1. Select the match.
2. Click **Delete Video**.
3. Decide whether to tick **Re-tabulate stats after deleting this video**.
4. Confirm.

The match and its preview are removed. If you did not re-tabulate, the deleted
match stays in the results until the next tabulation, and the confirmation
dialog warns you about that.

Deleting is permanent. If the film matters, keep a backup; see [[Operations]].

## Fix in place, or start over?

| Situation | Better choice |
| --- | --- |
| One exchange has the wrong move | Fix it here. |
| The date or result was wrong | Fix it here. |
| The match was logged under the wrong wrestler | Fix the wrestler here. |
| You have a better copy of the film | Delete the logged match, upload the new file in [[Log Match]], and log it again. |
| You uploaded the wrong file | Delete it in [[Log Match]] and upload again. |

## If something goes wrong

| What you see | What to do |
| --- | --- |
| No matches listed | Nothing has been logged yet, or you are connected to the wrong server. |
| "Sequence overlaps another sequence." | Adjust the times so the ranges do not touch. |
| The save worked but the results did not change | Tabulate. Saving only updates the match. |
| A duration error when saving | The film is damaged or incomplete. Restore it from a backup and log the original again. |
| The save updated the details but not the exchanges | The editor had no exchanges loaded. Open the match and add them before saving. |
| A deleted match is still in the report | Tabulate and generate the report again. |
| "Tagged video already exists" in Log Match | The match is still logged. Fix or delete it here first. |

---

Next: [[Configuration Editor]].
