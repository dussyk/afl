# AFL Betting Agent — 2026

Automated AFL match predictions, results tracking, and bet slip archive for the 2026 season.

## Weekly schedule

| When | What |
|---|---|
| Thursday noon (Dublin) | Team lists absorbed, predictions generated, bet slip posted to `#afl` Slack |
| Monday 9am (Dublin) | Round results scraped, bet outcomes tracked, digest posted to `#afl` Slack |

## Structure

```
predictions/   Weekly prediction files — YYYY-MM-DD-round-N.md
results/       Post-round results and bet outcome tracking — YYYY-MM-DD-round-N.md
data/          ELO ratings, historical form, season data (populated by local agent)
```

## How predictions work

The Thursday routine scrapes official AFL team selections, researches injury news and form,
and generates match predictions with confidence levels. Only bets with >=58% confidence are suggested.

Predictions cross-check against the local ELO + logistic regression + Kelly staking model.

## Local agent

Full betting model (ELO ratings, SQLite DB, Kelly staking) runs on local machine.
See the local `afl-betting-agent/` project for CLI commands.

## Season

2026 AFL Premiership
