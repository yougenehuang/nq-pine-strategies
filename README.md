# NQ Pine Script Strategies

TradingView Pine Script (v6) strategies for Nasdaq E-mini futures (NQ1!), 1-minute chart.

## NQ 10:00-10:30 Box Breakout Retest (`nq_box_breakout_v5.pine`)

**Rules**

1. Box = high and low of the 10:00-10:30 ET bars.
2. After the box, the first 1-minute close above the box high arms a long limit at the box high; the first close below the box low arms a short limit at the box low.
3. Stop beyond the opposite side of the box plus a buffer, or a fixed distance from entry, capped at 75 points.
4. Fixed stop until +1R, then lock +0.5R and trail 0.5R behind the best price.
5. Unfilled orders cancel at the end of the entry window; everything is flat at 15:55 ET.
6. Direction filter set at 10:30: last closed 1H, 4H and 1D bars all up means longs only, all down means shorts only, mixed means no trade.

**Backtest settings:** 1 contract, $50,000 initial capital, $2.25 commission per contract, 1 tick slippage.

**Results** (Python port of the Pine logic, IBKR 1-minute NQ data, 1 NQ contract, after costs)

| Metric | Value |
|---|---|
| Test period | Jul 15, 2024 to Jun 30, 2026 |
| Trades | 110 (67 long, 43 short) |
| Win rate | 60.0% |
| Profit factor | 1.41 |
| Net profit | +$25,062 |
| Max drawdown | $10,567 |

By year: PF 4.32 in 2024, 1.29 in 2025, 0.99 in 2026. The rules were tuned on this same period, so these are in-sample numbers.

**Out-of-sample check.** IBKR has no NQ futures data before mid-2024, so I re-ran the rules on NDX cash-index 1-minute bars (QQQ extended hours for the higher-timeframe colors) for 2016 to mid-2024 plus Jul to Nov 2026. With no box filter and stop rules scaled to price: 399 trades, 49.9% win rate, PF 1.18. The edge mostly fades outside the tuning years, so treat this as slightly positive, not proven.

`nq_box_breakout_v3.pine` is the earlier version without the higher-timeframe direction filter and stop cap.

## Disclaimer

Research only. Not investment advice.
