---
sidebar_position: 1
---

# SysConfig Keys

## IDEMPIERE_REST_EXPOSE_JWK
- **Type**: Y/N - defaults to N
- **Scope**: System
- **Description**: Set to `Y` to return the key that signs the tokens in the endpoint [`api/v1/auth/jwk`](../other-resources/jwt-token.md). An API gateway such as KrakenD needs this key to validate the tokens, but it doesn't have to get it from the endpoint. Keep the default `N` and use one of the two ways below.

:::danger
Anyone who can read the signing key can create valid tokens for any user. If you set this key to `Y`, only the API gateway must be able to reach the endpoint.
:::

### KrakenD without exposing the key

In both ways KrakenD reads the key from a local file, and `IDEMPIERE_REST_EXPOSE_JWK` stays `N`. They differ in where iDempiere keeps the secret:

| | iDempiere reads the secret from | Needs a plugin |
|---|---|---|
| **1. Key file for KrakenD** | SysConfig `REST_TOKEN_SECRET` | No |
| **2. Key file for both** | The same file as KrakenD | Yes |

For both, configure every `auth/validator` in `krakend.json` like this:

```json
"auth/validator": {
  "alg": "HS512",
  "issuer": "idempiere.org",
  "jwk_local_path": "/etc/krakend/jwk.json",
  "disable_jwk_security": true
}
```

- Remove `jwk_url` and `cache`. KrakenD gives an error if `cache` is combined with `jwk_local_path`.
- Keep `disable_jwk_security`. Without it, KrakenD rejects a validator that has no https `jwk_url`, even with a local file.

The file `/etc/krakend/jwk.json` has this content, where `k` is the secret encoded in base64url:

```json
{"keys":[{"kty":"oct","alg":"HS512","kid":"idempiere","k":"..."}]}
```

The secret must have at least 64 characters, because recent KrakenD versions reject shorter keys for HS512. A secret in UUID format has only 36. You can create a new one with `openssl rand -hex 64`. Changing the secret invalidates all existing tokens.

KrakenD reads the file only when it starts, so restart it each time the key changes. The file contains the secret: restrict its permissions and never commit it to a repository.

#### 1. Key file for KrakenD

1. Set `REST_TOKEN_SECRET` to a secret with at least 64 characters.
2. On the KrakenD server, create the file with the same secret. This example assumes that KrakenD runs as the user `krakend`:

   ```bash
   read -rsp "Secret: " SECRET; echo
   K=$(printf '%s' "$SECRET" | openssl base64 -A | tr '+/' '-_' | tr -d '=')
   sudo install -m 600 -o krakend /dev/null /etc/krakend/jwk.json
   printf '{"keys":[{"kty":"oct","alg":"HS512","kid":"idempiere","k":"%s"}]}\n' "$K" | sudo tee /etc/krakend/jwk.json >/dev/null
   unset SECRET K
   ```

3. Restart KrakenD.

The *Expire Server Secret* process changes `REST_TOKEN_SECRET`, but not the file. After running it, check the length of the new secret and repeat these steps.

#### 2. Key file for both

