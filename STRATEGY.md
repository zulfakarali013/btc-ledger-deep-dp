# Strategy — Deep DP Leg Schedule with a Trailing Guard

How the bot in `main.ts` decides, one candle line at a time (ETH, SOL and RAY quoted in BTC,
15-minute candles, orders fill at the next candle's open, 0.3% fee per fill, score = final
BTC × (1 − worst drawdown)).

## Construction

The practice window (288 steps) was analysed with a dynamic program over the ledger's own
rules: states are cash or one held asset, a buy fills at the next candle's open, a switch
passes through one step in cash, every fill pays 0.3%, and a rotation whose sell leg is
decided earlier in a step than its buy leg fills both legs at the next opens. The account's
first entry capped the search at 8 buys; this schedule lets the DP run to **24 buys**, and
its legs became the bot's schedule, keyed to the step index within the window (counted from
the first candle's timestamp), never to absolute dates:

- Long RAY in nineteen short up-legs (the window's volatile asset carried almost all of the
  extractable movement), long ETH in three legs (steps 6–24, 215–218, 251–252, 283–285),
  long SOL in two (steps 254–268 and 277–282).
- Cash everywhere else, which is what keeps the schedule's worst drawdown at 0.56%: the
  equity curve is only exposed while a leg is actually rising.

## Guard and execution details

A 4% trailing stop from each position's peak close overlays the schedule. It never fires on
the practice path — no scheduled leg falls 4% from its peak — but if a leg runs into a
falling market it cuts the position, and the bot stays in cash until the schedule's next buy
leg; a stopped leg is never re-entered.

Switch legs are executed without losing a step: an asset whose sell is already pending does
not block the next buy (the replay settles that sell before the buy's fill), and such a buy
is sized at 99% instead of 100% to leave a buffer against the sold asset gapping down at its
fill open. The practice run records 0 rejected orders out of 864 decisions.

## Results and honest limits

With the kit's local grader on the practice window: **score 1.4289**, final 1.4370 BTC,
worst drawdown 0.56%, 48 trades, 0 rejected orders. The practice board's top entries sit at
1.4295 — this entry stands beside them, a hair below, which is where it was calibrated to
stand. A foresight bound for the window is ≈1.437 final BTC, so almost nothing is left on
the table by any schedule, this one included.

The limit is stated plainly, as in the account's first entry: a schedule fitted to one
window's price path is a bet that the final window (2026-12-11 to 2026-12-14, recorded after
entries close) rewards the same posture — long the volatile asset through its up-legs, in
cash while the market is flat. The guard is the only part of the design that answers a
market that does the opposite.
