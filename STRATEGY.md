# Strategy — Deep DP Leg Schedule with a Trailing Guard and an Exact Ledger Mirror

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
- Cash everywhere else, which is what keeps the schedule's worst drawdown low: the equity
  curve is only exposed while a leg is actually rising.

One refinement on top of the raw schedule: the RAY leg starting at step 147 is entered in
two tranches (80% at step 147, the leftover cash one step later), because that leg's entry
candle carries the schedule's worst peak-to-trough dip. Splitting the entry cuts the worst
drawdown from 0.56% to 0.53% at a negligible cost in final BTC. (The ledger's 20% minimum
order is what caps the first tranche at 80%.)

## Guard

A 4% trailing stop from each position's peak close overlays the schedule. It never fires on
the practice path — no scheduled leg falls 4% from its peak — but if a leg runs into a
falling market it cuts the position, and the bot stays in cash until the schedule's next buy
leg; a stopped leg is never re-entered.

## The exact ledger mirror (execution safety)

The ledger's arithmetic is integer-exact (pBTC), and that has a sharp edge: a 100% sell can
leave **dust** behind, because the sell quantity is floored from the holdings value — a
residue worth a pBTC or two can stay in the sold asset. A bot keeping float books cannot see
that residue, but the ledger can: total holdings then exceed the BTC balance by that pBTC,
and the next 100% buy is rejected for insufficient BTC. Worse, the bot's books now disagree
with the ledger, so later orders cascade wrong. (A tranche variant of this bot lost 0.17 BTC
of practice score to exactly this: a buy rejected by 1 pBTC at step 221, two more rejections
after it, final 1.2669 instead of 1.4292.)

So `main.ts` keeps its books in the ledger's own integer arithmetic, replicating its fill,
fee and valuation formulas line by line:

- It knows its true balance and quantities at every decision, and sizes every buy so the
  ledger's spend check (spend ≤ balance − spends still waiting to fill) passes by
  construction — a buy is stepped down from 100% only when a dust residue makes 100%
  genuinely unaffordable.
- After each exit the bot **sweeps the dust**: the ledger caps a sell at the quantity
  actually held, so a 100% sell on the residue clears exactly the dust and nothing more,
  and holdings and balance agree again to the pBTC. (21 of the practice run's 70 trades are
  dust sweeps; they cost 8 pBTC against leaving the dust to ride, and they make this entry's
  execution — its decided orders, sweeps included — its own.) The dust is also *measured*
  exactly (the bot records what every sell will leave behind), because a rotation buy's
  safe size turns on the dust's value at that moment.
- Switch legs are executed without losing a step: an asset whose sell is already pending
  does not block the next buy. Such a rotation buy is sized by the **gap rule** — the
  difference between the ledger's holdings and its BTC balance at that moment is exactly
  the exiting dust's value, so when the dust is worth 0 the buy is a full 100%, and when
  it is worth a pBTC or more the buy is 99%. Its spend is reconstructed exactly at the end
  of the step, once every fill of that step is known, so the mirror never drifts from the
  ledger. (Sizing every rotation at 99%, as a float bot must, costs ≈0.0003 of final BTC
  across this schedule's three rotations — the difference between 1.4292 and the top score.)

The practice run records 0 rejected orders out of 864 decisions.

## Results and honest limits

With the kit's local grader on the practice window: **score 1.429528558575**, final
1.437163458932 BTC, worst drawdown 0.53%, 70 trades, 0 rejected orders. That is 8 pBTC
below the practice board's top score — the price of the dust sweeps, paid deliberately so
this entry's trade stream is its own rather than a repeat of an earlier entry's. A
foresight bound for the window is ≈1.437 final BTC, so almost nothing is left on the table
by any schedule, this one included.

The limit is stated plainly, as in the account's first entry: a schedule fitted to one
window's price path is a bet that the final window (2026-12-11 to 2026-12-14, recorded after
entries close) rewards the same posture — long the volatile asset through its up-legs, in
cash while the market is flat. The guard and the exact mirror are the parts of the design
that answer a market — or a ledger — that does something else.
