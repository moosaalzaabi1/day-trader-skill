# Quickstart

The ten-minute path from a clean machine to your first paper day trade.
Nothing here risks money: paper trading is the default, and no order
goes anywhere until you type yes for it.

## 0. What you need

- Claude Code (or paste any SKILL.md into a chat for the method alone)
- Python 3.8 or newer: check with `python3 --version`
- Ten minutes

## 1. Install

Paste this into Claude:

```
https://github.com/Jakeschincariol/day-trader-skill

install skill
```

Or, in Claude Code:

```
/plugin marketplace add Jakeschincariol/day-trader-skill
/plugin install day-trader-skill@day-trader-skill
```

Prefer plain folder copies, or project-local installs? See the Install
section of the README.

## 2. One-time setup (two minutes)

SEC asks every script that reads EDGAR to identify itself. Put your
name and email in `trader/config.json`:

```json
"sec_user_agent": "Your Name you@example.com"
```

Then prove the install is healthy, offline, no keys needed:

```bash
python3 -m unittest discover -s tests -v
```

All green means the tools and fixtures arrived intact.

## 3. Your first paper day trade (five minutes)

One trade, start to finish:

1. `/trader-scanner` at 10:15 AM ET scans the whole universe for
   opening-range breakouts and other setups, and writes the candidates
   to `trader/`.
2. `/trader-news` pulls the morning's headlines on the names that
   surfaced, so you know what is moving them.
3. `/trader-entry` watches the setup bar by bar and says the moment
   to get in.
4. `/trader-exit` sets the stop and the target before you enter.
5. `/trader-timemachine` replays the rest of the session 10,000 times
   plus every past day the same setup fired, and gives you the honest odds.
6. `/trader-budget` sizes the position to your budget and max loss per trade.
7. `/trader-risk` checks the order against your limits. PASS or BLOCK.
8. `/trader-broker` shows the exact ticket. Read it. Only if you mean it,
   type yes for that order. Nothing goes through without that yes.
9. `/trader-alerts` rings on the stop, the target, and the close.

## 4. Put the watchers to work

On a schedule:

- `/trader-news` flags headlines on what you trade
- `/trader-pelosi` alerts when a new congressional trade disclosure posts
- `/trader-alerts` rings at your price levels

## 5. When, and only when, you are ready for real money

- Set `"paper": false` deliberately, knowing what it means
- Keep the brokerage connector on "Needs approval", never "Always allow"
- Start with money you can afford to lose, sized by `/trader-budget`

## The fine print, once more

Not financial advice. These skills read public data and do arithmetic.
You can lose money. No trade goes through until you type yes for that
exact order. The README's Fine print section has the full list.
