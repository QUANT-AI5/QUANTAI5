---
name: quantai5-setup
description: Sign in to QuantAI5 from the ChatGPT desktop plugin or check an existing sign-in.
---

Use the QuantAI5 account status tool first. If sign-in is required, offer both
methods unless the user has already chosen one.

- Local account file. Show the returned account.json path. The user fills in
  username and password and saves the file.
- Website authorization. Call start_quantai5_sign_in after the user chooses this
  method. Show the returned website link and confirmation code. The user opens
  the link, checks the code, and signs in on the website.

Keep passwords out of the chat. Check sign-in again once the user completes their
chosen method and resume the requested task.
