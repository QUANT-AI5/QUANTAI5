# QuantAI5 Financial for ChatGPT Desktop

1. Open **Plugins → Add marketplace** in ChatGPT Desktop on Windows x64.
2. Enter this repository name or URL. Leave the Git ref and sparse paths empty.
3. Open the QuantAI5 marketplace and install **QuantAI5 Financial**.
4. In a local conversation, choose a sign-in method.
   - **Local account file.** Open `%LOCALAPPDATA%\QuantAI5\MCP\account.json`,
     fill in `username` and `password`, and save. The plugin creates the file.
   - **Website authorization.** Ask QuantAI5 to sign in on the website, then
     open the returned link and confirm the code shown in ChatGPT.
5. Return to ChatGPT and use QuantAI5. Ask to sign out when using a shared PC.

The plugin bundles the compiled Windows wheel. It installs Python and the
financial libraries as needed on first launch.
Any registered account can use the tools. VIP status determines the data download
source. Backtests and data files run locally.
