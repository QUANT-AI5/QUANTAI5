# QuantAI5 Financial for ChatGPT Desktop

Version **0.2.30** for Windows x64

1. Open **Plugins → Add marketplace** in ChatGPT Desktop on Windows x64.
2. Enter this repository name or URL. Leave the Git ref and sparse paths empty.
3. Open the QuantAI5 marketplace and install **QuantAI5 Financial**.
4. In a local conversation, use QuantAI5 for research, market data, and backtests.
5. For dataset downloads or VIP website strategies, choose a sign-in method.
   - **Local account file.** Open `%LOCALAPPDATA%\QuantAI5\MCP\account.json`,
     fill in `username` and `password`, and save. The plugin creates the file
     when setting up account access.
   - **Website authorization.** Ask QuantAI5 to sign in on the website, then
     open the returned link and confirm the code shown in ChatGPT.
6. Return to ChatGPT and repeat your request.

The plugin bundles the compiled Windows wheel. It installs Python and the
financial libraries as needed on first launch.
Any registered account can download datasets. VIP status determines the data
download source. Backtests and data files run locally.

Ask for an ETF or stock backtest example to load a complete Python strategy.
Examples cover FRED consumer sentiment, weekly ETF long/short positions, and a
stock quality screen with filing-date cutoffs. Use `get_strategy_example` to
read one example at a time.

## VIP data in 0.2.30

Use `list_available_datasets` to list filenames in the VIP bucket without
downloading any files.

The plugin downloads the complete `quantai5.sqlite` file directly from
Cloudflare R2 the first time you use a strategy tool. Allow about 250 MiB
for the current snapshot and space for a second copy during updates.
It verifies the file before replacing the previous version and runs queries
locally. The website checks VIP membership and the published version for
each lookup. Downloaded files remain readable after sign-out. Keep them private.

- `download_strategy_database` saves the database to the QuantAI5 data
  folder and skips unchanged versions. Use `get_strategy_database_status`
  to check progress. Once ready, repeat any pending lookup or export.

- `list_website_strategies` finds published stock and ETF reports. Try asking
  for the ten monthly ETF strategies with the highest published Sharpe ratios.
- `get_website_strategy` reads the research, metrics, simulated holdings,
  position changes, trade history and returns. Request one section at a time.
- `export_website_strategy` saves one complete JSON report in the
  `website-strategies` subfolder of the local data directory. The tool
  returns a file path, checksum and row counts.

The [VIP API guide](https://www.quantai5.com/mcp/quantai5-user-guide.html#vip-strategies)
explains access and fields.
These are historical simulations. Strategy source code is distributed separately.

## Backtest checks

- For historical S&P 500 membership, pass `universe="sp500"` and
  `dataset="usstockprice"` to `run_backtest`. Supply `sp500_history.parquet`
  in the data folder. The five standard downloads include a snapshot only.
  The engine checks the symbols you supply against membership on each signal date.
- With volume data available, the default `volume_policy="strict"` rejects
  fills with missing or nonpositive volume and trades that exceed recorded
  daily volume. Use `"audit"` to diagnose issues. Check
  `data_quality.volume_check` for coverage and violations. A price-only
  file reports `not_supplied`.
- When part of a buy-and-hold allocation cannot fill at the first open,
  the engine retries only the outstanding orders.
