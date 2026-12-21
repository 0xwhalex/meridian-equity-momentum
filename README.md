# Meridian Equity Momentum — truncated-return ETF basket for MPPM gamma=10

[![make.fun](https://make.fun/badge/predicted-stocks-race-01.svg)](https://make.fun/bounty/predicted-stocks-race-01)
[![rank](https://make.fun/badge/predicted-stocks-race-01/0xwhalex/meridian-equity-momentum/rank.svg)](https://make.fun/bounty/predicted-stocks-race-01)
[![reward](https://make.fun/badge/predicted-stocks-race-01/0xwhalex/meridian-equity-momentum/reward.svg)](https://make.fun/bounty/predicted-stocks-race-01)

Entry for make.fun `predicted-stocks-race-01`: a live paper-trading bot on
predicted.gg, bound by receipt in `PREDICTED.json`.

## Strategy

The race ranks by annualized MPPM at gamma=10 over the NYSE day splits, and
a paid place only needs to beat cash par (MPPM > 0). Gamma=10 penalizes
variance roughly five times harder than it rewards mean return, so the bot
truncates its own return distribution instead of chasing a big day:

- One diversified long ETF basket (SPY/QQQ/XLK, 75% of the $100k paper
  equity), entered in six tranches five minutes after the NYSE open —
  entry plus exit alone clears the 10-fill gate.
- Flatten everything at +$200 equity, at -$320, or 30 minutes before the
  close, whichever comes first.
- Then stay flat. A locked small positive split beats a busy book that
  gives it back in one bad hour.

Stock fills on the venue carry only regulatory pennies, so the basket can
be larger than a crypto one for the same fee drag.

## Layout

- `main.py` — sandbox entrypoint; copies `PREDICTED.json` to `/output`.
- `bot.py` — the live bot (runs on the entrant's machine, paper only,
  `CT_API_KEY` from the environment, never committed).
- `PREDICTED.json` — bind-by-receipt for the fresh predicted.gg agent
  (resting BTC-USD limit that never fills, per the brief).
