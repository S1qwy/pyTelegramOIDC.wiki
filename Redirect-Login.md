A redirect login has two HTTP requests to your application. Bind them to the same browser with a short-lived, server-side session.

## 1. Configure the client

```python
import os

from teleoidc import AuthRequestParams, TelegramAsyncOIDCClient, TelegramUser

client = TelegramAsyncOIDCClient(
    client_id=os.environ["TELEGRAM_CLIENT_ID"],
    client_secret=os.environ["TELEGRAM_CLIENT_SECRET"],
    redirect_uri=os.environ["TELEGRAM_REDIRECT_URI"],
)
```

Register the exact callback in BotFather. The scheme, hostname, port, path and trailing slash matter. For a service, put this client inside an async context during application startup and shutdown. See the [FastAPI implementation](https://github.com/S1qwy/pyTelegramOIDC/blob/main/examples/fastapi_app.py).

## 2. Redirect the browser

The following snippets use a dictionary to stand in for the current browser's server-side session. Give the entry a short lifetime, for example five minutes. Use a random opaque session ID in a Secure, HttpOnly cookie with SameSite=Lax.

```python
def begin(session: dict[str, str]) -> str:
    pending = client.get_auth_request(scopes=["openid", "profile"])
    session["telegram_request"] = pending.model_dump_json()
    return pending.auth_url
```

Send a 303 redirect to the returned URL. The client generates state and an S256 PKCE challenge. Keep the verifier on the server. A single session slot means the latest attempt replaces an earlier one.

## 3. Validate the callback

Reject a provider error or a request that does not contain exactly one nonempty `code` and one nonempty `state`. Invalidate the stored attempt on a denial or malformed callback too.

```python
async def finish(session: dict[str, str], code: str, state: str) -> TelegramUser:
    saved = session.pop("telegram_request", None)
    if not saved:
        raise PermissionError("Start a new Telegram login.")
    request = AuthRequestParams.model_validate_json(saved)
    return await client.complete_login(code=code, state=state, request=request)
```

Use an atomic consume operation in a shared store. The callback's query parameters must come from the browser. The saved request must come from the browser's original session. Looking it up solely by the received state loses the browser binding.

| Stage | What the client checks |
|:--|:--|
| State | Compares the callback value with the saved state before network access |
| Code exchange | Sends one POST with HTTP Basic authentication, the callback URI and saved verifier |
| ID token | Checks the signature, claims and any nonce you supplied at the start |

The documented Telegram redirect flow uses state and PKCE. The optional `nonce=` parameter is for providers or configurations that echo it in the ID token. If supplied, a missing or different claim fails verification.

## 4. Issue your application session

Use the verified issuer and subject to find or create the account. Rotate the session identifier, then redirect to a clean application URL. Disable query-string logging on the callback at your app and reverse proxy. Avoid caching callback responses.

If you also need the token response, see [the lower-level API](Client-Reference). For a working application, [run the FastAPI example](https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples#redirect-flow-with-fastapi).
