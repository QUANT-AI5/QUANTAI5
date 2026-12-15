# QuantAI5 Financial for ChatGPT Desktop

1. Open **Plugins → Add marketplace** in ChatGPT Desktop on Windows x64.
2. Enter this repository name or URL. Leave the Git ref and sparse paths empty.
3. Open the QuantAI5 marketplace and install **QuantAI5 Financial**.
4. In a local conversation, use QuantAI5 for research, market data, and backtests.
5. When downloading the five QuantAI5 Parquet datasets, choose a sign-in method.
   - **Local account file.** Open `%LOCALAPPDATA%\QuantAI5\MCP\account.json`,
     fill in `username` and `password`, and save. The plugin creates the file
     when setting up access to downloads.
   - **Website authorization.** Ask QuantAI5 to sign in on the website, then
     open the returned link and confirm the code shown in ChatGPT.
6. Return to ChatGPT and start the download.

The plugin bundles the compiled Windows wheel. It installs Python and the
financial libraries as needed on first launch.
Any registered account can download datasets. VIP status determines the data
download source. Backtests and data files run locally.

Ask for an ETF or stock backtest example to load a complete Python strategy.
Examples cover FRED consumer sentiment, weekly ETF long/short positions, and a
stock quality screen with filing-date cutoffs. Use `get_strategy_example` to
read one example at a time.
