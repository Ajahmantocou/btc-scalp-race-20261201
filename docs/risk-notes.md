# Risk Notes

This bot follows BTC trends and trades frequently on short timeframes. That combination has specific risks that a backtest or a short live run can understate. Read these notes before running it with real funds.

- **Drawdown** — Trend strategies lose during sideways, choppy markets, when signals flip repeatedly. Drawdown is the peak-to-trough fall in equity; a small drawdown in a short test does not cap how deep a later one can go.
- **Fees** — Frequent trading pays fees on every round trip. On short timeframes, fees can exceed the average edge per trade, turning a strategy that looks profitable gross into a losing one net.
- **Slippage** — The fill price can differ from the price that triggered the signal, especially in fast moves. With many small trades, even tiny slippage per trade compounds.
- **No guaranteed profit** — There is no guaranteed profit. Past or simulated performance does not predict future results, and the bot can lose some or all of the funds allocated to it.
- **Operational risk** — Stale data, venue outages, rejected orders, or bugs can leave positions open or double-filled.

## Test with small size first

Start with the smallest size allowed and measure net results after fees and slippage, not gross price moves. Watch how the bot behaves in both trending and sideways markets, and only consider increasing size after it behaves as intended live. Never allocate money you cannot afford to lose.
