Import `TelegramAsyncOIDCClient` from `teleoidc`. It operates against the endpoints in [Telegram's discovery document](https://oauth.telegram.org/.well-known/openid-configuration).

## Constructor

```python
from teleoidc import TelegramAsyncOIDCClient

client = TelegramAsyncOIDCClient(
    client_id="123456789",
    algorithm="RS256",
    leeway=0,
    timeout=10.0,
    jwks_ttl=300,
)
```

| Argument | Type | Meaning |
|:--|:--|:--|
| `client_id` | `str` or `int` | Positive numeric BotFather Client ID. Compared as a string to the audience |
| `client_secret` | Optional `str` | Required for code exchange |
| `redirect_uri` | Optional `str` | Registered HTTPS URI. HTTP accepted on localhost, 127.0.0.1 and ::1 |
| `algorithm` | `str` | Pinned signing algorithm. Defaults to RS256 |
| `leeway` | `int` | Non-negative clock tolerance in seconds, default 0 |
| `timeout` | `float` | Positive HTTPX timeout in seconds for each network phase, default 10 |
| `jwks_ttl` | `int` | Lifetime of cached keys in seconds, default 300 |
| `http_client` | Optional `httpx.AsyncClient` | Caller-owned async transport and connection pool |

Only the first three parameters can be positional. Keep default headers on a supplied HTTP client free of private credentials. Request-level timeouts take precedence and automatic redirects are disabled.

## Lifecycle

Use one async context per application event loop. Share the entered client across requests. On exit the library closes the pool it created. You can also call `await client.aclose()`. A supplied HTTPX client stays open. Calls outside a context without a supplied client open a temporary HTTPX client for each network operation.

## Methods

| Method | Result | Purpose |
|:--|:--|:--|
| `get_auth_request(scopes=None, state=None, *, nonce=None)` | `AuthRequestParams` | Generate an authorization URL and S256 verifier |
| `await complete_login(*, code, state, request)` | `TelegramUser` | Check state, exchange and verify the identity |
| `await exchange_code_for_token(code, code_verifier)` | `TokenResponse` | Perform just the token POST |
| `await validate_id_token_async(id_token, *, nonce=None)` | `TelegramUser` | Verify with asynchronous key retrieval |
| `validate_id_token(id_token, *, nonce=None)` | `TelegramUser` | Synchronous compatibility method that can block on network I/O |

Use [the redirect guide](Redirect-Login) for `complete_login`. When the application needs the raw tokens, perform the state check yourself before the lower-level exchange. This function expects a request already consumed from the current browser's session.

```python
from secrets import compare_digest

from teleoidc import AuthRequestParams, StateMismatchError


async def exchange(client, pending: AuthRequestParams, code: str, state: str):
    if not state or not compare_digest(state.encode(), pending.state.encode()):
        raise StateMismatchError("Invalid callback state.")
    tokens = await client.exchange_code_for_token(code, pending.code_verifier)
    user = await client.validate_id_token_async(tokens.id_token, nonce=pending.nonce)
    return user, tokens
```

## Signing keys

Keys come from the fixed [Telegram JWKS URL](https://oauth.telegram.org/.well-known/jwks.json). The client reads the unverified header only to reject unsupported tokens and select a key. The ID token size limit is 16 KiB.

Each client maintains separate synchronous and asynchronous caches. Concurrent calls through the same API share a single key fetch. An unknown key ID can trigger an early refresh. Further misses are throttled for 30 seconds. A failed key fetch has a five-second backoff. A failed rotation may also be subject to the 30-second cooldown. Known unexpired keys stay usable. Expired keys are never used as a fallback.

## Helpers

- `generate_state()` produces an unpredictable OAuth state. The client already does this by default.
- `generate_nonce()` returns an independent OIDC challenge.
- `generate_pkce_pair()` returns `(code_verifier, code_challenge)` for S256.

All three helpers are available from `teleoidc`. See [identity and scopes](Identity-and-Scopes) for the returned models.
