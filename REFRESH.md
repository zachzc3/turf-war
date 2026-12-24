# Refreshing Turf War

All the data is in `index.html`. Pushing a data refresh to `main` is approved in advance; anything else is not.

## When to do anything

Use the date in Arizona (America/Phoenix).

- **Tuesday, or a run started by hand on another day:** do the full refresh.
- **Sunday or Monday:** continue only if a postseason game has finished that `index.html` doesn't record, or Week 18 is fully over and the seeds on the page aren't final yet. Otherwise stop and report "nothing to do today".
- **If `ACTUAL.sb` is filled in and live:** the season is finished. Stop and report that this schedule can be turned off.

## 1. Start clean

`git status --short`, then `git pull --ff-only`. If `index.html` has uncommitted changes, stop and report.

## 2. Get the data

- **Standings and seeds:** https://site.api.espn.com/apis/v2/sports/football/nfl/standings?season=2026&seasontype=2&level=2 (each entry's stats `playoffSeed`, 1 to 16, and `overall`, W-L or W-L-T).
- **Games:** https://site.api.espn.com/apis/site/v2/sports/football/nfl/scoreboard?seasontype=2&week=N&dates=2026 for the regular season. Postseason: `seasontype=3` with week 1 wild card, 2 divisional, 3 conference championships, 5 Super Bowl (ignore the Pro Bowl). Trust only completed games, and check that the season, type and week returned are the ones asked for.
- **Power ratings:** https://playoffpicture.org/nfl/power-rankings/ (the rating column; it uses the Unicode minus sign). If it can't be read, keep the old ratings and say so on the page and in the report.

If ESPN can't be reached, change nothing and report exactly what failed.

## 3. Edit only these values

Use team nicknames spelled as they are in the file ("49ers", "Commanders").

- `ACTUAL.seeds.AFC` / `.NFC`: the top 7 in seed order. Once the regular season is over these are final; don't change them during the playoffs.
- `ACTUAL.seedsAsOf`: for example `'Dec 22, 2026 (after Week 15)'`, naming any game still to play. After Week 18, say the seeds are final.
- `const ratings`: all 32 teams as `["Team",[W,L],rating]` or `["Team",[W,L,T],rating]`, with records from ESPN.
- `const schedule`: remove completed regular-season games and keep the rest as `[week,"Away","Home"]`, checked against ESPN. An empty list is right after Week 18, and makes the page use the final seeds and real playoff results.
- `baseline`: the `.concat([...])` lists hold seeds 8 to 16 of each conference in order. With the 7 seeds, each conference must have exactly 16 different teams.
- "Model and sources": the standings date, the ratings date and the "conference order" date. Also the "Change any result in Weeks N–18" text when the first remaining week changes.
- Playoff results, winners' nicknames, only from completed games; leave the rest `null`:
  - `ACTUAL.wc[conf]` = [winner of the 2-7 game, winner of 3-6, winner of 4-5]
  - `ACTUAL.div[conf]` = [winner of the game without the 1 seed, winner of the 1 seed's game]
  - `ACTUAL.conf[conf]` = conference champion
  - `ACTUAL.sb` = Super Bowl winner

## 4. Check before committing

- All 32 teams are in `ratings`, and total wins equal total losses.
- During the regular season, each team's games played plus games left in `schedule` is 17.
- `git diff` shows only the values listed above.
- At least five records or results match ESPN.
- Serve the folder (`python3 -m http.server`) and open it in a real browser, at 375 px and at desktop width. Click through Pool standings, Playoff Machine, Odds & Rooting Guide and Brackets: no console errors, no sideways scrolling. If no browser is available, at least confirm that the page's scripts parse (for example `node --check` on the extracted script) and say in the report that the browser check was not done.

If a check fails and can't be fixed within the data values, run `git checkout -- index.html` and report instead of publishing.

## 5. Publish

If no data changed (a new date alone is not a change), stop and report that. Otherwise stage only `index.html`, commit as "Week N update: seeds, records, ratings, remaining schedule" or "Playoff update: <round>", and push to `main`. If the push is refused, stop and report the exact error; never force-push, and don't leave the update on another branch without saying so.

Then fetch the live page every 15 seconds, for up to 5 minutes, until it shows the new "as of" date.

## 6. Report

A few plain lines: the pool leader and each player's points before and after, what changed, the live link, what was checked, and anything skipped.
