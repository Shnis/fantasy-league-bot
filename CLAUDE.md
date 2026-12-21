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

## Weekly schedule (`pick_post`)
- Any day: trade grades for a trade completed in the last 48 hours come first.
- Mon: final scores of the newest officially scored week (from the ledger), else standings
- Tue: final scores if Monday couldn't post them yet, else weekly awards, else power rankings
- Wed: player of the day, else trade grades, else waiver wire
- Thu: live matchup spotlight and scoreboard are switched off until saved lineups match an official week exactly (see Scores), so Thursday is a feature day for now
- Thu, Fri and Sat: a **feature** from the pool (`FEATURES`), else player of the day. `feature()` builds the three features that ran least recently (by the `type` saved in each day's json) and has Claude pick the best story, so posts keep changing. Pool: draft class report card (`draft_review`; the class featured least recently), trade flashback, hypothetical trade idea, rookie ladder, future pick bank, waiver wire wins, form guide (hot/cold vs season average), then and now (last season vs this one), throwback (photo-finish weeks, monster individual weeks, record scores, blowouts; each moment used once). The owner wants variety and creativity over a fixed format: add to the pool rather than pinning a day to one post.
- Sun: power rankings, else player of the day

## Design
Purple and black court theme: a solid purple "painted lane" header holds the headline (Archivo Black, centered with balanced line breaks); jersey-style numerals in Anton; DM Sans text; faint court line art that rotates daily; box-score rules rather than rounded cards; the post type is a sentence-case tab centered on the lane edge. Layout kinds in `render_html`: `list`, `games`, `cards`, `grades`, `h2h`, `swap`, `player`, `draft`.
- Auto-fit: after fonts load, `FIT_JS` sizes the body under the header, then shrinks the headline and finally scales the body so nothing clips. Cards text wraps rather than running off the edge.
- Team logos: each team's Sleeper team logo (`metadata.avatar`), never the owner's account picture; a monogram badge when there is none.
- Player of the day: an illustrated jersey in the fantasy team's colors with a script word across the chest and the player's number. Jersey colors are read from the team logo with Pillow; `TEAM_STYLES` overrides them.
- Settings at the top of `bot.py`: `DISPLAY_NAMES` (show a different team name on Instagram) and `TEAM_STYLES`.

## Scores (accuracy is non-negotiable)
- This league sets lineups daily with 6 starter slots, and a week's score is every game locked in by a starter that day. Sleeper's public `matchups` data does NOT keep that: its `points` add up whoever started on the last day, and `players_points` include bench games. Records rebuilt from it matched the official standings for none of the 10 teams in either season. Use `matchup_data` only for who played whom and today's starters.
- Exact sources only: official standings (roster `settings`: wins, losses, ties, fpts, fpts_against) and player game logs (`game_log`, `lines`).
- A week's final score is the change in a team's official points between ledger weeks (`week_final`); both sides of each game must agree or the week is not used. Records at the time come from the ledger. The ledger starts with week 8 of 2026, so week 9 is the first week with exact scores; weeks before that and 2025 have no exact weekly scores (2025 official season records, ties and champion are exact).
- Player numbers ("pts since added", player of the day/week, single-game throwbacks) are a player's own game-log points, whether started or not, and captions are told not to claim he was started. A player is credited to a team only if `held_since` shows that team has had him without a break since then.
- Scoring format: each starter (6 slots) counts ONE locked game per week (Sleeper's lock), so a player's weekly `players_points` is his locked game, not his week total.
- Live "locked so far" scores: `capture_lineups` saves Sleeper's live matchup points each day and, once a week is officially scored, checks the last saved live points against the official finals. Build the live post only after `lineups.json` shows a week with `checked` true.

## Rules to keep
- Never read or post Sleeper player nicknames; some contain slurs.
- Keep the Claude safety check strict. A flagged post is skipped and its reason printed. "The Goypire" and "The Gimpy Gimlets" were flagged, so they are renamed in `DISPLAY_NAMES`.
- Hypothetical trade ideas must be labeled hypothetical, never presented as rumors.
- No real player photos or likenesses in graphics; player posts use the illustrated jersey.
- Headlines must not repeat the post-type label, and must be about the graphic's main feature (`lead` in the spec).
- Trade grade and power ranking takes must each make a different point.
- Traded picks from drafts that already happened show who was taken with them (`pick_result`), in trade grades and flashbacks.
- Judge players on fantasy points per game from their game logs (`lines()`), not season totals, so injured players aren't made to look bad. Sleeper's bulk season totals (`season_stats`) lag for some players; use them only for the league-wide games count. Players need `min_games()` (a third of the season, at least 5) to be ranked, and hits, hidden gems and rookie ladder entries must also be steady (55% of games above the class's typical game), so one big night never makes a gem. Too few games shows as "Too soon to judge", never a bust. Injury status (`injury()`) shows as a tag. Draft cards show the team that drafted each player, with "→ now <team>" (or free agent) when he has moved; other player posts use the current team.
- Past seasons always use each owner's current team name and logo, never old team names (some old ones are offensive). `CENSORED` is only a backstop for an owner who has left.
- Throwback blowouts skip games where a team scored under half the weekly average (an unset lineup is not a story). Throwback labels state the true season rank ("2nd-best score this season"), never "best" unless it is.

## Status (as of 2026-12-21)
- 2026-12-21: feature pool, injury-aware per-game draft cards, league history posts and exact scoring (ledger) merged to main. Earlier week scores from Sleeper's matchups were wrong; today's original Monday post used them and was replaced by the noon run.
- All 13 post types render from live league data with auto-fit (nothing clips) and centered, balanced headlines. Real GitHub runs with Claude-written text succeeded for Monday final scores and for demo previews of trade grades, trade flashback, draft class and player spotlight (`posts/demo/`).
- Posting is off: the repo variable `POST_ENABLED` is not `true` yet. Instagram publishing through Composio (`INSTAGRAM_POST_IG_USER_MEDIA`, then `INSTAGRAM_POST_IG_USER_MEDIA_PUBLISH`) has never been confirmed on a live run.
- The owner says they replaced the Anthropic API key that appeared in a screenshot; confirm the new key is saved as the `ANTHROPIC_API_KEY` secret.
- To go live, the owner: checks the four secrets, adds the variable `POST_ENABLED` = `true`, then runs the workflow once or waits for noon Eastern. If the Instagram step fails, read that run's log.
- Cloud sessions can't read Actions variables or secrets; they can trigger runs and read run logs with `gh api`. The "fantasy-league-bot" cloud environment allows api.sleeper.app and sleepercdn.com for local previews.
- Known rough edge: captions can occasionally contradict the graphic (a draft class caption praised a pick the graphic listed under busts).
- Not built yet: carousel posts (weekly recap), more layout variety. The owner said real NBA injury news isn't needed; Sleeper's injury status is enough. There are no real rivalries in the league, so no rivalry posts.
- League history: Sleeper links this season (2026) to one earlier season (2025, champion now named Odysseus’ Men).

## Testing
Install `requests playwright pillow` and run `python -m playwright install chromium` (in Claude Code cloud sessions, launch the preinstalled browser with `executable_path="/opt/pw-browsers/chromium"` instead). Replace `bot.sleeper` and `bot.claude` with functions returning mock data, set `bot.TODAY`, call `bot.make()`, and look at the images in `posts/`. With Sleeper reachable, stub only `bot.claude` to preview real data; or run the workflow with the `demo` input for real captions. Don't leave `__pycache__/` in the repo. Render and look at every layout you change before committing.
