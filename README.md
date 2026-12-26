# townsquare-to-clocktracker

A one-page converter that takes a Blood on the Clocktower game from
[townsquare](https://github.com/bra1n/townsquare) (clocktower.online) and brings it into
[ClockTracker](https://github.com/lindsaykwardell/clocktracker).

## Use it

1. In townsquare, open the menu, go to the **Help** tab, click **Game State JSON**, then **Copy JSON**.
2. Open the converter (`index.html`, or this repository's GitHub Pages site) and paste it in.
3. Fill in the date, the result and where you played.
4. Pick one:
   - **Open in ClockTracker**: opens ClockTracker's Add Game editor in a new tab with the whole
     grimoire filled in: each seat's player, character, alignment, death, ghost vote and reminder
     tokens, plus demon bluffs and Fabled. Log in if asked, check it and save. ClockTracker marks
     you as the Storyteller; change that if you played.
   - **Download CSV**: a file in ClockTracker's own import template, for
     Add Game, Import multiple games, Upload template. That template keeps only your own
     character, so the full grimoire is written into the notes.

## What it fills in

townsquare doesn't record alignment, the winner or the date, so:

- Alignment comes from each character's team (Townsfolk and Outsiders good, Minions and Demons
  evil, Travelers neutral), overridden by a "Good" or "Evil" reminder token on the player.
- The date, result, location and storyteller come from the form.
- The Drunk's (or similar) second character isn't in townsquare's export; add it in ClockTracker.

## How it works

Everything runs in the browser; nothing is sent anywhere until you press a button.

- **Open in ClockTracker** posts the game as a form to
  `https://clocktracker.app/api/digital_grimoire/import`, the endpoint ClockTracker added for the
  botc.games grimoire. It isn't documented and could change.
- **Download CSV** writes the columns of ClockTracker's `public/import_template.csv`. Notes avoid
  semicolons, and the file has no trailing newline, because ClockTracker's importer guesses the
  delimiter and treats a blank last line as an extra game.

Character names and teams are bundled from both projects' character lists.

Not affiliated with townsquare, ClockTracker or The Pandemonium Institute.
