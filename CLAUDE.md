# Fantasy league Instagram bot

A bot that runs once a day on GitHub Actions at noon Eastern. It reads a Sleeper fantasy basketball dynasty league, picks a post type for the day, has Claude write a headline and caption, renders a 1080x1350 graphic with Playwright (HTML/CSS screenshot), and publishes it to the league's Instagram account through Composio. The owner wants it to feel like a Bleacher Report or ESPN sports page.

## How it runs
- Sleeper league ID: `1337328114803425280` (NBA, dynasty, 10 teams). Sleeper's API is public and read-only.
- `.github/workflows/daily.yml` runs `python bot.py make`, commits `posts/`, then runs `python bot.py post` only if the repo variable `POST_ENABLED` is `true`.
- `make` writes `posts/<date>.jpg` and `posts/<date>.json` (headline, caption, and the post `type`/`variant`, which the feature rotation reads back). Images are served to Instagram from raw.githubusercontent.com, so this repo must stay public.
- State in `posts/`: `used.json` (trades, weeks and moments already covered), `ledger.json` (official standings after each scored week; the only source of exact weekly scores), `lineups.json` (each day's starters, saved because Sleeper keeps no lineup history), `<date>.posted`.
- Secrets (GitHub Actions; never put values in code, commits or chat): `ANTHROPIC_API_KEY`, `COMPOSIO_API_KEY`, `COMPOSIO_ACCOUNT_ID`, `COMPOSIO_USER_ID`. Model: `claude-haiku-5-5`.

## Demo previews
- Actions → daily-post → Run workflow with `demo` set to post types (e.g. `trade_grades,draft_review`) renders them with real headlines and captions into `posts/demo/`. A demo run never posts and never touches the daily post, `used.json` or the snapshot. Locally: `python bot.py demo <types>`.

## Schedule (`pick_post`): variety first
- The owner wants unique, creative posts that change day to day, not the same template every week. Only two rules are fixed:
  - Any day: grades for a trade completed in the last 48 hours come first.
  - Mon (or Tue if Sleeper's scoring is late): final scores of a newly finished week, with records.
- Every other day is a **feature** from the pool (`FEATURES`): `feature()` builds the three post types that have gone longest without running (by the `type` saved in each day's json) and has Claude pick the best story. Pool: draft class report card, trade flashback, hypothetical trade idea, rookie ladder, future pick bank, waiver wire wins, form guide, then and now, throwback (exact photo finishes, record scores and blowouts from both seasons with locked starters, monster single games), power rankings, weekly awards, player of the day, transaction wire, standings, trade grades from the last week. Fallbacks: player of the day, then standings.
- Added 2027-01-02 (owner's picks): lock report (best lock, perfect timing, the lock that hurt), coach of the year (official points / official potential points), luck index (real vs all-play record), playoff picture (games back, clinch math, remaining schedule strength), playoff odds (20,000 simulations from exact weekly scores; shows >99%/<1% unless clinched or eliminated by the math), projected draft order with pick owners, trade winners (incoming players' points since, picks-only sides skipped), youth movement (core age), matchup preview (this week's biggest game, last meeting), milestone watch (50-point nights, season highs, heaters, cold streaks excluding injured players).
- New post ideas go into the pool; don't pin a day to one post.

## Design
Purple and black court theme: a solid purple "painted lane" header holds the headline (Archivo Black, centered with balanced line breaks); jersey-style numerals in Anton; DM Sans text; faint court line art that rotates daily; box-score rules rather than rounded cards; the post type is a sentence-case tab centered on the lane edge. Layout kinds in `render_html`: `list`, `games`, `cards`, `grades`, `h2h`, `swap`, `player`, `draft`.
- Auto-fit: after fonts load, `FIT_JS` sizes the body under the header, then shrinks the headline and finally scales the body so nothing clips. Cards text wraps rather than running off the edge.
- Team logos: each team's Sleeper team logo (`metadata.avatar`), never the owner's account picture; a monogram badge when there is none.
- Player of the day: an illustrated jersey in the fantasy team's colors with a script word across the chest and the player's number. Jersey colors are read from the team logo with Pillow; `TEAM_STYLES` overrides them.
- Settings at the top of `bot.py`: `DISPLAY_NAMES` (show a different team name on Instagram) and `TEAM_STYLES`.

## Scores (accuracy is non-negotiable)
- Format: daily lineups, 6 starter slots, and each starter counts ONE locked game per week (or his last game if he never locked one). Bench players never count.
- Sleeper's v1 `matchups` data is wrong for past weeks here (its `points` and starters drift). Use it only for who played whom and today's starters.
- Exact weekly scores come from Sleeper's public GraphQL `matchup_legs_raw` (`legs()`, no login needed, the data the app uses). `exact_results()` rebuilds every team's record, points for and points against from it and uses it only if all of them equal the official standings; on 2026-12-21 they matched for all 10 teams in 2026 (weeks 1-8) and 2025 (weeks 1-17). The two 2025 ties were both in week 1.
- `locked_starters()` lists each starter's locked game (`starters_games` game id, scored from the game log) and is shown only when the six add up exactly to the official team score (about 93% of 2026 team-weeks, 84% of 2025); otherwise posts show the team score alone.
- Every past game is scored with its own season's rules (`season_rules()`): 2025 took 2 points off for a technical foul and 2 for a flagrant; 2026 takes nothing for a technical and 1 for a flagrant.
- Backup for this season: `ledger.json` saves the official standings every run; a week's final is the change in points for/against (`week_final` falls back to it).
- Records shown are after the week on final scores, and going into the week on throwbacks (none for week 1).
- Player numbers ("pts since added", player of the day/week, single-game throwbacks) are a player's own game-log points, whether started or not; captions must not say a team banked them. A player is credited to a team only if `held_since` shows that team has had him without a break since then.
- Live "locked so far" scores: `capture_lineups` saves Sleeper's live points each day and, once a week is scored, checks the last saved values against the official finals. Build the live Thursday post only after `lineups.json` shows a week with `checked` true.

## Rules to keep
- Never read or post Sleeper player nicknames; some contain slurs.
- Keep the Claude safety check strict. A flagged post is skipped and its reason printed. "The Goypire" and "The Gimpy Gimlets" were flagged, so they are renamed in `DISPLAY_NAMES`.
- Hypothetical trade ideas must be labeled hypothetical, never presented as rumors. They must be deals both owners would genuinely consider: `dynasty_values()` values players on production (this season's game logs blended with last season's), a four-season aging curve and health, weighting stars above role players like trade calculators; `team_status()` labels teams contending / in the middle / rebuilding; `trade_idea()` needs both sides to gain by their own priorities and the neutral value to be within about 12% (a pick can even it). Never pair a star with a fading veteran just to fill positions. Production weights the last 15 games as much as the season; last season counts only for players 25+ or when it was better; replacement level is about the 100th-best player; neutral value is 30% now / 70% future with retirement risk past 35 (owner feedback: 21-year-old breakout Collin Murray-Boyles had been badly undervalued). Only contenders take on players 33+, rebuilders must get younger and 28 or under, and players from recent trade ideas are skipped.
- No real player photos or likenesses in graphics; player posts use the illustrated jersey.
- Headlines must not repeat the post-type label, and must be about the graphic's main feature (`lead` in the spec).
- Trade grade and power ranking takes must each make a different point.
- Traded picks from drafts that already happened show who was taken with them (`pick_result`), in trade grades and flashbacks.
- Judge players on fantasy points per game from their game logs (`lines()`), not season totals, so injured players aren't made to look bad. Sleeper's bulk season totals (`season_stats`) lag for some players; use them only for the league-wide games count. Players need `min_games()` (a third of the season, at least 5) to be ranked, and hits, hidden gems and rookie ladder entries must also be steady (55% of games above the class's typical game), so one big night never makes a gem. Too few games shows as "Too soon to judge", never a bust. Injury status (`injury()`) shows as a tag. Draft cards show the team that drafted each player, with "→ now <team>" (or free agent) when he has moved; other player posts use the current team.
- Past seasons always use each owner's current team name and logo, never old team names (some old ones are offensive). `CENSORED` is only a backstop for an owner who has left.
- Throwback blowouts skip games where a team scored under half the weekly average (an unset lineup is not a story). Throwback labels state the true season rank ("2nd-best score this season"), never "best" unless it is.

## Status (as of 2026-12-21)
- 2026-12-21: feature pool, injury-aware per-game draft cards, league history posts and exact scoring (ledger) merged to main. Earlier week scores from Sleeper's v1 matchups were wrong (today's 1am Monday post had Coop Flagg beating Tank Commanders; it was really 148.0-143.5 Tank); every score now comes from verified matchup legs.
- All 13 post types render from live league data with auto-fit (nothing clips) and centered, balanced headlines. Real GitHub runs with Claude-written text succeeded for Monday final scores and for demo previews of trade grades, trade flashback, draft class and player spotlight (`posts/demo/`).
- Posting is LIVE since 2026-12-21: `POST_ENABLED` is `true` and the first Instagram post (standings) went out through Composio. The Composio API key needs "Tool execution" write permission (a key without it gets 403; a wrong key gets 401). Posting failures now print Composio's own error.
- Timing: GitHub starts scheduled runs late (27-43 min on 2026-12-21..24) and can skip one. The main cron is 10:17 Eastern (moved from 11:17 after a 43-minute delay on 2026-12-24); scheduled runs build the post, then `post()` waits until 12:00 Eastern to publish. Crons at 12:47 and 14:17 are backups that post only if nothing went out that day. Manual runs post immediately, and a manual post means that day's noon run skips.
- A run that builds a post but doesn't publish it no longer uses up its story: the next run that day frees the key saved in `<date>.json`.
- The owner says they replaced the Anthropic API key that appeared in a screenshot; confirm the new key is saved as the `ANTHROPIC_API_KEY` secret.
- Cloud sessions can't read Actions variables or secrets; they can trigger runs and read run logs with `gh api`. The "fantasy-league-bot" cloud environment allows api.sleeper.app and sleepercdn.com for local previews.
- Known rough edge: captions can occasionally contradict the graphic (a draft class caption praised a pick the graphic listed under busts).
- Not built yet: carousel posts (weekly recap), more layout variety. The owner said real NBA injury news isn't needed; Sleeper's injury status is enough. There are no real rivalries in the league, so no rivalry posts.
- League history: Sleeper links this season (2026) to one earlier season (2025, champion now named Odysseus’ Men).

## Testing
Install `requests playwright pillow` and run `python -m playwright install chromium` (in Claude Code cloud sessions, launch the preinstalled browser with `executable_path="/opt/pw-browsers/chromium"` instead). Replace `bot.sleeper` and `bot.claude` with functions returning mock data, set `bot.TODAY`, call `bot.make()`, and look at the images in `posts/`. With Sleeper reachable, stub only `bot.claude` to preview real data; or run the workflow with the `demo` input for real captions. Don't leave `__pycache__/` in the repo. Render and look at every layout you change before committing.
