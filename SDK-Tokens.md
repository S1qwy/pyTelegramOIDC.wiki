The Telegram Login SDK sends an ID token to your app. Verify it on your server before creating a session. A numeric Client ID is enough for verification.

## 1. Start an attempt on your server

Use a fresh server-generated nonce each time. This example assumes a server-side session belonging to the current browser with a short expiry. The nonce sent to the SDK is public. The server keeps the expected value independently.

```python
import os

from teleoidc import TelegramAsyncOIDCClient, TelegramUser, generate_nonce

client = TelegramAsyncOIDCClient(os.environ["TELEGRAM_CLIENT_ID"])


def begin(session: dict[str, str]) -> str:
    nonce = generate_nonce()
    session["telegram_nonce"] = nonce
    return nonce
```

Pass the returned value as `nonce` to the [Telegram Login JavaScript API](https://core.telegram.org/bots/telegram-login#available-methods). For a native SDK, check that its login method supports a nonce and how it is encoded.

## 2. Return the ID token

On success, post the SDK's `id_token` to a same-origin HTTPS endpoint. Send the session cookie using the browser's normal credentials policy. Apply the same origin and CSRF controls as for other login endpoints. Avoid query parameters for tokens.

The SDK's decoded user object is useful for display. Only the server-verified token can establish identity.

## 3. Consume the challenge

```python
async def finish(session: dict[str, str], id_token: str) -> TelegramUser:
    expected = session.pop("telegram_nonce", None)
    if not expected:
        raise PermissionError("Start a new Telegram login.")
    return await client.validate_id_token_async(id_token, nonce=expected)
```

For multiple workers, use an atomic read-and-delete operation in your shared session store. Give each parallel attempt a separate identifier if multiple tabs must work independently. Rotate your own application session ID on success.

Passing `nonce=None` explicitly or omitting the parameter performs token verification without comparing a nonce. A valid signature alone does not make an ID token single-use.

## Try it locally

The [terminal example](https://github.com/S1qwy/pyTelegramOIDC/blob/main/examples/verify_token.py) generates a nonce for one test attempt, accepts the resulting token with hidden input and prints the verified subject. Follow the [setup instructions](https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples#verify-an-sdk-token-in-a-terminal).

See [identity and scopes](Identity-and-Scopes) for the returned fields and [errors and recovery](Errors-and-Recovery) for failure handling.
