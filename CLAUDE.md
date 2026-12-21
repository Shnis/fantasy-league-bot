# Fantasy league Instagram bot

A bot that runs once a day on GitHub Actions at noon Eastern. It reads a Sleeper fantasy basketball dynasty league, picks a post type for the day, has Claude write a headline and caption, renders a 1080x1350 graphic with Playwright (HTML/CSS screenshot), and publishes it to the league's Instagram account through Composio. The owner wants it to feel like a Bleacher Report or ESPN sports page.

## How it runs
- Sleeper league ID: `1337328114803425280` (NBA, dynasty, 10 teams). Sleeper's API is public and read-only.
- `.github/workflows/daily.yml` runs `python bot.py make`, commits `posts/`, then runs `python bot.py post` only if the repo variable `POST_ENABLED` is `true`.
- `make` writes `posts/<date>.jpg` and `posts/<date>.json` (headline and caption). Images are served to Instagram from raw.githubusercontent.com, so this repo must stay public.
- State in `posts/`: `used.json` (trades and weeks already covered), `snapshot.json` (yesterday's player points, used for daily locked-in scores), `<date>.posted`.
- Secrets (GitHub Actions; never put values in code, commits or chat): `ANTHROPIC_API_KEY`, `COMPOSIO_API_KEY`, `COMPOSIO_ACCOUNT_ID`, `COMPOSIO_USER_ID`. Model: `claude-haiku-5-5`.

## Demo previews
- Actions → daily-post → Run workflow with `demo` set to post types (e.g. `trade_grades,draft_review`) renders them with real headlines and captions into `posts/demo/`. A demo run never posts and never touches the daily post, `used.json` or the snapshot. Locally: `python bot.py demo <types>`.

## Weekly schedule (`pick_post`)
- Any day: trade grades for a trade completed in the last 48 hours come first.
- Mon: last week's final scores, else standings
- Tue: weekly awards, else power rankings
- Wed: player of the day, else trade grades, else waiver wire
- Thu: live matchup spotlight (head-to-head), else current scoreboard
- Fri: draft class report card (hits, hidden gems, busts so far; classes rotate weekly between the startup and rookie drafts), else trade flashback, else player of the day
- Sat: hypothetical trade idea (from roster position holes), else trade flashback, else player of the day
- Sun: power rankings, else player of the day

## Design
Purple and black court theme: a solid purple "painted lane" header holds the headline (Archivo Black, centered with balanced line breaks); jersey-style numerals in Anton; DM Sans text; faint court line art that rotates daily; box-score rules rather than rounded cards; the post type is a sentence-case tab centered on the lane edge. Layout kinds in `render_html`: `list`, `games`, `cards`, `grades`, `h2h`, `swap`, `player`, `draft`.
- Auto-fit: after fonts load, `FIT_JS` sizes the body under the header, then shrinks the headline and finally scales the body so nothing clips. Cards text wraps rather than running off the edge.
- Team logos: each team's Sleeper team logo (`metadata.avatar`), never the owner's account picture; a monogram badge when there is none.
- Player of the day: an illustrated jersey in the fantasy team's colors with a script word across the chest and the player's number. Jersey colors are read from the team logo with Pillow; `TEAM_STYLES` overrides them.
- Settings at the top of `bot.py`: `DISPLAY_NAMES` (show a different team name on Instagram) and `TEAM_STYLES`.

## Rules to keep
- Never read or post Sleeper player nicknames; some contain slurs.
- Keep the Claude safety check strict. A flagged post is skipped and its reason printed. "The Goypire" and "The Gimpy Gimlets" were flagged, so they are renamed in `DISPLAY_NAMES`.
- Hypothetical trade ideas must be labeled hypothetical, never presented as rumors.
- No real player photos or likenesses in graphics; player posts use the illustrated jersey.
- Headlines must not repeat the post-type label, and must be about the graphic's main feature (`lead` in the spec).
- Trade grade and power ranking takes must each make a different point.
- Traded picks from drafts that already happened show who was taken with them (`pick_result`), in trade grades and flashbacks.

## Status
- The first real post (2026-12-20 standings) was generated successfully. Instagram publishing through Composio (`INSTAGRAM_POST_IG_USER_MEDIA`, then `INSTAGRAM_POST_IG_USER_MEDIA_PUBLISH`) has not yet been confirmed on a live run.
- Newer post types (final scores, player of the day, matchup spotlight, trade idea, logos, jersey colors) were tested only on mock league data.
- The owner's Anthropic API key appeared in a screenshot; it should be revoked and replaced in Claude Console, with the `ANTHROPIC_API_KEY` secret updated.
- Not built yet: carousel posts (weekly recap), more layout variety, real NBA injury news for trade ideas.

## Testing
Install `requests playwright pillow` and run `python -m playwright install chromium`. Replace `bot.sleeper` and `bot.claude` with functions returning mock data, set `bot.TODAY`, call `bot.make()`, and look at the images in `posts/`. Render and look at every layout you change before committing.
