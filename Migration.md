## Upgrade from 1.0.0

Use Python 3.10 or later. Test the upgrade in an isolated environment before updating your production lockfile.

```sh
python -m pip install --upgrade pyTelegramOIDC==2.0.0
```

The package is still imported as `teleoidc`. The three positional constructor arguments, `get_auth_request()`, `exchange_code_for_token()` and synchronous `validate_id_token()` remain available.

| Area | Change in 2.0 | Action |
|:--|:--|:--|
| Async servers | Key retrieval can use asynchronous HTTP | Replace `client.validate_id_token(token)` in async handlers with `await client.validate_id_token_async(token)` |
| SDK validation | Client ID alone is enough | Remove unused credentials from verification-only services |
| Profile fields | `id` and `name` can be absent, `aud` can be a list | Check optional values before accessing them |
| Account linking | `sub` and Telegram `id` have different meanings | Preserve existing mappings. Link an issuer and subject only after a verified login to the intended account |
| Redirects | Callback state and PKCE can be handled together | Consume the stored attempt and pass it to `complete_login()` |
| Configuration | Client IDs must be positive numeric values | Use the Login Widget Client ID. Switch public HTTP callbacks to HTTPS |
| Errors | Exchange errors expose `status_code`, with raw response data omitted | Catch typed exceptions and remove parsing of error strings |
| Key retrieval | The old internal `jwks_client` attribute was removed | Pass a dedicated `httpx.AsyncClient` to customize async transport |

## Replace a manual callback

```python
# The application retrieves and removes the original request from the browser's session.
user = await client.complete_login(code=code, state=state, request=pending)
```

The new helper returns the verified user. If you also need a token response, keep the low-level calls and check state yourself. See [client reference](Client-Reference).

## Before deployment

Run through a successful login, declined consent, an expired session and an attempted repeat callback. Confirm your reverse proxy hides query strings. Check the selected [algorithm and scopes](Identity-and-Scopes) and review the [tested FastAPI example](https://github.com/S1qwy/pyTelegramOIDC/blob/main/examples/fastapi_app.py).
