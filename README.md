# QuantAI5 Financial for ChatGPT Desktop

1. Open **Plugins → Add marketplace** in ChatGPT Desktop on Windows x64.
2. Enter this repository name or URL. Leave the Git ref and sparse paths empty.
3. Open the QuantAI5 marketplace and install **QuantAI5 Financial**.
4. Open `%LOCALAPPDATA%\QuantAI5\MCP\account.json` and fill in
   `username` and `password` with your QuantAI5 website credentials.
   The plugin creates this file when it starts.
5. Return to your local ChatGPT conversation and use QuantAI5. The plugin
   reads the file and signs in automatically. Signing out clears the fields.

The plugin bundles the compiled Windows wheel. It installs Python and the
financial libraries as needed on first launch.
Any registered account can use the tools. VIP status determines the data download
source. Backtests and data files run locally.
