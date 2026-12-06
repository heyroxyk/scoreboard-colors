# Scoreboard colors

A picker for choosing your team's colors on the SHL box score image. Pick your team, try a header color and an accent color, and see a mock of the image update as you type.

Open it at https://heyroxyk.github.io/scoreboard-colors/

When you like what you see, the button at the bottom opens the box score form with your team and colors filled in. Add your Discord username (and your webhook if you're signing up) and submit.

## Who is signed up

`signups.json` lists the teams that have box scores and any colors they chose. Don't edit it by hand: the discord-boxscores repo rewrites it on `main` whenever its watchers change (see its `docs/form-intake.md`). The page reads it on load, and falls back to `BAKED_SIGNUPS` in `index.html` if it can't. `BAKED_TEAMS` holds every team the form offers, with the colors the bot derives from each team's own; refresh it only when the league's teams or their colors change.
