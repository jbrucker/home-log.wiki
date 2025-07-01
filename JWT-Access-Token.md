The backend service uses a JWT access token for protected endpoints.

The **payload** of the JWT contains (as of this writing) these fields:
- `user_id`  id of the authenticated user
- `expiry`   a datetime value containing token expiration date/time.

The code in `app/utils/auth.py` uses 3 settings (`app.core.config.settings`).
`Settings` reads the values from env vars.

| Settings  | Env Var  | Explanation                             |
|-----------|----------|-----------------------------------------|
| `jwt_algorithm` | `JWT_ALGORITHM` | Hashing algorithm to use. "HS256", "RS256", or "ES256". |
| `secret_key` | `SECRET_KEY` | 256-bit secret key. For HS256 use a 32-byte random number. |
| `access_token_expire_minutes` | same in u.c. | Access token lifetime, in minutes. |

### How to Get a Random Number

To get a 32-byte random number use any of these

- `openssl rand --hex 32`  at command line
- Python `os.urandom(32)`
- Python `secrets.token_hex(32)` from Python `secrets` module

### What to return if token expired?

App should return HTTP 401 Unauthorized with this header field:
```text
WWW-Authenticate: Bearer error="invalid_token", error_description="Token has expired"
```
according to [RFC 7235](https://datatracker.ietf.org/doc/html/rfc7235#section-3.1).