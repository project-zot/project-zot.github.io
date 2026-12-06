# zot API Command Reference

> :point_right: This article describes the zot REST API commands, parameters, and responses.

The information presented here is adapted from the interactive OpenAPI (formerly swagger) [JSON file](https://github.com/project-zot/zot/blob/main/swagger/swagger.json) in the zot Github project.

For instructions and examples of how to use the zot API, see [Using the zot API](../developer-guide/api-user-guide.md).

> :bulb: **Note:** zot also provides a GraphQL API for enhanced search capabilities. For details on using GraphQL queries, see [Using GraphQL for Enhanced Searches](../articles/graphql.md).


## /zot/auth/apikey

### DELETE `/zot/auth/apikey`

Revokes one API key of the current user, based on the given key ID. An admin can instead revoke all API keys of a user by passing `username`.

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|id|query|string|false|api token id (UUID). Required unless `username` is given.|
|username|query|string|false|Revoke all API keys of this user. Admin only. Cannot be combined with `id`.|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|forbidden (`username` given by a non-admin)|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

### GET `/zot/auth/apikey`

Get list of all API keys for a logged in user

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication


### POST `/zot/auth/apikey`

Can create an api key for a logged in user, based on the provided label and scopes.

> Body parameter

```json
{
  "expirationDate": "string",
  "label": "string",
  "scopes": [
    "string"
  ]
}
```

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|[api.APIKeyPayload](#schemaapi.apikeypayload)|true|api token id (UUID)|

*Example responses*

201 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|created|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|forbidden (request authenticated with an API key)|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/zot/auth/logout`

### POST `/zot/auth/logout`

Logout by removing current session

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok".|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error".|string|

This operation does not require authentication

## `/oras/artifacts/v1/{name}/manifests/{digest}/referrers`

### GET `/oras/artifacts/v1/{name}/manifests/{digest}/referrers`

Get references for an image given a digest and artifact type

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest|path|string|true|image digest|
|artifactType|query|string|true|artifact type|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/v2/`

### GET `/v2/`

Check if this API version is supported

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok".|string|

This operation does not require authentication

## `/v2/_catalog`

### GET `/v2/_catalog`

List all image repositories

*Example responses*

200 Response

```json
{
  "repositories": [
    "string"
  ]
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.RepositoryList](#schemaapi.repositorylist)|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/v2/_oci/ext/discover`

### GET `/v2/_oci/ext/discover`

List all extensions present on registry

*Example responses*

200 Response

```json
{
  "extensions": [
    {
      "description": "string",
      "endpoints": [
        "string"
      ],
      "name": "string",
      "url": "string"
    }
  ]
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.ExtensionList](#schemaapi.extensionlist)|

This operation does not require authentication

## `/v2/_zot/ext/cosign`

### POST `/v2/_zot/ext/cosign`

Upload cosign public keys for verifying signatures

> Body parameter

```yaml
string

```

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|body|body|string|true|Public key content|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request".|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error".|string|

This operation does not require authentication

## `/v2/_zot/ext/mgmt`

### GET `/v2/_zot/ext/mgmt`

Get current server configuration

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|resource|query|string|false|specify resource|

*Enumerated Values*

|Parameter|Value|
|---|---|
|resource|config|

*Example responses*

200 Response

```json
{
  "binaryType": "string",
  "distSpecVersion": "string",
  "http": {
    "auth": {
      "allowAnonymousAccess": true,
      "bearer": {
        "realm": "string",
        "service": "string"
      },
      "htpasswd": {
        "path": "string"
      },
      "ldap": {
        "address": "string"
      },
      "openid": {
        "providers": {
          "property1": {
            "name": "string"
          },
          "property2": {
            "name": "string"
          }
        }
      }
    }
  }
}
```

`http.auth.allowAnonymousAccess` is derived from the access-control policy and is `true` when at least one repository rule defines an `anonymousPolicy`. It is response metadata for clients such as the zot UI, not a configuration attribute.

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[extensions.StrippedConfig](#schemaextensions.strippedconfig)|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error".|string|

This operation does not require authentication

## `/v2/_zot/ext/mgmt/gc`

These endpoints are available beginning with v2.1.24, when the `search` extension is enabled. Only users matching `accessControl.adminPolicy`, including its conditions, can use them. With authentication but without `accessControl`, no user is an admin. Without authentication, anyone can use them. See [Running garbage collection on demand](../articles/storage.md#running-garbage-collection-on-demand).

### POST `/v2/_zot/ext/mgmt/gc`

Starts garbage collection of a store, or of a single repository in it, before the next periodic run. The run is asynchronous; use `GET` to follow its progress.

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|store|query|string|true|`/` for the default store, otherwise a `subPaths` key|
|repo|query|string|false|repository name|

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|GC started|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|missing `store`, or invalid `repo` name|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not an admin|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|unknown store or repository, or GC disabled for the store|string|
|409|[Conflict](https://tools.ietf.org/html/rfc7231#section-6.5.8)|GC of the store or repository is already running|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|storage error while looking up the repository|string|
|503|[Service Unavailable](https://tools.ietf.org/html/rfc7231#section-6.6.4)|GC could not be scheduled; retry later|string|

### GET `/v2/_zot/ext/mgmt/gc`

Returns the status of the current or last run: of the store sweep without `repo`, or of the repository with `repo`. The store status also covers periodic sweeps.

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|store|query|string|true|`/` for the default store, otherwise a `subPaths` key|
|repo|query|string|false|repository name|

*Example responses*

200 Response

```json
{
  "running": false,
  "startedAt": "2026-09-28T03:12:56.543226023Z",
  "finishedAt": "2026-09-28T03:12:57.345123455Z"
}
```

`error` is set to the last error if listing or collecting repositories failed.

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|object|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|not an admin|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|unknown store, GC disabled for the store, or GC never requested for the repository|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

## `/v2/_zot/ext/notation`

### POST `/v2/_zot/ext/notation`

Upload notation certificates for verifying signatures

> Body parameter

```yaml
string

```

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|truststoreType|query|string|false|truststore type|
|body|body|string|true|Certificate content|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request".|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error".|string|

This operation does not require authentication

## `/v2/_zot/ext/userprefs`

### PUT `/v2/_zot/ext/userprefs`

Add bookmarks/stars info

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|action|query|string|true|specify action|
|repo|query|string|true|repository name|

*Enumerated Values*

|Parameter|Value|
|---|---|
|action|toggleBookmark|
|action|toggleStar|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request".|string|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|forbidden|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/v2/{name}/blobs/{digest}`

### DELETE `/v2/{name}/blobs/{digest}`

Delete an image's blob/layer given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest|path|string|true|blob/layer digest|

*Example responses*

202 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|accepted|string|

This operation does not require authentication

### GET `/v2/{name}/blobs/{digest}`

Get an image's blob/layer given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest|path|string|true|blob/layer digest|

*Example responses*

200 Response

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.ImageManifest](#schemaapi.imagemanifest)|

This operation does not require authentication

### HEAD `/v2/{name}/blobs/{digest}`

Check an image's blob/layer given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest|path|string|true|blob/layer digest|

*Example responses*

200 Response

```json
{
  "annotations": {
    "property1": "string",
    "property2": "string"
  },
  "artifactType": "string",
  "config": {
    "annotations": {
      "property1": "string",
      "property2": "string"
    },
    "artifactType": "string",
    "data": [
      0
    ],
    "digest": "string",
    "mediaType": "string",
    "platform": {
      "architecture": "string",
      "os": "string",
      "os.features": [
        "string"
      ],
      "os.version": "string",
      "variant": "string"
    },
    "size": 0,
    "urls": [
      "string"
    ]
  },
  "layers": [
    {
      "annotations": {
        "property1": "string",
        "property2": "string"
      },
      "artifactType": "string",
      "data": [
        0
      ],
      "digest": "string",
      "mediaType": "string",
      "platform": {
        "architecture": "string",
        "os": "string",
        "os.features": [
          "string"
        ],
        "os.version": "string",
        "variant": "string"
      },
      "size": 0,
      "urls": [
        "string"
      ]
    }
  ],
  "mediaType": "string",
  "schemaVersion": 0,
  "subject": {
    "annotations": {
      "property1": "string",
      "property2": "string"
    },
    "artifactType": "string",
    "data": [
      0
    ],
    "digest": "string",
    "mediaType": "string",
    "platform": {
      "architecture": "string",
      "os": "string",
      "os.features": [
        "string"
      ],
      "os.version": "string",
      "variant": "string"
    },
    "size": 0,
    "urls": [
      "string"
    ]
  }
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.ImageManifest](#schemaapi.imagemanifest)|

*Response Headers*

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|200|constants.DistContentDigestKey|object||none|

This operation does not require authentication

## `/v2/{name}/blobs/uploads`

### POST `/v2/{name}/blobs/uploads`

Create a new image blob/layer upload

Beginning with v2.1.23, the optional `digest-algorithm` query parameter provides an algorithm hint for a multi-request upload, for example `POST /v2/example/blobs/uploads/?digest-algorithm=sha512`. It must name an available digest algorithm. Empty, repeated, or unsupported values return `400 DIGEST_INVALID`. For a monolithic upload supplying `digest`, the algorithm hint must match that digest's algorithm. The final upload `PUT` still supplies the complete `digest`.

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest-algorithm|query|string|false|digest algorithm hint for a multi-request upload|

*Example responses*

202 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|accepted|string|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|unauthorized|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

*Response Headers*

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|202|Location|string||/v2/{name}/blobs/uploads/{session_id}|
|202|Range|string||0-0|

This operation does not require authentication

## `/v2/{name}/blobs/uploads/{session_id}`

### DELETE `/v2/{name}/blobs/uploads/{session_id}`

Delete an image's blob/layer given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|session_id|path|string|true|upload session_id|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

### GET `/v2/{name}/blobs/uploads/{session_id}`

*Get an image's blob/layer upload given a session_id

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|session_id|path|string|true|upload session_id|

*Example responses*

204 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|204|[No Content](https://tools.ietf.org/html/rfc7231#section-6.3.5)|no content|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

### PATCH `/v2/{name}/blobs/uploads/{session_id}`

Resume an image's blob/layer upload given an session_id

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|session_id|path|string|true|upload session_id|

*Example responses*

202 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|202|[Accepted](https://tools.ietf.org/html/rfc7231#section-6.3.3)|accepted|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|416|[Range Not Satisfiable](https://tools.ietf.org/html/rfc7233#section-4.4)|range not satisfiable|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

*Response Headers*

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|202|Location|string||/v2/{name}/blobs/uploads/{session_id}|
|202|Range|string||0-128|

This operation does not require authentication

### PUT `/v2/{name}/blobs/uploads/{session_id}`

Update and finish an image's blob/layer upload given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|session_id|path|string|true|upload session_id|
|digest|query|string|true|blob/layer digest|

*Example responses*

201 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|created|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/v2/{name}/manifests/{reference}`

### DELETE `/v2/{name}/manifests/{reference}`

Delete an image's manifest given a reference or a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|reference|path|string|true|image reference or digest|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|

This operation does not require authentication

### GET `/v2/{name}/manifests/{reference}`

Get an image's manifest given a reference or a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|reference|path|string|true|image reference or digest|

*Example responses*

200 Response

```json
{
  "annotations": {
    "property1": "string",
    "property2": "string"
  },
  "artifactType": "string",
  "config": {
    "annotations": {
      "property1": "string",
      "property2": "string"
    },
    "artifactType": "string",
    "data": [
      0
    ],
    "digest": "string",
    "mediaType": "string",
    "platform": {
      "architecture": "string",
      "os": "string",
      "os.features": [
        "string"
      ],
      "os.version": "string",
      "variant": "string"
    },
    "size": 0,
    "urls": [
      "string"
    ]
  },
  "layers": [
    {
      "annotations": {
        "property1": "string",
        "property2": "string"
      },
      "artifactType": "string",
      "data": [
        0
      ],
      "digest": "string",
      "mediaType": "string",
      "platform": {
        "architecture": "string",
        "os": "string",
        "os.features": [
          "string"
        ],
        "os.version": "string",
        "variant": "string"
      },
      "size": 0,
      "urls": [
        "string"
      ]
    }
  ],
  "mediaType": "string",
  "schemaVersion": 0,
  "subject": {
    "annotations": {
      "property1": "string",
      "property2": "string"
    },
    "artifactType": "string",
    "data": [
      0
    ],
    "digest": "string",
    "mediaType": "string",
    "platform": {
      "architecture": "string",
      "os": "string",
      "os.features": [
        "string"
      ],
      "os.version": "string",
      "variant": "string"
    },
    "size20": 0,
    "urls": [
      "string"
    ]
  }
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.ImageManifest](#schemaapi.imagemanifest)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

*Response Headers*

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|200|constants.DistContentDigestKey|object||none|

This operation does not require authentication

### HEAD `/v2/{name}/manifests/{reference}`

Check an image's manifest given a reference or a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|reference|path|string|true|image reference or digest|

*Example responses*

200 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|ok|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error".|string|

*Response Headers*

|Status|Header|Type|Format|Description|
|---|---|---|---|---|
|200|constants.DistContentDigestKey|object||none|

This operation does not require authentication

### PUT `/v2/{name}/manifests/{reference}`

Update an image's manifest given a reference or a digest

When a repository quota is exceeded, a push returns `413` with a `DENIED` error. For `maxRepoBytes`, the error detail contains the current size, projected size, and configured limit as byte-count strings. Byte-quota accounting failures return `503` when accounting is unavailable or `500` when stored size metadata is invalid. See [Repository quotas](../articles/storage.md#repository-quotas).

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|reference|path|string|true|image reference or digest|

*Example responses*

201 Response

```json
"string"
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|201|[Created](https://tools.ietf.org/html/rfc7231#section-6.3.2)|created|string|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|413|[Content Too Large](https://www.rfc-editor.org/rfc/rfc9110#section-15.5.14)|repository quota exceeded|DENIED error|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|
|503|[Service Unavailable](https://www.rfc-editor.org/rfc/rfc9110#section-15.6.4)|byte-quota accounting unavailable|DENIED error|

This operation does not require authentication

## `/v2/{name}/referrers/{digest}`

### GET `/v2/{name}/referrers/{digest}`

Get referrers given a digest

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|digest|path|string|true|digest|
|artifactType|query|string|false|artifact type|

*Example responses*

200 Response

```json
{
  "annotations": {
    "property1": "string",
    "property2": "string"
  },
  "artifactType": "string",
  "manifests": [
    {
      "annotations": {
        "property1": "string",
        "property2": "string"
      },
      "artifactType": "string",
      "data": [
        0
      ],
      "digest": "string",
      "mediaType": "string",
      "platform": {
        "architecture": "string",
        "os": "string",
        "os.features": [
          "string"
        ],
        "os.version": "string",
        "variant": "string"
      },
      "size": 0,
      "urls": [
        "string"
      ]
    }
  ],
  "mediaType": "string",
  "schemaVersion": 0,
  "subject": {
    "annotations": {
      "property1": "string",
      "property2": "string"
    },
    "artifactType": "string",
    "data": [
      0
    ],
    "digest": "string",
    "mediaType": "string",
    "platform": {
      "architecture": "string",
      "os": "string",
      "os.features": [
        "string"
      ],
      "os.version": "string",
      "variant": "string"
    },
    "size": 0,
    "urls": [
      "string"
    ]
  }
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[api.ImageIndex](#schemaapi.imageindex)|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|
|500|[Internal Server Error](https://tools.ietf.org/html/rfc7231#section-6.6.1)|internal server error|string|

This operation does not require authentication

## `/v2/{name}/tags/list`

### GET `/v2/{name}/tags/list`

List all image tags in a repository

*Parameters*

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|name|path|string|true|repository name|
|n|query|integer|true|limit entries for pagination|
|last|query|string|true|last tag value for pagination|

*Example responses*

200 Response

```json
{
  "name": "string",
  "tags": [
    "string"
  ]
}
```

*Responses*

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|OK|[common.ImageTags](#schemacommon.imagetags)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|bad request".|string|
|404|[Not Found](https://tools.ietf.org/html/rfc7231#section-6.5.4)|not found|string|

This operation does not require authentication
