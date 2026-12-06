# OCI Registry Mirroring With zot

> :point_right: A `zot` registry can mirror one or more upstream OCI registries, including popular cloud registries such as Docker Hub and Google Container Registry (gcr.io).

A key use case for zot is to act as a mirror for upstream registries. If an upstream registry is OCI distribution-spec conformant for pulling images, you can use zot's `sync` feature to implement a downstream mirror, synchronizing OCI images and corresponding artifacts. Because synchronized images are stored in zot's local storage, registry mirroring allows for a fully distributed disconnected container image build pipeline. Container image operations terminate in local zot storage, which may reduce network latency and costs.

> :warning: Beginning with zot v2.1.22, sync preserves upstream media types and digests. To sync Docker-format images (`application/vnd.docker.distribution.manifest.v2+json`), enable [`http.compat`](../admin-guide/admin-configuration.md#compatibility-with-other-image-schema-types) as `["docker2s2"]`. Without this compatibility setting, zot rejects Docker schema 2 content instead of converting it to OCI.

## Mirroring modes

For mirroring an upstream registry, two common use cases are a fully mirrored or a pull through (on-demand) cache registry.

As with git, wherein every clone is a full repository, you can configure your local zot instance to be a fully mirrored OCI registry. For this mode, configure zot for synchronization by periodic polling, not on-demand. Zot copies and caches a full copy of every image on the upstream registry, updating the cache whenever polling discovers a change in content or image version at the upstream registry.

For a pull through cache mirrored registry, configure zot for on-demand synchronization. When an image is first requested from the local zot registry, the image is downloaded from the upstream registry and cached in local storage. Subsequent requests for the same image are served from zot's cache. Images that have not been requested are not downloaded. If a polling interval is also configured, zot periodically polls the upstream registry for changes, updating any cached images if changes are detected.

> :pencil2:
> Because Docker Hub rate-limits pulls and does not support catalog listing, do not use polled mirroring with Docker Hub. Use only on-demand mirroring with Docker Hub.

## When to enable compat

Enable `http.compat: ["docker2s2"]` when any of the following apply:

- Upstream images use [Docker Image Manifest v2, Schema 2](https://distribution.github.io/distribution/spec/manifest-v2-2/) and you need to store them unchanged (common on Docker Hub and operator/catalog images)
- Docker-format upstream images have cosign or notation signatures and referrers tied to their Docker manifest digests

You can omit `compat` only when all synchronized content is OCI-formatted. Sync preserves the upstream digest in either case.

| Workload | `http.compat` |
|----------|---------------|
| OCI-only upstream | omit |
| Mixed Docker/OCI upstream | `["docker2s2"]` |
| On-demand pull-through cache for all image types | `["docker2s2"]` |

> :pencil2: `preserveDigest` is deprecated and ignored beginning with v2.1.22. Remove it from new configurations. Digest preservation is automatic, while `http.compat` controls whether Docker schema 2 content is accepted.

## Migrating or updating a registry using mirroring

Mirroring zot using the `sync` feature allows you to easily migrate a registry. In situations such as the following, zot mirroring provides an easy solution.

- Migrating an existing zot or non-zot registry to a new location.

    Provided that the source registry is OCI-compliant for image pulls, you can mirror the registry to a new zot registry, delete the old registry, and reroute network traffic to the new registry.

- Updating (or downgrading) a zot registry.

    To minimize downtime during an update, or to avoid any incompatibilities between zot releases that would preclude an in-place update, you can bring up a new zot registry with the desired release and then migrate from the existing registry.

To ensure a complete migration of the registry contents, set a polling interval in the configuration of the new zot registry and set `prefix` to `**`, as shown in this example:

```json
  {
  	"urls": [
  		"https://registry1:5000"
  	],
  	"pollInterval": "12h",
  	"onDemand": true,
  	"content": [
  		{
  			"prefix": "**"
  		}
  	]
  }
```

## Basic configuration for mirroring with sync

The `sync` feature of zot is an [extension](https://github.com/opencontainers/distribution-spec/tree/main/extensions) of the OCI-compliant registry implementation. You can configure the `sync` feature under the `extensions` section of the zot configuration file, as shown in this example.

Configure `http.compat: ["docker2s2"]` in the same configuration file when an upstream can return Docker schema 2 content. See [When to enable compat](#when-to-enable-compat).

```json
  "extensions": {
    "sync": {
      "credentialsFile": "./examples/sync-auth-filepath.json",
      "registries": [
        {
          "urls": [
            "https://registry1:5000"
          ],
          "onDemand": false,
          "pollInterval": "6h",
          "platforms": ["linux/amd64", "linux/arm64"],
          "tlsVerify": true,
          "certDir": "/home/user/certs",
          "maxRetries": 3,
          "retryDelay": "5m",
          "maxRetryDelay": "30m",
          "onlySigned": true,
          "content": [
            {
              "prefix": "/repo2/repo",
              "tags": {
                "regex": "4.*",
                "semver": true
              },
              "destination": "/repo2",
              "stripPrefix": true,
              "platforms": ["linux/amd64"]
            }
          ]
        }
      ]
    }
  }
```

The following table lists the configurable attributes for the `sync` feature:

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 75%" />
</colgroup>
<thead>
<tr class="header">
<th style="text-align: left;">Attribute</th>
<th style="text-align: left;">Description</th>
</tr>
</thead>
<tbody>
<tr class="even">
<td style="text-align: left;"><p><strong>credentialsFile</strong></p></td>
<td style="text-align: left;"><p>The location of a local file containing credentials for other registries, as in the following example: <pre>{<br/>&nbsp;&nbsp;"127.0.0.1:8080": {<br/>&nbsp;&nbsp;&nbsp;&nbsp;"username": "user",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"password": "pass"<br/>&nbsp;&nbsp;},<br/>&nbsp;&nbsp;"registry2:5000": {<br/>&nbsp;&nbsp;&nbsp;&nbsp;"username": "user2",<br/>&nbsp;&nbsp;&nbsp;&nbsp;"password": "pass2"<br/>&nbsp;&nbsp;}<br/>}</pre></p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>urls</strong></p></td>
<td style="text-align: left;"><p>A list of one or more URLs to an upstream image registry. If the main URL fails, the sync process will try the next URLs in the listed order.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>onDemand</strong></p></td>
<td style="text-align: left;"><ul>
<li><p><code>true</code>: When an image is requested by the user, pull it from the upstream registries and serve it to the user.</p></li>
<li><p><code>false</code>: When an image is requested by the user, serve it only if already synced in the local registry.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>manifestCheckInterval</strong></p></td>
<td style="text-align: left;"><p>For on-demand sync, the minimum interval between upstream manifest checks for a tag that is already cached locally. During this interval, zot serves the cached manifest without contacting the upstream registry. The default is <code>0s</code>, which checks upstream on every request. Beginning with v2.1.24, a negative value such as <code>-1</code> never checks a locally present tag upstream. Digest-based requests are not affected. See <a href="#never-checking-stored-tags-upstream">Never checking stored tags upstream</a>.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>manifestCheckTimeout</strong></p></td>
<td style="text-align: left;"><p>For on-demand sync, the maximum time the upstream registry has to accept the connection and answer the manifest request, retries included. When it expires, a locally present manifest is served. The default is <code>0</code>, which leaves the request bounded only by <strong>syncTimeout</strong>. Requires <strong>onDemand</strong>. Available beginning with v2.1.24. See <a href="#bounding-the-upstream-manifest-check">Bounding the upstream manifest check</a>.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>exclude</strong></p></td>
<td style="text-align: left;"><p>A list of <a href="https://en.wikipedia.org/wiki/Glob_(programming)">glob</a> patterns of local repository names that this registry never syncs, periodically or on demand. Exclusions win over <strong>content</strong> rules. Available beginning with v2.1.24. See <a href="#excluding-repositories-from-sync">Excluding repositories from sync</a>.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>onDemandInBackground</strong></p></td>
<td style="text-align: left;"><p>When <code>true</code>, a local manifest miss immediately returns <code>404</code> and queues an on-demand sync in the background. Requires <strong>onDemand</strong> and is incompatible with <strong>manifestCheckInterval</strong>. Use this only when clients can fall back to another registry while zot fills its local storage.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>pollInterval</strong></p></td>
<td style="text-align: left;"><p>The period in seconds between polling of a remote registry. If no value is specified, no periodic polling will occur. If a value is set and the <strong>content</strong> attributes are configured, periodic synchronization is enabled and will run at the specified value.<br/><br/><strong>Note:</strong> Because Docker Hub rate-limits pulls and does not support catalog listing, do not use polled mirroring with Docker Hub. Use only onDemand mirroring with Docker Hub.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>platforms</strong></p></td>
<td style="text-align: left;"><p>Optional periodic-sync allowlist of platform strings in <code>os/arch[/variant]</code> form or as a bare architecture such as <code>amd64</code>. Include <code>&quot;&quot;</code> to copy descriptors that have no platform. zot copies only matching children of a multi-architecture index. Omit the attribute or use an empty list to copy all platforms. On-demand sync ignores this setting.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>tlsVerify</strong></p></td>
<td style="text-align: left;"><ul>
<li><p><code>false</code>: TLS will not be verified.</p></li>
<li><p><code>true</code>: (Default) The TLS connection to the destination registry will be verified.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>certDir</strong></p></td>
<td style="text-align: left;"><p>If a path is specified, use
certificates (*.crt, *.cert, *.key files) at this path when connecting to the destination registry or daemon. If no path is specified, use the default certificates directory. Beginning with v2.1.23, all <code>.crt</code> files contribute to the trusted CA bundle, so a later filename such as <code>tls.crt</code> no longer replaces <code>ca.crt</code>.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>maxRetries</strong></p></td>
<td style="text-align: left;"><p>The maximum number of retries if an
error occurs during either an on-demand or periodic synchronization. If no value is specified, no retries will occur.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>retryDelay</strong></p></td>
<td style="text-align: left;"><p>The interval in seconds between retries. This attribute is mandatory when maxRetries is configured.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>maxRetryDelay</strong></p></td>
<td style="text-align: left;"><p>Optional maximum HTTP retry delay. When greater than <strong>retryDelay</strong>, retry delays use exponential backoff up to this value. It requires <strong>retryDelay</strong> and cannot be smaller than it. When omitted, it defaults to <strong>retryDelay</strong>, preserving a fixed retry interval.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>syncTimeout</strong></p></td>
<td style="text-align: left;"><p>The timeout duration for on-demand sync operations. This timeout applies to the entire image sync operation, including downloading the manifest and all associated blobs (layers, config, referrers, etc.). If the requesting client disconnects, the sync operation will continue in the background until this timeout is reached. If not specified or set to zero, the default timeout of 3 hours is used. This prevents sync operations from being cancelled when HTTP clients disconnect (e.g., Kubernetes timeout/retries).</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>onlySigned</strong></p></td>
<td style="text-align: left;"><ul>
<li><p><code>false</code>: Synchronize signed or unsigned images.</p></li>
<li><p><code>true</code>: Synchronize only signed images (either notary or cosign).</p></li>
</ul></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>preserveDigest</strong></p></td>
<td style="text-align: left;"><p>Deprecated and ignored beginning with v2.1.22. Sync always preserves upstream digests. Enable <code>http.compat: [&quot;docker2s2&quot;]</code> to accept Docker schema 2 content.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>syncLegacyCosignTags</strong></p></td>
<td style="text-align: left;"><p>When <code>true</code> (default), sync legacy cosign/SBOM tags (for example, tag names derived from the image digest such as <code>sha256-&lt;digest&gt;.sig</code> or <code>sha256-&lt;digest&gt;.sbom</code>). Set to <code>false</code> to skip syncing these tags and reduce synced content.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>reqConcurrent</strong></p></td>
<td style="text-align: left;"><p>Maximum number of concurrent requests to each upstream host. The default is <code>3</code>. A configured value must be greater than zero.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>reqPerSec</strong></p></td>
<td style="text-align: left;"><p>Maximum request rate to each upstream host. Requests are unlimited by default. A configured value must be finite and greater than zero.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>disableHTTP2</strong></p></td>
<td style="text-align: left;"><p>Set to <code>true</code> to use HTTP/1.1 instead of HTTP/2 for upstream requests. This can improve throughput when multiple parallel connections perform better than one multiplexed HTTP/2 connection.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><strong>maxIdleConnsPerHost</strong></p></td>
<td style="text-align: left;"><p>Maximum number of idle HTTP connections retained for each upstream host. A configured value must be greater than zero. When unset, the Go HTTP transport default is <code>2</code>; when <code>disableHTTP2</code> is <code>true</code>, zot instead defaults this pool to the effective <code>reqConcurrent</code> value.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><strong>content</strong></p></td>
<td style="text-align: left;"><p>The included attributes in this section specify which content will be pulled. If this section is not populated, periodic polling will not occur. The included attributes can also filter which on-demand images are pulled.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>prefix</strong></p></td>
<td style="text-align: left;"><p>On the remote registry, the path from which images will be pulled. This path can be a string that exactly matches the remote path, or it can be a <a href="https://en.wikipedia.org/wiki/Glob_(programming)">glob</a> pattern. For example, the path can include a wildcard (<strong>*</strong>) or a recursive wildcard (<strong>**</strong>).</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>platforms</strong></p></td>
<td style="text-align: left;"><p>Optional periodic-sync platform allowlist for this content rule, using the same entry forms as the registry-level <strong>platforms</strong> value. When present, it overrides that value. An empty list selects all platforms; omission inherits the registry-level value. On-demand sync ignores this setting.</p></td>
</tr>

<tr class="even">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>tags</strong></p></td>
<td style="text-align: left;"><p>The included attributes in this optional section specify how remote images will be selected for synchronization based on image tags.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>tags.regex</strong></p></td>
<td style="text-align: left;"><p>Specifies a regular expression for matching image tags. Images whose tags do not match the expression are not pulled.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>tags.semver</strong></p></td>
<td style="text-align: left;"><p>Specifies whether image tags are to be filtered by semantic versioning (<a href="https://semver.org/">semver</a>) compliance.</p>
<ul>
<li><p><code>false</code>: Do not filter by semantic versioning.</p></li>
<li><p><code>true</code>: Filter by semantic versioning.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>destination</strong></p></td>
<td style="text-align: left;"><p>Specifies the local path in which pulled images are to be stored.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>&emsp;&emsp;<strong>stripPrefix</strong></p></td>
<td style="text-align: left;"><p>Specifies whether the prefix path from the remote registry will be retained or replaced when the image is stored in the zot registry.</p>
<ul>
<li><p><code>false</code>: Retain the source prefix, append it to the destination path.</p></li>
<li><p><code>true</code>: Remove the source prefix.</p>
<div class="note">
<p><strong>Note:</strong> If the source prefix was specified with meta-characters (such as <strong>**</strong>), only the prefix segments that precede the meta-characters are removed. Any remaining path segments are appended to the destination path. Beginning with v2.1.24, only whole path segments are removed: with the prefix <code>repo1/repo*</code>, the repository <code>repo1/repo-a</code> is stored as <code>repo-a</code> under the destination, not <code>-a</code>.</p>
</div></li>
</ul></td>
</tr>
</tbody>
</table>

### Selecting platforms for periodic sync

Use `platforms` to create a sparse local copy of a multi-architecture image. The registry-level list supplies the default for periodic sync, and a content rule can override it:

```json
{
  "urls": ["https://registry.example.com"],
  "pollInterval": "6h",
  "platforms": ["linux/amd64", "linux/arm64"],
  "content": [{
    "prefix": "edge/**",
    "platforms": ["linux/arm64/v8"]
  }]
}
```

The index retains its upstream digest even when only selected child manifests are stored. Storage validation, garbage collection, scanning, and scrub tolerate children that were intentionally omitted. On-demand sync remains demand-driven and ignores both platform lists.

Platform entries can use `os/arch`, `os/arch/variant`, or a bare architecture such as `amd64`. Include an empty string (`""`) in a nonempty allowlist to retain descriptors that do not declare a platform, including attestation-style entries.

### On-demand sync in the background

Set both `onDemand` and `onDemandInBackground` to return immediately when a manifest is absent locally and populate it asynchronously:

```json
{
  "urls": ["https://registry-1.docker.io"],
  "onDemand": true,
  "onDemandInBackground": true
}
```

The initial manifest request receives a real `404`; later requests succeed after the background sync completes. Blob misses alone do not start background sync. Do not enable this mode when zot is the client's only registry, and do not combine it with `manifestCheckInterval`.

### Streaming on-demand sync

Beginning with v2.1.23, set `stream: true` on an on-demand registry entry to let clients pull blobs as zot downloads them, instead of waiting for the entire image to be committed:

```json
{
  "extensions": {
    "sync": {
      "registries": [{
        "urls": ["https://registry.example.com"],
        "onDemand": true,
        "stream": true,
        "maxConcurrentStreams": 32,
        "content": [{"prefix": "**"}]
      }]
    }
  }
}
```

Streaming is disabled by default. It requires `onDemand: true`, explicit HTTPS upstream URLs, and TLS verification. Do not combine it with `tlsVerify: false`, `onDemandInBackground`, `maxRetries`, or `retryDelay`; zot rejects these combinations. If a separate matching rule enables `onDemandInBackground`, that mode takes precedence for new syncs.

zot returns the upstream manifest before completing the cache fill. The background download is pinned to that manifest's digest and source registry, so a moving tag cannot mix content from different images. Concurrent clients share in-flight downloads; a client disconnect ends only its subscription, not the background sync. Bytes reach clients before zot finishes digest verification, so use a trusted upstream and keep TLS verification enabled.

Beginning with v2.1.24, when a client is waiting on a streamed blob whose download has not started, zot downloads that blob ahead of the other queued downloads, using a separate per-host request budget. Each blob is still downloaded from upstream only once.

`maxConcurrentStreams` is a positive limit on distinct blobs, not clients or images. The default is 32, shared across all streaming registries; every streaming entry must specify the same effective value. Existing local blobs do not use stream slots. If streaming cannot be set up or the cap is reached, the request uses ordinary on-demand sync.

For multi-architecture images, the index is synced normally; each requested platform manifest can then stream its own blobs. A failure during an active stream can interrupt the client transfer; fallback does not make an already-started response error-free.

#### Staging space

Streaming stages blobs on local disk, not entirely in memory. Local storage uses its root directory; S3, GCS, and Azure deployments must set `extensions.sync.downloadDir` to a writable local staging directory.

Allow roughly the total size of images syncing concurrently, plus room for committed local content. A single 20 GiB layer needs about 20 GiB of staging space. Sharing a stream across staging roots on different filesystems can require an extra copy. `maxConcurrentStreams` bounds the number of staged blobs, not their aggregate bytes.

Temporary `_stream/` files are removed after the sync and its clients finish. After a crash, zot removes orphaned stream files at the next startup. Do not remove active staging files while zot is running.

### Controlling on-demand upstream requests

The following example revalidates a cached tag at most once every five minutes and limits each upstream host to 20 concurrent requests and 100 requests per second. It also uses a larger HTTP/1.1 connection pool for high-throughput transfers.

```json
{
  "extensions": {
    "sync": {
      "registries": [
        {
          "urls": ["https://registry.example.com"],
          "onDemand": true,
          "manifestCheckInterval": "5m",
          "reqConcurrent": 20,
          "reqPerSec": 100,
          "disableHTTP2": true,
          "maxIdleConnsPerHost": 20
        }
      ]
    }
  }
}
```

These limits are applied independently for each upstream host. When concurrent clients request the same uncached image, zot coalesces those requests into one sync operation.

### Never checking stored tags upstream

Beginning with v2.1.24, set `manifestCheckInterval` to a negative value, such as `-1`, to serve a locally present tag without contacting the upstream registry. Use this for release tags that are never pushed again, or when the upstream registry is often unreachable:

```json
{
  "urls": ["https://registry-1.docker.io"],
  "onDemand": true,
  "manifestCheckInterval": -1
}
```

- A locally present tag is served without an upstream check, even when it was copied into storage instead of synced, and after zot restarts.
- A tag that is not present locally is still synced on demand.
- A tag that is pushed again upstream is not updated locally.
- With `content` rules, the setting applies only to the repositories that those rules match.

### Bounding the upstream manifest check

For an on-demand request for a tag, zot asks the upstream registry for the manifest, to check whether the tag moved, before it serves the locally stored manifest. When the upstream cannot be reached, for example because packets to it are dropped, that request fails only after the TCP connection timeout. Clients such as Docker often give up before zot falls back to the stored manifest.

Beginning with v2.1.24, `manifestCheckTimeout` limits how long the upstream has to answer:

```json
{
  "urls": ["https://registry-1.docker.io"],
  "onDemand": true,
  "manifestCheckTimeout": "10s",
  "manifestCheckInterval": "5m"
}
```

When the timeout expires, zot abandons the upstream request and handles it like any other failed upstream check: a locally present manifest is served, and a manifest that is not stored locally returns an error instead of a response that never arrives.

- The default is `0`, which leaves the request bounded only by `syncTimeout`. A negative value is rejected.
- It requires `onDemand`; periodic sync is not affected.
- It covers the connection, the TLS handshake, and the manifest response, including retries set by `maxRetries`. It does not cover a request to a separate token server, or downloading the image after the manifest is received.
- It applies to each upstream request separately. With several registries matching a repository, each registry that is tried gets the full timeout.
- Choose a value well above the time the upstream normally takes to answer, or images that are not stored locally fail to sync.
- A check that timed out is not recorded as successful, so the next request checks upstream again. Combine it with `manifestCheckInterval` to skip the check for recently checked tags.

### Excluding repositories from sync

The `content` rules list the repositories to sync. Beginning with v2.1.24, `exclude` lists repositories that a registry never syncs. Excluded repositories can be pushed to and pulled from zot like any repository that is not synced. Use this when the same zot is a pull-through cache and also the registry for your own images:

```json
{
  "urls": ["https://registry-1.docker.io"],
  "onDemand": true,
  "exclude": ["mycompany/**", "internal/app"]
}
```

In this example, requests for `mycompany/...` and `internal/app` are served from local storage only. A reference that is not stored locally returns `404` without contacting the upstream registry. Every other repository is still synced on demand.

- Entries are glob patterns, using the same syntax as `content` prefixes. `mycompany/**` matches `mycompany` and every repository under it.
- Patterns are matched against the local repository name, after `destination` and `stripPrefix` are applied.
- Exclusions win over `content` rules: a repository that matches both is not synced.
- Exclusions apply to periodic and on-demand sync, including `stream` and `onDemandInBackground`.
- Exclusions apply only to the registry entry on which they are set. With several registries, set them on each registry from which a repository must not be synced.
- Patterns that are not valid are rejected when the configuration is loaded.

## Configuring mirroring modes

Two mirroring modes were described in this document:
- periodic - the registry syncs images matching specific patters from the upstream registries at a given polling interval
- on demand - the registry reaches out to the upstream registries when the image is requested by the user

These two modes can be configured, separately or together, using specific settings. See the table below for details:

| `onDemand` | `pollInterval` | `content` | Result |
| ---------- | -------------- | --------- | ------ |
| false      | omitted        | omitted            | sync is disabled |
| false      |  >0            | omitted            | sync is disabled |
| false      | omitted        | at least 1 entry   | sync is disabled |
| false      |  >0            | at least 1 entry   | sync is enabled in periodic mode for the images matching the content patterns |
| true       | omitted        | omitted            | sync is enabled in on demand mode for any image |
| true       |  >0            | omitted            | sync is enabled in on demand mode for any image |
| true       | omitted        | at least 1 entry   | sync is enabled in on demand mode for the images matching the content patterns |
| true       |  >0            | at least 1 entry   | sync is enabled in both periodic and on demand modes for the images matching the content patterns |

## Configuration examples for mirroring

### Example: Multiple repositories with polled mirroring

The following is an example of sync configuration for mirroring multiple repositories with polled mirroring. If the upstream can return Docker schema 2 content, the complete configuration file must also include `http.compat: ["docker2s2"]` (see [When to enable compat](#when-to-enable-compat)).

```json
"sync": {
  "enable": true,
  "credentialsFile": "./examples/sync-auth-filepath.json",
  "registries": [
    {
      "urls": [
        "https://registry1:5000"
      ],
      "onDemand": false,
      "pollInterval": "6h",
      "tlsVerify": true,
      "certDir": "/home/user/certs",
      "maxRetries": 3,
      "retryDelay": "5m",
      "onlySigned": true,
      "content": [
        {
          "prefix": "/repo1/repo",
          "tags": {
            "regex": "4.*",
            "semver": true,
            "tags": {
              "excludeRegex": ".*-(amd64|arm64)$"
            }
          }
        },
        {
          "prefix": "/repo2/repo",
          "destination": "/repo2",
          "stripPrefix": true
        },
        {
          "prefix": "/repo3/repo"
        }
      ]
    }
  ]
}
```

The configuration in this example will result in the following behavior:

- Only signed images (notation and cosign) are synchronized.
- The sync communication is secured using certificates in `certDir`.
- This registry synchronizes with upstream registry every 6 hours.
- Upstream digests are preserved. Enable `http.compat: ["docker2s2"]` in the full configuration file when the upstream can return Docker schema 2 content.
- On-demand mirroring is disabled.
- Based on the content filtering options, this registry synchronizes these images:
    - From /repo1/repo, images with tags that begin with "4." and are semver compliant but excluding some tag patterns <br/>Files are stored locally in /repo1/repo on localhost.
    - From /repo2/repo, images with all tags. <br/>Because `stripPrefix` is enabled, files are stored locally in /repo2. For example, docker://upstream/repo2/repo:v1 is stored as docker://local/repo2:v1.
    - From /repo3/repo, images with all tags. <br/>Files are stored locally in /repo3/repo.

### Example: Multiple registries with on-demand mirroring

The following is an example of sync configuration for mirroring multiple registries with on-demand mirroring.

```json
{
  "distSpecVersion": "1.0.1",
  "storage": {
    "rootDirectory": "/tmp/zot",
    "gc": true
  },
  "http": {
    "address": "0.0.0.0",
    "port": "8080"
  },
  "log": {
    "level": "debug"
  },
  "extensions": {
    "sync": {
      "enable": true,
      "registries": [
        {
          "urls": ["https://k8s.gcr.io"],
          "content": [
            {
              "prefix": "**",
              "destination": "/k8s-images"
            }
          ],
          "onDemand": true,
          "tlsVerify": true,
          "syncTimeout": "10m"
        },
        {
          "urls": [
              "https://index.docker.io"
          ],
          "content": [
            {
              "prefix": "**",
              "destination": "/docker-images"
            }
          ],
          "onDemand": true,
          "tlsVerify": true
        }
      ]
    }
  }
}
```

With this zot configuration, the sync behavior is as follows:

1. This initial user request for content from the zot registry:<br/>
   `skopeo copy --src-tls-verify=false docker://localhost:8080/docker-images/alpine <dest>`<br/>causes zot to synchronize the content with the docker.io registry:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`docker.io/library/alpine:latest`<br/>to the zot registry:<br>&nbsp;&nbsp;&nbsp;&nbsp;`localhost:8080/docker-images/alpine:latest`<br/>before delivering the content to the requestor at `<dest>`.

2. This initial user request for content from the zot registry:<br/>
  `skopeo copy --src-tls-verify=false docker://localhost:8080/k8s-images/kube-proxy:v1.19.2 <dest>`<br/>causes zot to synchronize the content with the gcr.io registry:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`k8s.gcr.io/kube-proxy:v1.19.2` <br/>to the zot registry:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`localhost:8080/k8s-images/kube-proxy:v1.19.2`<br/>before delivering the content to the requestor at `<dest>`.

You can use this command:<br/>&nbsp;&nbsp;&nbsp;&nbsp;
`curl http://localhost:8080/v2/_catalog`<br/>to display the local repositories:

```json
  {
    "repositories":[
      "docker-images/alpine",
      "k8s-images/kube-proxy"
    ]
  }
```

### Example: Multiple registries with mixed mirroring modes

The following is an example of a zot configuration file for mirroring multiple upstream registries.

```json
{
  "distSpecVersion": "1.1.0-dev",
  "storage": {
    "rootDirectory": "/tmp/zot"
  },
  "http": {
    "address": "127.0.0.1",
    "port": "8080"
  },
  "log": {
    "level": "debug"
  },
  "extensions": {
    "sync": {
      "enable": true,
      "credentialsFile": "./examples/sync-auth-filepath.json",
      "registries": [
        {
          "urls": [
            "https://registry1:5000"
          ],
          "onDemand": false,
          "pollInterval": "6h",
          "tlsVerify": true,
          "certDir": "/home/user/certs",
          "maxRetries": 3,
          "retryDelay": "5m",
          "onlySigned": true,
          "content": [
            {
              "prefix": "/repo1/repo",
              "tags": {
                "regex": "4.*",
                "semver": true
              }
            },
            {
              "prefix": "/repo1/repo",
              "destination": "/repo",
              "stripPrefix": true
            },
            {
              "prefix": "/repo2/repo"
            }
          ]
        },
        {
          "urls": [
            "https://registry2:5000",
            "https://registry3:5000"
          ],
          "pollInterval": "12h",
          "tlsVerify": false,
          "onDemand": false,
          "content": [
            {
              "prefix": "/repo2",
              "tags": {
                "semver": true
              }
            }
          ]
        },
        {
          "urls": [
              "https://index.docker.io"
          ],
          "onDemand": true,
          "tlsVerify": true,
          "maxRetries": 6,
          "retryDelay": "5m"
        }
      ]
    }
  }
}
```

[//]: # (https://github.com/project-zot/zot/blob/main/examples/config-sync.json)


### Example: Support for subpaths in local storage

```json
{
  "distSpecVersion": "1.0.1",
  "storage": {
    "subPaths":{
      "/kube-proxy":{
        "rootDirectory": "/tmp/kube-proxy",
        "dedupe": true,
        "gc": true
       }
     },
    "rootDirectory": "/tmp/zot",
    "gc": true
  },
  "http": {
    "address": "0.0.0.0",
    "port": "8080"
  },
  "log": {
    "level": "debug"
  },
  "extensions": {
    "sync": {
      "enable": true,
      "registries": [
        {
          "urls": ["https://k8s.gcr.io"],
          "content": [
            {
              "destination": "/kube-proxy",
              "prefix": "**"
            }
          ],
          "onDemand": true,
          "tlsVerify": true,
          "maxRetries": 2,
          "retryDelay": "5m"
        }
      ]
    }
  }
}
```
With this zot configuration, the sync behavior is as follows:

- This user request for content from the zot registry:<br/>
  `skopeo copy --src-tls-verify=false docker://localhost:8080/kube-proxy/kube-proxy:v1.19.2 <dest>`<br/>causes zot to synchronize the content with this remote registry:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`k8s.gcr.io/kube-proxy:v1.19.2`<br/>to the zot registry:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`localhost:8080/kube-proxy/kube-proxy:v1.19.2`<br/>before delivering the content to the requestor at `<dest>`.

You can use this command:<br/>&nbsp;&nbsp;&nbsp;&nbsp;
`curl http://localhost:8080/v2/_catalog`<br/>to display the local repositories:

```json
  {
    "repositories":[
      "docker-images/alpine",
      "k8s-images/kube-proxy",
      "kube-proxy/kube-proxy"
    ]
  }
```

In zot storage, the requested content is located here:<br/>&nbsp;&nbsp;&nbsp;&nbsp;`/tmp/zot/kube-proxy/kube-proxy/kube-proxy/`<br/>This subpath is created from the following path components:

- `/tmp/zot` is the `rootDirectory` of the zot registry
- `kube-proxy` is the `rootDirectory` of the storage subpath
- `kube-proxy` is the sync `destination` parameter
- `kube-proxy` is the repository name

### Example: Support for AWS ECR

This is an example configuration demonstrating how to use the sync extension with Amazon ECR (Elastic Container Registry) credential helper. The configuration enables zot to synchronize container images from an ECR registry.

```json
"extensions": {
        "sync": {
            "credentialsFile": "",
            "DownloadDir": "/tmp/zot",
            "registries": [
                {
                    "urls": [
                        "https://ACCOUNTID.dkr.ecr.REGION.amazonaws.com"
                    ],
                    "onDemand": true,
                    "maxRetries": 5,
                    "retryDelay": "2m",
                    "credentialHelper": "ecr"
                }
            ]
        }
    }
```

### Example: Google registry authentication

Use the `gcp` credential helper to obtain a read-only access token from [Google Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials). It supports GCE/GKE metadata credentials, `GOOGLE_APPLICATION_CREDENTIALS`, workload identity federation external-account files, and gcloud user credentials. The principal still needs permission to read the upstream repository, such as `roles/artifactregistry.reader`.

```json
"extensions": {
  "sync": {
    "registries": [{
      "urls": ["https://REGION-docker.pkg.dev"],
      "onDemand": true,
      "credentialHelper": "gcp"
    }]
  }
}
```

The helper also works with Google Container Registry hostnames that accept Google access tokens. It requests the `cloud-platform.read-only` scope and refreshes the short-lived token through the configured ADC token source.

### Example: OAuth2 credential helper

The `oauth2` helper exchanges an assertion for a short-lived registry access token and refreshes it before expiry. Configure exactly one assertion source: `assertionFile` for an externally issued token that can rotate on disk, or `signingFile` for a JSON configuration that lets zot mint a fresh single-use JWT for each exchange.

This RFC 8693 example exchanges a rotating workload identity token with a security token service:

```json
"extensions": {
  "sync": {
    "registries": [{
      "urls": ["https://registry.example.com"],
      "onDemand": true,
      "credentialHelper": "oauth2",
      "oauth2CredentialHelper": {
        "tokenURL": "https://sts.example.com/v1/token",
        "assertionFile": "/run/secrets/subject-token",
        "grantType": "urn:ietf:params:oauth:grant-type:token-exchange",
        "audience": "//sts.example.com/pools/example/providers/workload",
        "subjectTokenType": "urn:ietf:params:oauth:token-type:jwt",
        "requestedTokenType": "urn:ietf:params:oauth:token-type:access_token",
        "username": "oauth2accesstoken"
      }
    }]
  }
}
```

The `oauth2CredentialHelper` attributes are:

| Attribute | Description |
|-----------|-------------|
| `tokenURL` | Required OAuth2 token endpoint. |
| `assertionFile` | Path to a pre-signed assertion. Required unless `signingFile` is set and mutually exclusive with it. The file is re-read on every refresh. |
| `signingFile` | Path to a JSON signing configuration used to mint assertions. Required unless `assertionFile` is set and mutually exclusive with it. |
| `grantType` | Grant type. Defaults to `client_credentials`; also supports `urn:ietf:params:oauth:grant-type:jwt-bearer` and `urn:ietf:params:oauth:grant-type:token-exchange`. |
| `clientID` | Optional OAuth2 client identifier. |
| `clientSecretFile` | Optional file containing the OAuth2 client secret. |
| `scopes` | Optional list of OAuth2 scopes, sent as a space-separated `scope` value. |
| `username` | Registry username paired with the access token. Defaults to `<token>`. |
| `audience` | Required for RFC 8693 token exchange and rejected for other grant types. |
| `subjectTokenType` | RFC 8693 subject token type URI. Defaults to `urn:ietf:params:oauth:token-type:jwt`. |
| `requestedTokenType` | RFC 8693 requested token type URI. Defaults to `urn:ietf:params:oauth:token-type:access_token`. |

A `signingFile` contains `privateKeyFile` and `algorithm`, plus optional `keyId`, `issuer`, `subject`, and `audience` values. The issuer and subject default to `clientID`; the audience defaults to `tokenURL`.
