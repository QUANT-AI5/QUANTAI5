---
name: quantai5-setup
description: Use QuantAI5 in ChatGPT Desktop and authorize protected dataset downloads when needed.
---

Use research tools, market data, and backtests without checking sign-in.
Only downloading the five QuantAI5 Parquet datasets requires a website account.
Use the account status tool when the user asks to sign in or a requested
download requires authorization. Offer both methods unless the user has
already chosen one.

- Local account file. Show the returned account.json path. The user fills in
  username and password and saves the file.
- Website authorization. Call start_quantai5_sign_in after the user chooses this
  method. Show the returned website link and confirmation code. The user opens
  the link, checks the code, and signs in on the website.

Keep passwords out of the chat. Check sign-in again once the user completes their
chosen method and resume the requested task.

For S&P 500 backtests, use universe=sp500 with the stock dataset and the
user's dated sp500_history.parquet file. The five standard downloads include
only a membership snapshot. If the dated file is missing, explain the gap.
Keep volume_policy=strict for reported results. Flag missing volume coverage
and reserve audit mode for diagnosing fills.