With this way the secret is not in the database. It needs a plugin of your own that registers an OSGi service implementing [`ITokenSecretProvider`](https://github.com/bxservice/idempiere-rest/blob/master/com.trekglobal.idempiere.rest.api/src/com/trekglobal/idempiere/rest/api/v1/jwt/ITokenSecretProvider.java). When the REST API finds this service, it uses its secret instead of the SysConfig.

- `getSecret()` must return the decoded value of `k`, read from the key file. If the file is missing or invalid, throw an error.
- `getKeyId()` and `getIssuer()` return `idempiere` and `idempiere.org` by default. If you change them, change also `kid` in the file and `issuer` in `krakend.json`.
- The users that run iDempiere and KrakenD must both be able to read the file, for example through a shared group and mode `640`.
- To change the secret, replace the file and restart KrakenD, and also iDempiere if your plugin reads the file only at startup. Don't rely on *Expire Server Secret* to change the file.

:::warning
If the plugin is not running, the REST API goes back to its own secret without a warning. So that it never uses one from the database, set `REST_USE_SYSCONFIG_SECRET` to `N` and delete `REST_TOKEN_SECRET`.
:::

## REST_ALLOW_UPDATE_SECURE_COLUMN
- **Scope**: System
- **Default**: True
- **Description**: By default, secure/encrypted columns are updatable. Set to `N` to block updates to such columns.

## REST_COLUMNNAME_TOLOWERCASE
- **Type**: Y/N - defaults to N
- **Scope**: System
- **Description**: When set to `Y`, column names are translated to JSON property style (first letter lowercase if no underscore). Otherwise, column name remains unchanged.

## REST_ERROR_ON_NON_EXISTING_COLUMN
- **Scope**: System
- **Description**: Set to `N` to avoid throwing errors when a non-existing column is referenced.

## REST_ERROR_ON_NON_UPDATABLE_COLUMN
- **Scope**: System
- **Description**: Set to `N` to skip non-updatable columns silently instead of throwing an error.

## REST_EXPAND_SEPARATOR
- **Scope**: System
- **Default**: `;`
- **Description**: Character used to separate expand sub-operators. Change it if your API gateway (e.g. Traefik, KrakenD) does not support semicolons.

## REST_HEALTH_MONITORING_KEY
- **Type**: String
- **Scope**: System
- **Description**: If configured the health endpoint requires this key for authentication.

## REST_HIDE_PRESIGNED_URL_ERRORS
- **Type**: Y/N - defaults to Y
- **Scope**: System
- **Description**: If `Y`, show generic message (**REST_Presigned_URL_Generic_Error** AD_Message, default is **Something went wrong ...**) for errors caused by access to Presigned URL.

## REST_MANDATORY_CLIENT_ID_ON_REFRESH
- **Description**: If your app cannot provide `clientId`, set this to `N` to make it optional in the `/auth/refresh` endpoint.

## REST_MANDATORY_USER_ID_ON_REFRESH
- **Description**: If your app cannot provide `userId`, set this to `N` to make it optional in the `/auth/refresh` endpoint.

## REST_MAX_RECORDS_SIZE
- **Type**: Numeric, default 100
- **Scope**: System
- **Description**: Maximum number of records returned in a GET operation. `$top` cannot exceed this. Setting to 0 means unlimited.

## REST_REFRESH_TOKEN_EXPIRE_IN_MINUTES
- **Scope**: Tenant
- **Default**: 1440 minutes (1 day)
- **Description**: Duration of refresh token expiration based on session inactivity. Set to `0` for no expiration.

## REST_RESOURCE_ACCESS_CONTROL
- **Type**: Y/N - defaults to Y
- **Scope**: System
- **Default**: `Y`
- **Description**: If set to `N` the authentication using Role Access Control for Resource Endpoint is disabled.

## REST_TABLES_EXPORT_LOOKUP_UU
- **Scope**: Tenant
- **Description**: Configure tables to return UUID in lookup fields. Use `ALL` (case insensitive) for all tables. Can impact performance.

## REST_TOKEN_ABSOLUTE_EXPIRE_IN_MINUTES
- **Scope**: Tenant
- **Default**: 10080 minutes (1 week)
- **Description**: Maximum session duration regardless of activity. After this, refresh tokens expire and login is required.

## REST_TOKEN_EXPIRE_IN_MINUTES
- **Scope**: Tenant
- **Default**: 60 minutes
- **Description**: Duration of token expiration. Set to `0` for no expiration.

## REST_TOKEN_SECRET
- **Scope**: System
- **Description**: Holds a generated key used to sign tokens. Automatically managed. Can be reset using *Expire Server Secret* process.

## REST_USE_SYSCONFIG_SECRET
- **Type**: Y/N - defaults to Y
- **Scope**: System
- **Description**: If `N`, a random key is used at each reboot, invalidating tokens. `Y` (default) uses `REST_TOKEN_SECRET`, allowing persistence and multi-server compatibility.

