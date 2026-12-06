# User Authentication and Authorization with zot

> :point_right: A robust set of authentication/authorization options are supported:
>
> -   Authentication
>
>     -   TLS, including mTLS
>     -   Username/password or token-based user authentication
>     -   LDAP
>     -   htpasswd
>     -   OAuth2 with bearer token
> 
> -   Authorization
>
>     -   Powerful identity-based access controls for repositories or specific repository paths
>     -   OpenID/OAuth2 social login with Google, GitHub, GitLab, and dex


The zot configuration model supports both authentication and authorization. Authentication credentials allow access to zot HTTP APIs. Authorization policies provide fine-grained control of the actions each authenticated user can perform in the registry.

## Authentication

### TLS authentication

Because authentication credentials are passed over HTTP, it is imperative that TLS be enabled. You can enable and configure TLS authentication in the zot configuration file, as shown in the following example.

``` json
"http": {
...
  "tls": {
    "cert": "/etc/zot/certs/server.cert",
    "key": "/etc/zot/certs/server.key"
  }
```

See [Mutual TLS authentication](#mtls-authentication) for additional information about TLS.

### HTTP basic authentication

When [basic HTTP authentication](https://www.rfc-editor.org/rfc/rfc7617.html) is used, the username and password credentials are joined by a colon (`:`), base64 encoded, and passed in the HTTP Authorization header. The username must not contain a colon. The first colon in the decoded value separates the username from the password, so a colon in the username makes the remainder of the username part of the password.

### HTTP bearer authentication

To avoid passing the username and password credentials for every HTTP request, a zot client can use [bearer token-based authentication](https://www.rfc-editor.org/rfc/rfc6750). In this method, the client first authenticates with a token server and receives a short-lived token. The client then passes this token in the HTTP Authorization header, specifying `Bearer` as the authentication scheme.

Configure bearer authentication in the zot configuration file as shown in this example.

```json
    "http": {
      ...
      "auth": {
        "bearer": {
          "realm": "https://auth.myreg.io/auth/token",
          "service": "myauth",
          "audiences": ["myauth"],
          "issuer": "https://auth.myreg.io",
          "cert": "/etc/zot/auth.crt"
        }
      }
    }
```

The following table lists the configurable attributes.

| Attribute | Description                                                                                                                                                                                    |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `realm`   | A string typically related to the authentication scheme (*BASIC* and *BEARER*).                                                                                                                |
| `service` | The name of the authentication service.                                                                                                                                                        |
| `cert`    | (Required for *traditional* JWT bearer verification unless `awsSecretsManager` or `oidc` is used.) Path to the public key or certificate used to verify tokens. Mutually exclusive with `awsSecretsManager`. Omit when using only [OIDC workload identity](#oidc-bearer-workload-identity). |
| `awsSecretsManager` | (Required for *traditional* JWT bearer verification unless `cert` or `oidc` is used.) Load JWT verification keys from AWS Secrets Manager. Mutually exclusive with `cert`. See [Bearer authentication with AWS Secrets Manager](#bearer-authentication-with-aws-secrets-manager). Omit when using only OIDC workload identity. |
| `oidc`    | (Optional) OIDC workload identity: validate Bearer tokens as OIDC ID tokens (e.g. Kubernetes ServiceAccount, GitHub Actions). No `cert` or `awsSecretsManager` needed when using only OIDC. See [OIDC Bearer (Workload Identity)](#oidc-bearer-workload-identity). |
| `audiences` | (Optional) Accepted values of the `aud` claim of tokens verified with `cert` or `awsSecretsManager`. Defaults to `service`, plus `upstreamTokenEndpoint.service` when an upstream token endpoint is configured. |
| `issuer`  | (Optional) Required value of the `iss` claim of tokens verified with `cert` or `awsSecretsManager`. When omitted, the issuer is not checked. |

Beginning with v2.1.24, tokens verified with `cert` or `awsSecretsManager` must be issued for this registry, as the [distribution token specification](https://distribution.github.io/distribution/spec/auth/jwt/) requires:

- The `aud` claim must name `service`, or a value listed in `audiences`. A token signed by the trusted key but issued for another service is rejected, so a token server that signs for several services with one key cannot replay a token from one of them here.
- The `exp` claim is required.
- When `issuer` is set, the `iss` claim must match it.

> :warning:
> **Upgrade impact:** if your token server issues an audience other than `service`, list it in `audiences` before upgrading, or its tokens are rejected.

When a bearer token is expired, malformed, or not signed by a trusted key, zot returns `401` with a challenge that carries `error="invalid_token"`, as [RFC 6750](https://www.rfc-editor.org/rfc/rfc6750#section-3.1) specifies. Clients that receive this challenge request a new token, so a short-lived token that expires during a long push is refreshed instead of failing the operation.

### Combined authentication

zot can select an authentication path from the credential style used by each client. This allows browser users, OCI clients, CI jobs, and workloads to share one registry. Supported combinations include:

- OpenID browser sessions with API keys for Docker, Podman, containerd, kubelet, and scripts
- OpenID and API keys with bearer challenge settings, so OCI clients can exchange API keys for short-lived bearer tokens
- Workload OIDC tokens with OpenID sessions, API keys, or traditional signed bearer tokens
- htpasswd and LDAP, with either passphrase backend able to validate basic credentials
- htpasswd or LDAP alongside bearer authentication. A registry request with `Authorization: Basic` is checked against htpasswd, LDAP, or an API key even when bearer is enabled. `/zot/auth/token` does not check those passwords. It exchanges an API key, or a JWT whose issuer and audience match `bearer.oidc`. A credential zot does not recognize is rejected, unless `upstreamTokenEndpoint` is set, in which case zot forwards the token request. A client that sends Basic directly, such as Ansible with `force_basic_auth`, reaches the htpasswd and LDAP checks while bearer stays enabled
- mTLS alongside the other authentication methods

When zot is the advertised token endpoint, it exchanges zot-issued API keys and JWTs whose issuer and audience match `bearer.oidc`. A credential zot does not recognize, including an opaque access token, is rejected unless `upstreamTokenEndpoint` is set, in which case zot forwards the token request. An optional upstream token service handles credentials that zot does not own:

```json
{
  "http": {
    "auth": {
      "bearer": {
        "realm": "https://zot.example.com/zot/auth/token",
        "service": "zot.example.com",
        "upstreamTokenEndpoint": {
          "realm": "https://auth.example.com/token",
          "service": "legacy-token-service"
        }
      }
    }
  }
}
```

| Attribute | Description |
|-----------|-------------|
| `upstreamTokenEndpoint.realm` | External token endpoint that receives token requests not owned by a local zot credential source. |
| `upstreamTokenEndpoint.service` | Service value sent to the external token endpoint. |

zot-issued API keys, wrapped API-key tokens, workload OIDC tokens, and configured OpenID provider tokens are never forwarded to `upstreamTokenEndpoint`. When one of those credentials fails, zot rejects it and does not retry anonymously or proxy it upstream. A credential zot does not recognize is forwarded when `upstreamTokenEndpoint` is set.

Beginning with v2.1.24, the token proxy also refuses a request that carries a zot credential in any header, query parameter, or form field. It rejects a request body that is not `application/x-www-form-urlencoded` with `415`, and does not pass cookies in either direction.

#### Anonymous tokens

When repositories mix anonymous and authenticated policies and bearer authentication is advertised, `GET /v2/` without a credential returns `401` with a Bearer challenge. Clients that follow the challenge then call `/zot/auth/token` without a credential.

Beginning with v2.1.24, when at least one repository has an `anonymousPolicy` and `upstreamTokenEndpoint` is not set, that request returns a token that carries no identity. Requests that present this token are authorized only by `anonymousPolicy`, exactly as if no `Authorization` header were sent. An action outside that policy, such as a push, is challenged again so that the client can log in. Clients such as crane, Trivy, Kyverno, and Flux can therefore pull anonymously from these registries.

A credential that fails verification is still rejected, and is not replaced with an anonymous token. When `upstreamTokenEndpoint` is set, a request without a credential is still forwarded there.

Beginning with v2.1.23, traditional bearer tokens with empty or catalog-only `access` claims do not grant repository access through search or other non-catalog routes. Obtain a token with explicit repository grants for those operations; catalog permission alone is not repository read permission.

<a name="per-entry-expiration"></a>

#### Per-entry expiration in the JWT `access` claim

As a zot extension to the [Distribution token authentication specification](https://distribution.github.io/distribution/spec/auth/jwt/), each entry in the JWT `access` claim can carry its own `exp` (expiration) field. When present, zot checks this per-entry expiration in addition to the standard top-level `exp` claim. If a specific access entry has expired, it is skipped during authorization even though the overall token is still valid.

This is useful when a single token grants access to multiple repositories with different lifetimes — for example, a long-lived subscription alongside a time-limited trial.

```json
{
  "access": [
    {
      "type": "repository",
      "name": "product-a",
      "actions": ["pull"],
      "exp": 1893456000
    },
    {
      "type": "repository",
      "name": "product-b-trial",
      "actions": ["pull"],
      "exp": 1705258800
    }
  ]
}
```

In the example above, once the `product-b-trial` entry expires the token still grants pull access to `product-a` (assuming the top-level `exp` has not expired). If the per-entry `exp` is omitted, the entry inherits the token-level expiration as usual.

<a name="bearer-authentication-with-aws-secrets-manager"></a>

#### Bearer authentication with AWS Secrets Manager

You can store JWT verification keys in AWS Secrets Manager and have zot load them dynamically. This allows key rotation without restarting zot and centralizes key management across multiple zot instances.

Configure `awsSecretsManager` under `auth.bearer`:

```json
    "http": {
      ...
      "auth": {
        "bearer": {
          "realm": "https://auth.myreg.io/auth/token",
          "service": "myauth",
          "awsSecretsManager": {
            "region": "us-east-1",
            "secretName": "zot/jwt-verification-keys",
            "refreshInterval": "5m"
          }
        }
      }
    }
```

| Attribute | Description |
|-----------|-------------|
| `region` | (Required) The AWS region where the secret is stored. |
| `secretName` | (Required) The name or ARN of the secret in AWS Secrets Manager. |
| `refreshInterval` | (Optional) How often to refresh keys from AWS. Default: `1m`. |

The secret must be a JSON object mapping key IDs (`kid` values) to verification keys. Each value can be either a PEM-encoded public key string or a JWKS (JSON Web Key Set) JSON string containing a single key.

**Example: PEM-encoded keys**

```json
{
  "key-id-1": "-----BEGIN PUBLIC KEY-----\nMCowBQYDK2VwAyEA...\n-----END PUBLIC KEY-----\n",
  "key-id-2": "-----BEGIN PUBLIC KEY-----\nMIIBIjANBgkqhkiG...\n-----END PUBLIC KEY-----\n"
}
```

**Example: JWKS-encoded keys**

```json
{
  "key-id-1": "{\"keys\":[{\"kty\":\"OKP\",\"crv\":\"Ed25519\",\"x\":\"...\"}]}"
}
```

Supported key types include Ed25519 (EdDSA), RSA (`RS*`/`PS*`), and ECDSA (`ES*`). During verification, zot selects the appropriate key based on the `kid` in the JWT header and uses the corresponding public key (from PEM or JWKS) to verify the signature.

**JWT token requirements**

JWTs presented to zot must include a `kid` (Key ID) header that matches one of the key IDs in the secret. This is how zot selects the correct public key for verification.

Example header:

```json
{
  "alg": "EdDSA",
  "kid": "key-id-1",
  "typ": "JWT"
}
```

Example payload:

```json
{
  "iss": "https://auth.example.com",
  "sub": "service-account-1",
  "aud": ["zot"],
  "exp": 1705258800,
  "iat": 1705255200,
  "access": [
    {
      "type": "repository",
      "name": "my-app",
      "actions": ["pull", "push"]
    }
  ]
}
```

**Key rotation**

To rotate keys without downtime:

1. Add the new key to the secret in AWS Secrets Manager alongside the existing key(s).
2. Update your token issuer to sign new tokens with the new key ID.
3. Wait for the `refreshInterval` to elapse so zot picks up the new key.
4. Remove the old key from the secret once tokens signed with the old key have expired.

**Compatibility and constraints**

- AWS Secrets Manager bearer authentication can coexist with OIDC workload identity: you can configure both sets of credentials, and zot will accept bearer tokens validated either via OIDC or via keys loaded from AWS Secrets Manager.
- The static `cert` option and `awsSecretsManager` are mutually exclusive; zot will refuse to start if both are configured for the same `bearer` block.

**AWS authentication and IAM permissions**

zot uses the default AWS credential chain to authenticate with AWS Secrets Manager, so you can use:

- Environment variables: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` (optional)
- Shared credentials file: `~/.aws/credentials`
- IAM roles (EC2/ECS/EKS)
- Web identity tokens (for example, EKS with IRSA)

The IAM principal used by zot must be allowed to read the secret, for example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:us-east-1:123456789012:secret:zot/jwt-verification-keys-*"
    }
  ]
}
```

**Troubleshooting and security considerations**

- Ensure `region` and `secretName` are set; both are required.
- Check AWS credentials and IAM policy if zot cannot fetch or parse the secret.
- JWTs must include a `kid` header that matches a key in the secret.
- Use least privilege on IAM (only `secretsmanager:GetSecretValue` for the specific secret ARN) and prefer short refresh intervals (1–5 minutes) so rotations are picked up quickly.

<a name="oidc-bearer-workload-identity"></a>

#### OIDC Bearer (Workload Identity)

Workloads (e.g. Kubernetes pods, CI/CD pipelines) can authenticate to zot using **OIDC ID tokens** in the `Authorization: Bearer` header, with no static credentials. The token must be a JWT signed by `issuer` whose audience matches `audiences`. OIDC verification rejects an opaque access token. zot validates the JWT with the configured OIDC issuer and maps claims to identities used for [access control](#authorization). This is often called *workload identity federation*.

Unlike traditional bearer tokens (which carry repository permissions in the JWT `access` claim and bypass `accessControl`), OIDC tokens carry **identity only** — authorization is enforced entirely through [`accessControl`](#authorization) policies. If an OIDC-authenticated user is not listed in any policy, the request is rejected with 403.

You can configure one or more OIDC issuers under `auth.bearer.oidc`. Beginning with v2.1.23, zot routes tokens to their configured issuer before verification instead of contacting unrelated issuers. Unknown issuers are rejected without network requests unless `skipIssuerVerification` is enabled. Neither `cert` nor `awsSecretsManager` is required when using only OIDC workload identity. OIDC can also coexist with traditional bearer authentication (`cert` or `awsSecretsManager`); in that case, zot tries OIDC first, then falls back to traditional bearer verification.

zot lazily initializes OIDC providers on first authentication, so startup is not blocked if an issuer is temporarily unreachable.

Discovery and signing-key requests have a 10-second timeout. Once a verifier is one minute old, the next authentication starts a background refresh while retaining the last working verifier. Refresh failures preserve cached keys, allowing tokens signed by already-known keys to validate during an issuer outage; new keys still require a successful fetch. A successful signing-key fetch replaces the cache, so keys removed by the issuer stop validating tokens.

**Basic configuration**

```json
    "http": {
      ...
      "auth": {
        "bearer": {
          "realm": "https://zot.example.com/zot/auth/token",
          "service": "zot.example.com",
          "oidc": [
            {
              "issuer": "https://kubernetes.default.svc.cluster.local",
              "audiences": ["zot", "https://zot.example.com"]
            }
          ]
        }
      }
    }
```

| Attribute | Description |
|-----------|-------------|
| `issuer` | (Required) OIDC issuer URL that signs the tokens (e.g. Kubernetes API server, GitHub OIDC). |
| `audiences` | (Required) List of acceptable token audiences. At least one must be specified. |
| `claimMapping` | (Optional) [CEL](https://github.com/google/cel-spec) expressions to validate claims and map them to username and groups. See [Claim mapping with CEL](#oidc-claim-mapping). Default username: `claims.iss + '/' + claims.sub`. |
| `certificateAuthority` | (Optional) PEM-encoded CA used to validate the issuer's TLS. Mutually exclusive with `certificateAuthorityFile`. |
| `certificateAuthorityFile` | (Optional) Path to a PEM file for the issuer's TLS CA. Mutually exclusive with `certificateAuthority`. |
| `skipIssuerVerification` | (Optional) Skip issuer verification; for testing only. Default: `false`. |

**Registry token-service login**

Clients that cannot send an OIDC token directly as a Bearer credential can use the registry token-service flow. This includes kubelet authentication through a Kubernetes `imagePullSecret`.

When `auth.bearer.oidc` is configured, an unauthenticated registry request returns a Bearer challenge. `realm` must be the absolute URL of zot's token endpoint, for example `https://zot.example.com/zot/auth/token`. The client sends the OIDC JWT as the HTTP Basic password. zot does not use that username as the registry identity; identity comes from [`claimMapping`](#oidc-claim-mapping). The username must still be a legal [Basic](https://www.rfc-editor.org/rfc/rfc7617#section-2) user-id and must not contain a colon (`:`). A colon splits the decoded credential, so `token:test` makes the password `test:<jwt>` and verification fails. The password zot verifies must be that JWT. An opaque access token, such as an Authelia `authelia_at_…` value, is not verified. zot rejects that token request unless `upstreamTokenEndpoint` is set, in which case it forwards the request. zot validates a matching JWT and returns it as both `token` and `access_token`. The client then retries the registry request with `Authorization: Bearer`. LDAP `memberOf` values are not copied onto this identity. The identity is also a member of every `accessControl.groups` entry whose `users` list contains the mapped username, in addition to groups from `claimMapping.groups`. An `adminPolicy` group matches when either source produces that group name.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: zot-oidc-pull-secret
type: kubernetes.io/dockerconfigjson
stringData:
  .dockerconfigjson: |
    {
      "auths": {
        "zot.example.com": {
          "username": "zot",
          "password": "<oidc-identity-token>"
        }
      }
    }
```

The token-service endpoint supports `GET` and `POST`. In deployments that combine OIDC workload identity with traditional bearer authentication, non-OIDC credentials can be forwarded to the configured upstream token service.

Use `accessControl.repositories` to grant access to the identities produced by the CEL username (for example, a Kubernetes ServiceAccount username such as `system:serviceaccount:<namespace>:<name>` or the default `claims.iss + '/' + claims.sub`). A minimal configuration that ties OIDC workload identities to a repository might look like:

```json
    "http": {
      ...
      "auth": {
        "bearer": {
          "realm": "https://zot.example.com/zot/auth/token",
          "service": "zot.example.com",
          "oidc": [
            {
              "issuer": "https://kubernetes.default.svc.cluster.local",
              "audiences": ["zot"],
              "claimMapping": {
                "username": "claims.iss + '/' + claims.sub"
              }
            }
          ]
        }
      },
      "accessControl": {
        "repositories": {
          "**": {
            "policies": [
              {
                "users": [
                  "https://kubernetes.default.svc.cluster.local/system:serviceaccount:flux-system:source-controller"
                ],
                "actions": ["read", "create", "update", "delete"]
              }
            ]
          }
        }
      }
    }
```

<a name="oidc-claim-mapping"></a>

**Claim mapping with CEL**

The optional `claimMapping` object controls how OIDC token claims are validated and mapped to zot identities. CEL expressions have access to:

- **`claims`**: The OIDC token claims as a map (e.g. `claims.sub`, `claims.email`, `claims['kubernetes.io/serviceaccount/namespace']`).
- **`vars`**: Previously extracted variables (available in `validations`, `username`, and `groups` expressions).

| Sub-attribute | Description |
|---------------|-------------|
| `username` | CEL expression that evaluates to a string used as the zot username. Default: `claims.iss + '/' + claims.sub`. |
| `groups` | CEL expression that evaluates to a list of strings used as group membership. Default: none. |
| `variables` | List of intermediate variables extracted from claims. Each entry has a `name` and a CEL `expression`. Variables are evaluated in order and later entries can reference earlier ones via `vars.<name>`. |
| `validations` | List of rules that must pass for the token to be accepted. Each entry has a boolean CEL `expression` and a `message` returned when the expression evaluates to `false`. |

Example: restricting GitHub Actions tokens to a specific organization and mapping the repository name as the zot username:

```json
          "oidc": [
            {
              "issuer": "https://token.actions.githubusercontent.com",
              "audiences": ["zot"],
              "claimMapping": {
                "variables": [
                  { "name": "owner", "expression": "claims.repository_owner" },
                  { "name": "repo",  "expression": "claims.repository" }
                ],
                "validations": [
                  {
                    "expression": "vars.owner == 'my-org'",
                    "message": "only my-org repositories are allowed"
                  }
                ],
                "username": "vars.repo",
                "groups": "['github-actions', 'ci']"
              }
            }
          ]
```

<a name="mtls-authentication"></a>
## Mutual TLS authentication

zot supports basic TLS and password-less mutual TLS authentication (mTLS). Specifying a `cacert` file in the TLS section of the zot configuration file enables mTLS. The `cacert` parameter is used to validate the client-side TLS certificates.

```json
    "http": {
      ...
      "auth": {
        "tls": {
          "cert": "/etc/zot/certs/server.cert",
          "key": "/etc/zot/certs/server.key",
          "cacert": "/etc/zot/certs/ca.cert"
        }
      }
    }
```

The following table lists the configurable attributes.

| Attribute | Description                                                                                                           |
|-----------|-----------------------------------------------------------------------------------------------------------------------|
| `cert`    | The path and filename of the server's SSL/TLS certificate.                                                            |
| `key`     | The path and filename of the server's registry key.                                                                   |
| `cacert`  | The path and filename of the server's `cacerts` file, which contains trusted certificate authority (CA) certificates. |

### Identity extraction from client certificates

By default, mTLS authentication extracts the client identity from the certificate's Common Name (`CN`) field. However, zot provides flexible configuration options to extract identity from alternative certificate attributes with a fallback chain mechanism.

You can configure identity extraction under the `auth.mtls` section in the zot configuration file:

```json
"http": {
  ...
  "auth": {
    "mtls": {
      "identityAttributes": ["URI", "CommonName"],
      "uriSanPattern": "spiffe://example.org/workload/(.*)",
      "uriSanIndex": 0,
      "dnsSanIndex": 0,
      "emailSanIndex": 0
    }
  }
}
```

#### Identity attributes

The `identityAttributes` array defines an ordered list of certificate attributes to try for identity extraction. If the first attribute fails to extract an identity (e.g., the field is empty or doesn't match the pattern), zot tries the next attribute in the list, and so on.

Supported identity attributes (case-insensitive):

| Attribute | Aliases | Description |
|-----------|---------|-------------|
| `CommonName` | `CN` | Extracts identity from the certificate's Common Name (`CN`) field |
| `Subject` | `DN` | Extracts the full Subject Distinguished Name (DN) |
| `Email` | `rfc822name` | Extracts identity from the Email Subject Alternative Name (SAN) |
| `URI` | `URL` | Extracts identity from the URI Subject Alternative Name (SAN) |
| `DNSName` | `DNS` | Extracts identity from the DNS Subject Alternative Name (SAN) |

**Default behavior:** If no `identityAttributes` are configured, zot defaults to `["CommonName"]` for backward compatibility.

#### URI SAN pattern matching

When using `URI` as an identity attribute, you can specify a regular expression pattern to extract a specific part of the URI. This is particularly useful for `SPIFFE`-based authentication or other URI-based identity systems.

**Example - `SPIFFE` workload identity:**
- Certificate URI SAN: `spiffe://example.org/workload/testuser`
- Pattern: `spiffe://example.org/workload/(.*)`
- Extracted identity: `testuser`

If no `uriSanPattern` is specified, the full URI value is used as the identity.

#### SAN indexes

When a certificate contains multiple values in a Subject Alternative Name field (URI, DNS, or Email), you can specify which value to use with the corresponding index field (0-based indexing):

| Configuration Field | Description | Default |
|---------------------|-------------|---------|
| `uriSanIndex` | Index of the URI SAN to use (maps to `cert.URIs[index]`) | 0 |
| `dnsSanIndex` | Index of the DNS SAN to use (maps to `cert.DNSNames[index]`) | 0 |
| `emailSanIndex` | Index of the Email SAN to use (maps to `cert.EmailAddresses[index]`) | 0 |

### Configuration examples

#### Basic mTLS with Common Name

The simplest configuration uses the certificate's Common Name for identity:

```json
{
  "http": {
    ...
    "tls": {
      "cert": "test/data/server.cert",
      "key": "test/data/server.key",
      "cacert": "test/data/ca.crt"
    },
    "auth": {
      "mtls": {
        "identityAttributes": ["CommonName"]
      }
    }
  }
}
```

#### `SPIFFE` with URI SAN pattern

For `SPIFFE`-based authentication where identity is embedded in the URI:

```json
{
  "http": {
    ...
    "tls": {
      "cert": "test/data/server.cert",
      "key": "test/data/server.key",
      "cacert": "test/data/ca.crt"
    },
    "auth": {
      "mtls": {
        "identityAttributes": ["URI", "CommonName"],
        "uriSanPattern": "spiffe://example.org/workload/(.*)"
      }
    }
  }
}
```

In this configuration, zot first attempts to extract identity from the URI SAN using the regex pattern. If the URI SAN is not present or doesn't match the pattern, it falls back to using the Common Name.

#### Multiple `SANs` with indexing

If a certificate contains multiple email addresses and you want to use the second one:

```json
{
  "http": {
    ...
    "auth": {
      "mtls": {
        "identityAttributes": ["Email", "CommonName"],
        "emailSanIndex": 1
      }
    }
  }
}
```

### Combining mTLS with other authentication methods

mTLS authentication can coexist with other basic authentication methods (htpasswd, LDAP, OpenID, etc.).
mTLS certificate validation is always done first, if the client presents a certificate.
In order to authenticate and establish identity, zot follows the priorities below:

1. If an `Authorization` header is present and basic authentication is enabled, basic authentication is attempted.
2. If an `Authorization` header is present but basic authentication is disabled, the request fails.
3. If a session header is present (for the web-based UI use-case), session authentication is attempted.
4. If mTLS is enabled and client certificates are present, mTLS authentication is attempted.
5. If no authentication is configured, all requests are allowed.
6. If anonymous access is configured, or management endpoints are accessed, those requests are allowed.

This allows for flexible deployment scenarios where different clients can authenticate using different methods based on their capabilities and requirements.

### Preventing automated attacks with failure delay

To help prevent automated attacks, you can add a delayed response to an
authentication failure. Configure the `failDelay` attribute in the
configuration file as shown in the following example.

``` json
"http": {
  "auth": {
    "failDelay": 5
  }
}
```

The `failDelay` attribute specifies a waiting time, in seconds, before zot sends a failure notification to an authenticating user who has been denied access.

## Server-side authentication

You can implement server-side authentication for zot using `htpasswd` or LDAP or both.

> :pencil2:
> When both `htpasswd` and LDAP are configured, zot tries `htpasswd` first. A matching `htpasswd` password succeeds without contacting LDAP. Otherwise zot tries LDAP. A local `htpasswd` account can still authenticate when the LDAP server is unreachable.

### LDAP

zot supports integration with an LDAP-based authentication service such as Microsoft Windows Active Directory (AD). Enable and configure LDAP authentication in the zot configuration file, as shown in the following example.

``` json
"http": {
...
  "auth": {
    "ldap": {
      "credentialsFile": "examples/config-ldap-credentials.json",
      "address": "ldap.example.org",
      "port": 389,
      "startTLS": false,
      "baseDN": "ou=Users,dc=example,dc=org",
      "userAttribute": "uid",
      "userFilter": "(!(nsaccountlock=TRUE))",
      "userGroupAttribute": "memberOf",
      "skipVerify": false,
      "subtreeSearch": true
    }
  }
}
```

The following table lists the configurable attributes for LDAP authentication.

| Attribute       | Description                                                                      |
|-----------------|----------------------------------------------------------------------------------|
| `credentialsFile` | The path to a file containing the bind credentials for LDAP.                   |
| `address`       | The IP address or hostname of the LDAP server.                                   |
| `port`          | The port number used by the LDAP service.                                        |
| `startTLS`      | Set to `true` to enable TLS communication with the LDAP server.                  |
| `baseDN`        | Starting location within the LDAP directory for performing user searches.        |
| `userAttribute` | Attribute name used to obtain the username.                                      |
| `userFilter`    | Optional user filter, which would be used in addition to `userAttribute`         |
| `userGroupAttribute` | Attribute name used to obtain groups to which a user belongs.               |
| `skipVerify`    | Skip TLS verification.                                                           |
| `subtreeSearch` | Set to `true` to expand the scope for search to include subtrees of the base DN. |


To allow for separation of configuration and credentials, the credentials for the LDAP server are specified in a separate file, as shown in the following example. 

``` json
{
  "bindDN":"cn=ldap-searcher,ou=Users,dc=example,dc=org",
  "bindPassword":"ldap-searcher-password"
}
```

The following table lists the configurable attributes of the LDAP credentials file.

| Attribute       | Description                                                                      |
|-----------------|----------------------------------------------------------------------------------|
| `bindDN`        | Base Distinguished Name for the LDAP search.                                     |
| `bindPassword`  | Password of the bind LDAP user.                                                  |


### htpasswd

Enable and configure `htpasswd` authentication in the zot
configuration file, as shown in the following example.

1.  Create and store an `htpasswd` file on the server.

        $ htpasswd -bBn <username> <password> >> /etc/zot/htpasswd

    :pencil2: For strong security, make sure to use the -B option, specifying the bcrypt hashing algorithm. This is the only algorithm supported by zot for `htpasswd`.

2.  Enable `htpasswd` authentication and configure the path to the
    `htpasswd` authentication in the zot configuration file.

    ``` json
    "http": {
    ...
      "auth": {
          "htpasswd": {
            "path": "/etc/zot/htpasswd"
          },
    ```

    The `path` attribute specifies the path and filename of the `htpasswd` file, which contains user names and hashed passwords. 

    zot watches this file and reloads accounts when it changes. Kubernetes Secret volumes update files by atomically replacing symlink targets; zot detects these replacements, so a Secret-mounted `htpasswd` file can be updated without restarting the pod.

#### Browser sessions with htpasswd or LDAP

Beginning with v2.1.24, zot never sends a `WWW-Authenticate: Basic` challenge to a browser, so the browser's native login prompt does not appear and the browser does not cache credentials. zot treats a request as coming from a browser when it carries the UI session header, carries Fetch Metadata (`Sec-Fetch-Mode`), or accepts `text/html`. Registry clients such as Docker, Podman, skopeo, and curl still receive Basic challenges.

A successful same-origin logout also sends `Clear-Site-Data: "cookies"`, which clears cached HTTP credentials. After logging out of the UI, users can log in as a different account.

### Docker client compatibility

With basic authentication enabled (htpasswd or LDAP), zot applies a Docker compatibility workaround on the `/v2/` “ping” endpoint:

- If your access control configuration is **mixed** (you have at least one anonymous repository policy *and* separate policies that require authenticated users, such as default policies, admin policies, or repository `policies` with users), zot returns `401 Unauthorized` with `WWW-Authenticate: Basic realm="..."` on `/v2/` for Docker clients. This triggers the credential flow specific to the Docker client, so the Docker client will send stored credentials on subsequent requests to protected repositories.
- If every configured repository is **anonymous-only** (no authenticated-only rules), `/v2/` continues to return `200` without credentials for Docker.

zot identifies Docker clients by checking for `Docker-Client` in the `User-Agent` header. Podman and other OCI-compliant clients handle per-resource authentication challenges correctly and do not require this `/v2/`-level workaround.

> :pencil2:
> When this automatic workaround applies, anonymous Docker users must `docker login` before using the registry, even for repositories that allow anonymous access. Podman and other OCI-compliant clients are unaffected as they handle per-resource authentication challenges correctly.

**Alternatives:**

- Use bearer token authentication instead of basic auth
- Use Podman or other compliant OCI clients

## Authorization

With an access scheme that relies solely on authentication, any authenticated user would be given complete access to the registry. To better control access, zot supports identity-based repository-level access control (authorization) policies. The access control policy is a function of _repository_, _user_, and the _action_ being performed on that repository.

### Access control policies

Five identity-based types of access control policies are supported:

| Policy type   | Attribute | Access allowed |
|---------------|-----------|-----|
| Default       | `defaultPolicy` | The default policy specifies what actions are allowed if a user is authenticated but does match any user-specific policy. |
| User-specific | `users`, `actions` | A user-specific policy specifies access and actions for explicitly named users. |
| Group-specific | `groups`, `actions` | A group-specific policy specifies access and actions for explicitly named groups. |
| Anonymous     | `anonymousPolicy` | An anonymous policy specifies what an unauthenticated user is allowed to do. This is an appropriate policy when you want to grant open read-only access to one or more repositories. |
| Metrics       | `metrics` | The metrics policy is a access control policy which grants the privilege to read data from the metrics endpoint. |
| Admin         | `adminPolicy` | The admin policy is a global access control policy that grants privileges to perform actions on any repository.  |

Access control is organized by repositories, users, and their actions. Most users of a particular repository will have similar access control requirements and can be served by a repository-specific `defaultPolicy`. Should a user require an exception to the default policy, a user-specific or group-specific override policy can be configured. 

With an `anonymousPolicy`, a repository can allow anonymous actions which do not require user authentication. Finally, one or more users can be designated as administrators, to whom the global `adminPolicy` applies.

A user's access to a particular repository is evaluated first by whether a user-specific policy exists, then by group-specific policies, and then (in order) by default and admin policies.

A group-specific policy can be applied within any type of access policy, including default or admin policies. The group policy name can also be used with LDAP.

#### Admin-only routes

The profiling endpoints under `/v2/_zot/pprof/` and the cosign and notation trust-key upload endpoints require an identity matched by `accessControl.adminPolicy` when any authentication method is enabled. The policy's user, group, and CEL conditions are evaluated for each request.

This is stricter than repository access. If authentication is configured without `accessControl`, authenticated users can access repositories, but nobody can use these admin-only routes. Configure an explicit `adminPolicy` for administrators. Unauthenticated requests receive `401 Unauthorized`, while an authenticated identity that does not match the policy receives `403 Forbidden`.

Traditional bearer tokens authorize repository scopes rather than zot users and groups, so they cannot match `adminPolicy`. Use an identity-based method such as an API key, OpenID session, workload OIDC token, htpasswd, LDAP, or mTLS for administrators.

When authentication is disabled, these routes are open like the rest of the registry.

#### Configuring access control

User identity or group identity can be used as an authorization criterion for allowing actions on one or more repository paths. For specific users, you can choose to allow any combination of read, create, update, or delete actions on specific paths.

When you define policies for specific repository paths, the paths can be specified explicitly or by using `glob` patterns with simple or recursive wildcards. When a repository path matches more than one path description, authorization is granted based on the policy of the longest (most specific) path matched. For example, if policies are defined for path descriptions `**` and `repos2/repo,` the `repos2/repo` path will match both `**` and `repos2/repo` descriptions. In this case, the `repos2/repo` policy will be applied because it is longer.

Note that `**` effectively defines the default policy, as it matches any path not matched by any other per-repository policy. To override all other policies, you can specify a global admin policy.

> :pencil2:
> Always include the read action in any policy that you define. The create, update, and delete actions cannot be used without the read action.

#### Per-user repository namespaces

Beginning with v2.1.23, repository patterns support `${username}`, expanded to the authenticated username before glob matching:

```json
{
  "http": {
    "accessControl": {
      "repositories": {
        "${username}/**": {
          "defaultPolicy": ["read", "create", "update"]
        }
      }
    }
  }
}
```

With authentication configured, this grants `alice` access to `alice/app` and nested repositories such as `alice/team/app`, but not to `bob/app`. Deletion is not granted; add `delete` if needed. The same template works with identity-based authentication methods that use configured authorization; traditional bearer tokens continue to use their token access claims.

Expansion is case-sensitive and requires a username that is a single valid repository-name component. Anonymous identities, uppercase usernames, and usernames containing slashes or glob syntax do not match; zot does not normalize them. Configure your identity provider to return the intended namespace name.

The longest resolved pattern wins. A static rule wins over a template resolving to exactly the same pattern, allowing explicit reservations such as `reserved/**`. Other repository and administrator grants still apply, so avoid broader grants if namespaces must stay private. Catalog filtering uses the same resolved patterns.

#### Disabling anonymous catalog listing

Set `http.accessControl.disableAnonymousCatalog` to `true` to require authentication for `GET /v2/_catalog`, even when repository `anonymousPolicy` rules permit reads:

```json
{
  "http": {
    "accessControl": {
      "disableAnonymousCatalog": true,
      "repositories": {
        "**": {"anonymousPolicy": ["read"]}
      }
    }
  }
}
```

Configure an authentication method alongside this policy. Anonymous catalog requests receive `401 Unauthorized`; anonymous pulls allowed by repository policies remain available. Authenticated catalog results are still filtered by permissions. The setting defaults to `false` and can be hot-reloaded. It controls only the catalog endpoint, not all other ways of discovering public images.

#### Network conditions and trusted proxies

CEL access control policy conditions, configured under `accessControl.repositories.<pattern>.policies[].conditions[].expression`, can inspect the client network information in the request context:

- `req.client.ip` is derived from the TCP peer address. For direct connections, use this field for IP-based authorization.
- `req.client.forwardedFor` contains the values supplied in the `X-Forwarded-For` HTTP header. These values are untrusted because any client can set or spoof this header.

> :warning:
> Never grant access based only on `req.client.forwardedFor`. A client that can reach zot directly can satisfy such a condition by sending a forged `X-Forwarded-For` header.

For example, this condition is insecure:

```cel
// INSECURE: bypassable with a spoofed X-Forwarded-For header.
req.client.forwardedFor.exists(ip, ip.startsWith("10."))
```

When zot is not behind a reverse proxy, check the TCP peer instead:

```cel
req.client.ip.startsWith("10.")
```

When zot is behind a reverse proxy, first verify that `req.client.ip` is the address of a known, trusted proxy. Only then inspect the forwarded client chain:

```cel
req.client.ip == "10.0.0.5" &&
req.client.forwardedFor.size() > 0 &&
req.client.forwardedFor[0].startsWith("192.0.2.")
```

The trusted proxy must overwrite client-supplied `X-Forwarded-For` values rather than append to an untrusted chain. Restrict direct access to zot at the network layer so clients cannot bypass the proxy.

#### Example: Access control configuration

Use the `accessControl` attribute in the configuration file to define a set of identity-based authorization policies, as shown in the following example.

``` json
"http": {
...
  "accessControl": {
    "groups": {
      "group1": {
        "users": ["bob", "mary"]
      },
      "group2": {
        "users": ["alice", "mallory", "jim"]
      }
    },
    "metrics":{
        "users": ["john"]
    },
    "repositories": {
      "**": {
        "policies": [{
          "users": ["charlie"],
          "groups": ["group2"],
          "actions": ["read", "create", "update"]
        }],
        "defaultPolicy": ["read", "create"]
      },
      "tmp/**": {
        "anonymousPolicy": ["read"],
        "defaultPolicy": ["read", "create", "update"]
      },
      "infra/*": {
        "policies": [{
            "users": ["alice", "bob"],
            "actions": ["create", "read", "update", "delete"]
          },
          {
            "users": ["mallory"],
            "groups": ["group1"],
            "actions": ["create", "read"]
          }
        ],
        "defaultPolicy": ["read"]
      },
      "repos2/repo": {
        "policies": [{
            "users": ["bob"],
            "actions": ["read", "create"]
          },
          {
            "users": ["mallory"],
            "actions": ["create", "read"]
          }
        ],
        "defaultPolicy": ["read"]
      }
    },
    "adminPolicy": {
      "users": ["admin"],
      "actions": ["read", "create", "update", "delete"]
    }
  }
```

In this example, five policies are defined:

-   The default policy (`**`) gives all authenticated users the ability to read or create content, while giving user "charlie" and those in "group2" the additional ability to update content.

-   The policy for `tmp/**` matches all repositories under `tmp` recursively and allows all authenticated users to read, create, or update content in those repositories. Unauthenticated users have read-only access to these repositories.

-   The policy for `infra/*` matches all repositories directly under `infra.` Separate policies are defined for specific users, along with a default read-only policy for all other users.

-   The policy for `repos2/repo` matches only that specific repository.

-   An admin policy (`adminPolicy`) gives the user "admin" global authorization to read, create, update, or delete content in any repository, overriding all other policies.

-   A metrics policy (`metrics`) gives the user "john" permissions to read data from the metrics endpoint for monitoring purposes.

:pencil2: If `metrics.anonymousPolicy` allows read access, unauthenticated requests can read metrics. Authenticated users not listed by the metrics ACL are still denied.

:pencil2:  In case of LDAP groups, the group FQDN must be used in the zot configuration. For example ` "groups": ["cn=ldap-group,ou=Groups,dc=example,dc=org"],`.

:pencil2:  In releases prior to zot v2.0.0, authorization policies were defined directly under the `accessControl` key in the zot configuration file.  Beginning with v2.0.0, the set of authorization policies are now defined under a new `repositories` key.

<a name="_social-login"></a>

### Social login using OpenID/OAuth2 

Social login is an authentication/authorization method in which your existing credentials for another site or service can be used to log in to a service such as zot. For example, you can log in to zot using your GitHub account credentials, and zot will contact GitHub to verify your identity using OAuth 2.0 and [OpenID Connect (OIDC)](https://openid.net/connect/) protocols. 

Several social login providers are supported by zot:

- github
- google
- gitlab
- oidc (for example, dex)

The following example shows the zot configuration for these providers:

``` json
{
  "http": {
    "auth": {
      "openid": {
        "providers": {
          "github": {
            "credentialsFile": "examples/github-oidc-credentials.json",
            "scopes": ["read:org", "user", "repo"]
          },
          "google": {
            "credentialsFile": "examples/google-oidc-credentials.json",
            "issuer": "https://accounts.google.com",
            "scopes": ["openid", "email"]
          },
          "gitlab": {
            "credentialsFile": "examples/gitlab-oidc-credentials.json",
            "issuer": "https://gitlab.com",
            "scopes": ["openid", "read_api", "read_user", "profile", "email"]
          },
          "oidc": {
            "credentialsFile": "examples/oidc-credentials.json",
            "issuer": "http://<zot-server>:5556/dex",
            "keypath": "",
            "scopes": ["openid", "profile", "email", "groups"]
          }
        }
      }
    }
  }
}
```

Beginning with v2.1.23, OpenID Connect providers are initialized on the first login attempt, not at registry startup. If discovery is unreachable, that provider's login and callback endpoints return `503 Service Unavailable` and retry initialization on the next attempt; other authentication methods and registry operations remain available. ID-token verification uses the signing algorithms advertised in the provider's discovery document.

OpenID sessions and their API keys also receive membership in every `accessControl.groups.<name>.users` list containing their username, in addition to provider-supplied groups. This allows local group policies, including administrator policies, to apply consistently.

<a name="group-membership-for-stored-identities"></a>

#### Group membership for stored identities

Requests authenticated with an API key or a session cookie rely on user data stored in MetaDB. Beginning with v2.1.24, zot resolves their groups from two sources:

- **Groups from `accessControl.groups`** are read from the current configuration on every request. Removing a user from such a group, or deleting the group, takes effect at once for existing API keys and sessions.
- **Groups reported by LDAP or an OpenID/OIDC provider** are learned only when the user logs in. An API key keeps the provider groups of the user's last login until the user logs in again. Set `apikeyMaxLifetime` to limit how long a key can outlive a change made at the identity provider. See [Limiting API key lifetime](../developer-guide/api-user-guide.md#limiting-api-key-lifetime).

> :warning:
> **Upgrade impact:** earlier releases stored configuration and provider groups together. After upgrading to v2.1.24, the groups stored for a user are ignored, by both API keys and sessions, until the user logs in again. Groups from `accessControl.groups` still apply. Users who get access through LDAP or OpenID/OIDC groups must log in once after the upgrade to restore that access.

#### Custom OpenID discovery URL

Set `http.auth.openid.providers.<provider>.discoveryurl` to the full discovery-document URL when zot cannot reach the issuer's public discovery address, for example when an identity provider is behind a gateway:

```json
{
  "issuer": "https://login.example.com/realms/zot",
  "discoveryurl": "https://keycloak.internal.example.com/realms/zot/.well-known/openid-configuration",
  "credentialsFile": "/etc/zot/oidc-credentials.json",
  "scopes": ["openid", "profile", "email", "groups"]
}
```

Use this object as a provider entry. The discovery document's `issuer` must still match the configured `issuer`; changing the discovery location does not disable issuer verification. Omit `discoveryurl` to use the normal issuer-based location. This option is for OpenID browser login, not `http.auth.bearer.oidc`.

#### Using GitHub teams in authorization policies

When GitHub OpenID login is enabled with `read:org` scope, zot can fetch team memberships and expose them as authorization groups.

GitHub team groups use the form:

`<org>/<team-slug>`

You can reference these values in repository policies through `groups`.

Example:

```json
{
  "http": {
    "auth": {
      "openid": {
        "providers": {
          "github": {
            "credentialsFile": "examples/github-oidc-credentials.json",
            "scopes": ["read:org", "user", "repo"]
          }
        }
      }
    },
    "accessControl": {
      "repositories": {
        "infra/**": {
          "policies": [
            {
              "groups": ["MyOrg/platform-team"],
              "actions": ["read", "create", "update"]
            }
          ]
        }
      }
    }
  }
}
```

> :pencil2:
> Group names preserve GitHub login casing and team slug values. If organization/team fetch is forbidden (for example, missing scope), zot continues authentication but team groups may be unavailable.

To allow for separation of configuration and credentials, the credentials for oidc are specified in a separate file, as shown in the following example.

``` json
{
    "clientid": <client_id>,
    "clientsecret": <client_secret>
}
```

The following table lists the configurable attributes of the oidc credentials file.

| Attribute       | Description   |
|-----------------|---------------|
| `clientid`      | Client ID     |
| `clientsecret`  | Client Secret |


#### Using Google, GitHub, or GitLab

A client logging into zot by social login must specify a supported OpenID/OAuth2 provider as a URL query parameter. A client logging in using Google, GitHub, or GitLab must additionally supply a `callback_ui` value that tells zot where to redirect after a successful authentication. In the typical (and recommended) configuration this value is a same-origin **relative path**; only when its origin is explicitly allowlisted can `callback_ui` be an absolute URL.

The login URL using Google, GitHub, or GitLab uses the following format:

    http://<zot-server>/auth/login?provider=<provider>&callback_ui=<path>

For example, a user logging in to the zot home page using GitHub as the authentication provider sends this URL:

    http://zot.example.com:8080/auth/login?provider=github&callback_ui=/home

Based on the specified provider, zot redirects the login to a provider service with the following URL:

    http://<zot-server>/zot/auth/callback/<provider>

For the GitHub authentication example:

    http://zot.example.com:8080/zot/auth/callback/github

:pencil2: If your network policy doesn't allow inbound connections, the callback will not work and this authentication method will fail.

For security, zot restricts the `callback_ui` parameter to prevent open redirects.

- By default, `callback_ui` must be a **same-origin relative path** (for example, `/v2/` or `/home`).
- If you want to use an **absolute URL** in `callback_ui` (for example, redirect to a custom UI on a different origin), you must add that URL origin to `auth.openid.callbackAllowOrigins`. Absolute URLs are rejected unless their origin is explicitly allowlisted.

Example allowlist configuration:

```json
  "http": {
    ...
    "auth": {
      "openid": {
        "callbackAllowOrigins": ["https://ui.example.com", "http://localhost:3000"],
        "providers": {
          ...
        }
      }
    }
  }
```

### Using GitHub Enterprise

Some self-hosted applications such as GitHub Enterprise require custom auth url,
token url and username claim mapping.

```json
  "http": {
    ...
    "auth": {
      "openid": {
        "providers": {
          "github": {
            "clientid": <client_id>,
            "clientsecret": <client_secret>,
            "authurl": "https://github.company.com/login/oauth/authorize",     // Custom GHE authorization endpoint
            "tokenurl": "https://github.company.com/login/oauth/access_token", // Custom GHE token endpoint
            "scopes": ["read:org", "user", "repo"],
            "claimMapping": {
              "username": "preferred_username"                                 // Custom claim mapping
            }
          }
        }
      }
    }
  }
```

#### Using dex

[dex](https://dexidp.io/) is an identity service that uses OpenID Connect (OIDC) to drive authentication for client apps, such as zot. While this section shows how to use dex with zot, zot supports other OIDC services as well.

Like zot, dex uses a configuration file for setup. To specify zot as a client in dex, configure a `staticClients` entry in the dex configuration file with a zot callback, such as the following example in the dex configuration file:

```yaml
staticClients:
  - id: zot-client
    redirectURIs:
      - 'http://zot.example.com:8080/zot/auth/callback/oidc'
    name: 'zot'
    secret: ZXhhbXBsZS1hcHAtc2VjcmV0
```

In the zot configuration file, configure dex as an OpenID auth provider as in the following example:

```json
  "http": {
    "auth": {
      "openid": {
        "providers": {
          "oidc": {
            "credentialsFile": "examples/sso-oidc-credentials.json",
            "name": "Corporate SSO",
            "issuer": "http://<zot-server>:5556/dex",
            "keypath": "",
            "scopes": ["openid", "profile", "email", "groups"]
          }
        }
      }
    }
  }
```

where `examples/sso-oidc-credentials.json` contains

```json
{
  "clientid": "zot-client",
  "clientsecret": "ZXhhbXBsZS1hcHAtc2VjcmV0"
}
```

A user logging in to zot using dex OpenID authentication sends a URL with dex as a URL query parameter, such as the following example:

`http://zot.example.com:8080/auth/login?provider=oidc`

For detailed information about configuring dex service, see the dex [Getting Started](https://dexidp.io/docs/getting-started/) documentation.


#### Using OpenID/OAuth2 when zot is behind a proxy or load balancer

When the zot registry is running behind a proxy or load balancer, you must provide an external URL for OpenID/OAuth2 clients to redirect back to zot. This `externalUrl` attribute is the URL of the registry, as shown in this example:

```json
  "http": {
    "address": "0.0.0.0",
    "port": "8080",
    "externalUrl": "https://zot.example.com",
    "auth": {
      "openid": {
        "providers": {
          "github": {
            "clientid": <client_id>,
            "clientsecret": <client_secret>,
            "scopes": ["read:org", "user", "repo"]
          }
        }
      }
    }
  }
```
