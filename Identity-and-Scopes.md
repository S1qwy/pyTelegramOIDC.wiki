The library returns [Pydantic](https://docs.pydantic.dev/) models. Store the issuer and subject together as the durable identifier. A username, display name or phone number can change.

## Choose scopes

```python
minimal = client.get_auth_request(scopes=["openid"])
with_profile = client.get_auth_request()
with_phone = client.get_auth_request(scopes=["profile", "phone"])
```

The client includes `openid` exactly once and preserves the order of other distinct scopes. The input sequence stays unchanged. Pass an empty list to request only `openid`.

| OIDC scope | What to expect |
|:--|:--|
| `openid` | Core identity claims, including the subject |
| `profile` | Telegram ID, display name, username and picture when available |
| `phone` | Phone number when the user gives consent |
| `telegram:bot_access` | Permission request for bot messages. It adds no required profile field |

These names are for redirect requests. The [JavaScript SDK](https://core.telegram.org/bots/telegram-login#available-methods) has its own options, including `write` for direct messages. Telegram returns the claims inside the ID token. There is no separate UserInfo request.

## Signing algorithm

Match the setting under **Login Widget → Advanced** in BotFather. The client pins one algorithm per instance.

| `algorithm=` | Key type | Default scopes |
|:--|:--|:--|
| `"RS256"` | RSA, default | `openid profile` |
| `"ES256"` | P-256 | `openid profile` |
| `"EdDSA"` | Ed25519 | `openid` only |
| `"ES256K"` | secp256k1 | `openid` only |

For the last two algorithms, requesting additional redirect scopes raises `ConfigurationError`. See [Telegram's signing algorithm guidance](https://core.telegram.org/bots/telegram-login#signing-algorithm).

## TelegramUser

| Field | Type | Notes |
|:--|:--|:--|
| `iss` | `str` | Must equal `https://oauth.telegram.org` |
| `sub` | `str` | Opaque subject. Do not convert it to a numeric Telegram ID |
| `aud` | `str` or `list[str]` | Must include this client ID |
| `azp` | Optional `str` | Required for multiple audiences and checked whenever present |
| `iat`, `exp` | `int` | Issue and expiry times in Unix seconds |
| `nonce` | Optional `str` | Must match when an expected nonce is supplied |
| `id` | Optional `int` | Telegram user ID for Bot API use |
| `name`, `given_name`, `family_name` | Optional `str` | Profile names |
| `preferred_username`, `picture` | Optional `str` | Username and profile image URL |
| `phone_number` | Optional `str` | Preserve it as text |
| `phone_number_verified` | Optional `bool` | Missing means unknown |

Use `user.phone_number_verified is True` when explicit verification is a requirement. Handle a missing phone number separately.

## AuthRequestParams

`auth_url` is the browser redirect target. `state` correlates the callback to the session. `code_verifier` is the private PKCE value. `nonce` is optional. Persist the full request only in a short-lived server-side store.

## TokenResponse

`access_token` and `id_token` are strings. `token_type` defaults to `"Bearer"` and `expires_in` is a positive number of seconds. An exchange result alone is insufficient to authenticate an account. Always verify its ID token.

> [!CAUTION]
> Token values, the pending request, nonce and phone number are hidden from model representations. Other profile fields may still identify a person. Model dumps contain sensitive values. Keep both out of logs.
