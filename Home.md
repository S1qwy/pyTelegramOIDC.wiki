<p align="center">
  <img src="https://raw.githubusercontent.com/S1qwy/pyTelegramOIDC/main/assets/logo.png" width="80" height="80" alt="pyTelegramOIDC">
</p>

<h1 align="center">pyTelegramOIDC</h1>

<p align="center">
  <strong>Documentation / 2.0.0</strong><br>
  Telegram Login for Python backends
</p>

<p align="center">
  <a href="https://pypi.org/project/pyTelegramOIDC/"><img src="https://img.shields.io/badge/PyPI-2.0.0-0098EA?style=flat-square" alt="PyPI 2.0.0"></a>
  <a href="https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples"><img src="https://img.shields.io/badge/Examples-Python-182C44?style=flat-square" alt="Python examples"></a>
</p>

---

## Choose your starting point

| You have | Read | You'll get |
|:--|:--|:--|
| A popup or mobile app | [SDK tokens](SDK-Tokens) | A verified user from an ID token |
| A backend that handles redirects | [Redirect login](Redirect-Login) | A callback protected by state and S256 PKCE |
| An existing 1.0.0 integration | [Migration](Migration) | The changes needed for 2.0.0 |
| A question about Telegram data | [Identity and scopes](Identity-and-Scopes) | Stable account keys and optional claims |
| A running service | [Client reference](Client-Reference) | Lifecycle, HTTP settings and cache behavior |
| A failed login | [Errors and recovery](Errors-and-Recovery) | What to log, when to restart and what to show the user |

## Set up your application

Install with Python 3.10 or later.

```sh
python -m pip install pyTelegramOIDC==2.0.0
```

Open your bot in [@BotFather](https://t.me/BotFather) and select **Login Widget**. Add the website origin for a popup or the precise HTTPS callback URL for a redirect. Copy the numeric Client ID. You also need the Client Secret to exchange authorization codes.

| Server setting | Example | Needed for |
|:--|:--|:--|
| `TELEGRAM_CLIENT_ID` | `123456789` | Both examples |
| `TELEGRAM_CLIENT_SECRET` | From a secret manager | Code exchange |
| `TELEGRAM_REDIRECT_URI` | `https://login.example.com/auth/callback` | Redirect login |

The [examples](https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples) read these environment variables. The library itself takes explicit constructor arguments.

> [!IMPORTANT]
> Authenticate from a verified ID token and a matching login attempt. Keep the bot token, Client Secret, PKCE verifier and raw tokens out of browser code and logs.

## Scope of this library

This client handles the [Telegram Login protocol](https://core.telegram.org/bots/telegram-login) for a Python backend. It does not validate Mini App `initData` or the legacy iframe widget's hash. Your app owns the session, account linking and logout.

[Source](https://github.com/S1qwy/pyTelegramOIDC) · [Examples](https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples) · [Changelog](https://github.com/S1qwy/pyTelegramOIDC/blob/main/CHANGELOG.md) · [Issues](https://github.com/S1qwy/pyTelegramOIDC/issues)
