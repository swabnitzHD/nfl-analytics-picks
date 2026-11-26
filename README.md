# NFL model picks: public, timestamped record

This repository contains only the **picks files** from a hobby NFL prediction model
(the "Elo + QB model"). It contains no model code. Each file is one run of predictions,
made before kickoff, for games that had not started yet.

Friends site with odds, picks and the graded track record:
https://nfl-analytics-psi.vercel.app

## How to check that a pick was made before kickoff

Don't trust the timestamps inside the files or the commit dates. Both come from the
computer that made them and could be set to anything. The proof is **when GitHub's
servers received the push**, which nobody outside GitHub can change:

- On the web: open this repository's **Activity** page,
  https://github.com/swabnitzHD/nfl-analytics-picks/activity, and look at the time of
  the push that added the file.
- Or with the GitHub CLI:
  `gh api repos/swabnitzHD/nfl-analytics-picks/activity`
  (`timestamp` is GitHub's server time; `after` is the commit the push delivered).

A pick counts toward the track record only if that push time is **before the game's
kickoff** (`kickoff_utc` in the file). Picks pushed after kickoff are listed as not
verified and are not graded.

Files are added once and never edited. Check any file's history with
`git log --follow <file>`.

## What's in a picks file

One row per game. The important columns:

| column | meaning |
|---|---|
| `game_id`, `season`, `week`, `kickoff_utc` | which game, and when it starts (UTC) |
| `home_team`, `away_team`, `home_qb_name`, `away_qb_name` | teams and the starting QBs the model assumed |
| `qb_source` | where those QBs came from (schedule, manual override, or the team's last starter) |
| `p_home` | the model's probability that the home team wins |
| `pred_spread` | the model's spread, **positive = home team favored** by that many points |
| `market_spread`, `home_moneyline`, `away_moneyline`, `market_p_home` | the betting market at the time of the pick (same sign convention) |
| `pick_made_utc` | when the file was written (self-reported) |
| `model`, `git_commit`, `code_sha` | which model and code version made the pick |

Honest note: in back-testing, this model does not beat the closing betting line.
These picks are a transparent record, not betting advice.
