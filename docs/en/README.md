<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# oauth2

**OAuth 2.0 client**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

An OAuth 2.0 client (RFC 6749) that follows the current security practice (RFC 9700): it asks for the user's permission and exchanges it for an access token.

## Features

- The authorization code grant, always with PKCE (RFC 7636)
- The client credentials grant, and refreshing tokens
- Authorization of devices without a browser (RFC 8628)
- Revoking tokens (RFC 7009) and asking about them (RFC 7662)
- The state and the issuer (RFC 9207) are checked before a response is accepted
- Unprotected addresses are accepted on this computer only, and redirects are not followed

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add oauth2
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `oauth2.client` | `تفويض_مفتوح.عميل` | Setting up the client and asking for tokens |
| `oauth2.authorization` | `تفويض_مفتوح.تفويض` | The authorization address and its response |
| `oauth2.pkce` | `تفويض_مفتوح.إثبات_المفتاح` | PKCE |
| `oauth2.token` | `تفويض_مفتوح.رمز` | The tokens that were received |
| `oauth2.device` | `تفويض_مفتوح.جهاز` | Authorization of devices |
| `oauth2.introspection` | `تفويض_مفتوح.استفسار` | The state of a token |
| `oauth2.error` | `تفويض_مفتوح.أخطاء` | Errors |

## Notes

- The implicit and password grants are not offered, because RFC 9700 advises against them.
- The addresses of the server are given to the client; the package does not discover them.
- Identity tokens of OpenID Connect are not verified.

## License

[MIT](../../LICENSE)
