All public exceptions inherit from `TelegramOIDCException`. Catch more specific classes first.

```python
from teleoidc import (
    JWKSFetchError,
    StateMismatchError,
    TokenExchangeError,
    TokenValidationError,
)


async def finish(client, pending, code, state):
    try:
        return await client.complete_login(code=code, state=state, request=pending)
    except JWKSFetchError:
        raise RuntimeError("Login temporarily unavailable.") from None
    except (StateMismatchError, TokenExchangeError, TokenValidationError):
        raise PermissionError("Start a new Telegram login.") from None
```

Map these application-level exceptions to your framework's responses. For example, return 503 for temporary provider failures and a generic 400 for rejected callbacks. Consume the session entry before calling `finish`.

## Reference

| Exception | What failed | What to do |
|:--|:--|:--|
| `ConfigurationError` | Settings, scope names or client lifecycle | Check BotFather settings, URL and arguments before starting another attempt |
| `StateMismatchError` | Missing or different callback state | Discard the attempt. No token request was sent |
| `TokenExchangeError` | Invalid exchange inputs, HTTP failure or malformed response | Check `status_code`. Start a fresh login after an uncertain result |
| `JWKSFetchError` | Unavailable or malformed signing keys | Check network connectivity. Allow the cache backoff to elapse |
| `NonceMismatchError` | Expected nonce missing or different | Reject the login and start another with a fresh nonce |
| `TokenValidationError` | Invalid token, signature, audience, issuer, algorithm or timestamps | Check the Client ID, algorithm and server clock |

`JWKSFetchError` and `NonceMismatchError` are subclasses of `TokenValidationError`. The exchange status is `None` if no HTTP response was available. A malformed success payload has status 200.

## Common integration issues

- **Telegram rejects the callback.** Compare the registered URL with the value used to generate the authorization request. Check the external scheme and hostname behind your proxy.
- **The popup closes without a callback.** Check the registered website origin and the Cross-Origin-Opener-Policy guidance in [Telegram Login](https://core.telegram.org/bots/telegram-login).
- **State is missing after returning from Telegram.** Check cookie domain, Secure and SameSite settings, session expiry and shared storage across workers. The [example](https://github.com/S1qwy/pyTelegramOIDC/tree/main/examples) assumes one worker.
- **A profile field is absent.** Check requested scopes and consent. The subject is sufficient for an account key.

## Logging

Record a request ID, error class and exchange status where available. Never log query strings from callbacks, request or response bodies, authorization headers, model dumps or SDK payloads. Share only redacted reproductions in [issue reports](https://github.com/S1qwy/pyTelegramOIDC/issues).
