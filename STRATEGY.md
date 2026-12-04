# Strategy

The bot trades ETH, SOL and RAY against BTC on the `btc-ledger/v1` harness
(15-minute candles, prices in pBTC, 0.3% fee per trade, every trade at least
20% of total holdings, fills at the next candle's open). It starts with
1 BTC of paper money and is scored on final BTC x (1 - worst drawdown), so
protecting the equity curve matters as much as growing it.

## What the practice data showed

On the practice window (Dec 1-4, 2026, 288 steps) the three alts drifted
+7% to +10% against BTC, but 15-minute returns are slightly mean-reverting
(lag-1 autocorrelation about -0.13 for ETH and -0.16 for SOL) and one
15-minute move is about the size of the 0.3% fee. The house momentum
baseline, which flips position on every candle, scores 0.621 BTC: 440 trades,
0.232 BTC of fees, 21% worst drawdown. Trading every candle is fee suicide.
The winning region is slow, selective and patient: few trades, wide stops,
and no entry unless the whole market agrees.

## Rules

- **Track everything exactly.** The harness sends no balance. The bot
  reconstructs BTC balance, positions and pending orders from its own
  decisions: a pending order fills at the next candle's open (or is rejected
  if that asset has no candle at the next step), buys pay the 0.3% fee on the
  spend, sells pay it on the proceeds. All arithmetic is integer (pBTC);
  signed division truncates toward zero.
- **Entry (34% of total holdings per asset).** Only when the asset's 48-hour
  return (192 candles) is above +1.5% AND the mean 48-hour return across all
  three assets is above +1.0%. The market confirmation is what keeps the bot
  flat in choppy or falling markets: the three alts rarely drift up together
  by chance. No history before 48 hours of candles have been seen, and no
  re-entry within 24 candles of an exit.
- **Exits (sell 100% of the position).** A 2.5% trailing stop below the
  position's peak close; a trend flip when the 48-hour return falls below
  -1.0%; or the **drawdown brake**: if total equity (BTC + positions at
  latest closes) falls 1.5% below its peak, liquidate every position.
- **Sizing.** Each entry buys 34% of total holdings, so at most about one
  full portfolio is ever in alts, spread across up to three assets. A buy is
  only sent when the spend fits the BTC balance less the buys still waiting
  to fill, so the replay never rejects it for insufficient BTC.

## What it does not do

No leverage, no shorting (the harness has none), no prediction of the next
candle, no use of high/low/volume (high and low are information only, volume
is always zero), no network, no randomness, no clock. Every run on the same
candles gives the same decisions.
