# pyTelegramOIDC

Use Telegram Login from a Python backend. Install [pyTelegramOIDC](https://pypi.org/project/pyTelegramOIDC/) and import `teleoidc`.

## Choose a login flow

| Your application | Start here |
|:--|:--|
| Telegram Login popup or native SDK | Send the ID token to your backend for verification. |
| Server-side redirect | Register the callback URL in [BotFather](https://t.me/BotFather) and keep the PKCE verifier in a short-lived server-side session. |

Use the verified issuer and subject together to identify an account. Profile fields such as the username may change.

[Telegram Login guide](https://core.telegram.org/bots/telegram-login) · [Source code](https://github.com/S1qwy/pyTelegramOIDC)