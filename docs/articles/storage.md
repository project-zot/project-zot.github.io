# Storage Planning with zot

> :point_right: zot supports the following features to provide OCI standards-based, vendor-agnostic image storage:
>
> -   Local and remote file storage
> -   Inline deduplication and garbage collection
> -   Data scrubbing in background

## Storage model

Data handling in zot revolves around two main principles: that data and APIs on the wire conform to the OCI Distribution Specification and that data on the disk conforms to the OCI Image Layout Specification. As a result, any client that is compliant with the Distribution Specification can read from or write to a zot registry. Furthermore, the actual storage is simply an OCI Image Layout. With only these two specification documents in hand, the entire data flow inside can be easily understood.

> :pencil2:
> zot does not implement, support, or require any vendor-specific protocols, including that of Docker.

### Hosting an OCI image layout

Because zot supports the OCI image layout, it can readily host and serve any directories holding a valid OCI image layout even when those directories have been created elsewhere. This property of zot is suitable for use cases in which container images are independently built, stored, and transferred, but later need to be served over the network.

## Storage features

Exposing flexibility in storage capabilities is a key tenet for catering to the requirements of varied environments ranging from cloud to on-premises to IoT.

#### Commit

Most modern filesystems buffer and flush RAM data to disk after a delay. The purpose of this function is to improve performance at the cost of higher disk memory usage. In embedded devices such as Raspberry Pi, for example, where RAM may be very limited and at a premium, it is desirable to flush data to disk more frequently. The zot storage configuration exposes an option called `commit` which, when enabled, causes data writes to be committed to disk immediately. This option is disabled by default.

Beginning with v2.1.23, committed local-file renames also sync the containing directory so the renamed entry, not just its contents, is durable across a crash.

#### Deduplication

Deduplication is a storage space saving feature wherein only a single copy of specific content is maintained on disk while many different image manifests may hold references to that same content. The deduplication option (`dedupe`) is also available for supported cloud storage backends.

Upon startup, zot enforces the `dedupe` status on the existing storage. If the `dedupe` status upon startup is `true`, zot deduplicates all blobs found in storage, both local and remote.  If the status upon startup is `false`, zot restores cloud storage blobs to their original state. There is no need for zot to restore local filesystem storage if hard links are used.

#### Garbage collection

After an image is deleted by deleting an image manifest, the corresponding blobs can be purged to free up space. However, since Distribution Specification APIs are not transactional between blob and manifest lifecycle, care must be taken so as not to put the storage in an inconsistent state. Garbage collection in zot is an inline feature meaning that it is **not** necessary to take the registry offline. See <a href="#config-gc"><i>Configuring garbage collection</i></a> for details.

#### Scrub

The `scrub` function, available as an *extension*, makes it possible to ascertain data validity by computing hashes on blobs periodically and continuously so that any bit rot is caught and reported early.

### Storage failure handling

Beginning with zot v2.1.22, local, S3, GCS, and Azure storage drivers distinguish these outcomes:

- Missing content, which registry APIs report with the appropriate `404` response
- A transient backend failure, which registry APIs report as `503 Service Unavailable`
- A permanent backend failure, which registry APIs report as `500 Internal Server Error`

Clients should retry a `503` response rather than treating it as confirmation that an image was deleted. Check the zot and storage-backend logs before retrying a `500` response, because it can indicate a persistent configuration, permission, or data error.

Background storage operations also fail closed. If garbage collection, deduplication, scrub, or a storage walk cannot obtain a complete listing or confirm whether content exists, the affected operation stops instead of treating the unknown result as missing content. Scheduled operations can retry on their next cycle after the backend recovers. This prevents manifest pruning and dedupe-origin repair from acting on a partial view of storage.

## Repository quotas

Beginning with v2.1.23, `storage.maxRepoBytes` limits the logical size of each repository:

```json
{
  "storage": {
    "rootDirectory": "/var/lib/zot",
    "maxRepoBytes": 10737418240
  }
}
```

This example sets a 10 GiB limit per repository, not a 10 GiB limit for the entire registry.

- Accounting counts unique manifest, index, config, and layer digests reachable from tagged references. Repeated references to the same digest count once within that repository; sharing physical content across repositories does not merge their quota usage.
- This is logical accounting, not measured disk usage. Config and layer sizes come from manifest descriptors, including foreign or non-distributable layers that are not stored locally. Untagged content does not contribute to the tag-rooted size.
- Beginning with v2.1.24, signatures and referrers (SBOMs, attestations, and other artifacts) attached to tagged images also count, because garbage collection keeps them as long as their subject. A signature or referrer whose subject is not tagged is not counted until the subject is tagged; the push of the subject is then checked against both.
- The check runs on manifest push. A push that would increase usage beyond the limit returns `413` with a `DENIED` error whose detail contains `current`, `projected`, and `limit` as byte-count strings.
- Beginning with v2.1.24, the check also runs on blob upload when the request declares the blob's total size through `Content-Length` or `Content-Range`, so an oversized new blob is rejected before it is stored. Uploads that do not declare a size, such as cross-repository mounts, are checked at manifest push. Already-uploaded blobs can still occupy disk until garbage collection removes them.
- Beginning with v2.1.24, a manifest that declares a size different from the actual size of a stored blob is rejected, so a manifest cannot understate the size of the content it references.
- If an existing repository exceeds a newly lowered limit, pushes that do not increase its logical size remain allowed. Reducing logical usage does not immediately reclaim physical storage.
- Zero or omission disables the quota. A matching `storage.subPaths` entry uses its own `maxRepoBytes` value, including zero; it does not inherit the top-level limit. Changes take effect after restart.
- If byte-quota accounting is unavailable, the manifest push returns `503`; invalid stored size metadata returns `500`. Check the logs and resolve the metadata or backend problem before retrying.

Quota enforcement uses MetaDB, which zot initializes when quotas are enabled; the search extension need not be enabled. For multiple zot instances sharing metadata, use single-writer cluster routing for repository writes. Independent writers are not atomically coordinated by this quota implementation.

The separate `storage.maxRepos` setting limits the number of repositories. Reaching that limit also rejects a manifest push that would create a new repository with `413`; it does not prevent updates to an existing repository. Beginning with v2.1.24, the blob upload that starts a new repository, including a cross-repository mount, is also rejected at the limit. A repository counts toward the limit once a manifest has been pushed to it. Below the limit, a repository that has received blobs but no manifest is not counted, and garbage collection removes it once its blobs pass the GC delay.

## Storage backends

The following types of storage backends are supported.

### Local filesystem

zot can store and serve files from one or more local directories. A minimum of one root directory is required for local hosting, but additional hosted directories can be added. When accessed by HTTP APIs, all directories can appear as a single data store.

> :pencil2:
> Remote filesystems that are mounted and accessible locally such as `NFS` or `fuse` are treated as local filesystems.


### Remote filesystem

zot can also store data remotely in the cloud, using the storage APIs of the cloud service. Currently, zot supports AWS S3, Google Cloud Storage (GCS), and Azure Blob Storage. S3 storage is not supported on Windows; see [Configuring remote storage with s3](#config-s3) for details. For GCS, see [Configuring remote storage with GCS](#config-gcs). For Azure, see [Configuring remote storage with Azure Blob Storage](#config-azure).

#### Example: configuration for remote (s3) storage

<details>
  <summary markdown="span">Click here to view a sample zot configuration for remote storage.</summary>

```json

{
    "distSpecVersion": "1.0.1-dev",
    "storage": {
        "rootDirectory": "/tmp/zot",
        "dedupe": true,
        "storageDriver": {
            "name": "s3",
            "rootdirectory": "/zot",
            "region": "us-east-2",
            "bucket": "zot-storage",
            "secure": true,
            "skipverify": false
        },
        "cacheDriver": {
            "name": "dynamodb",
            "endpoint": "http://localhost:4566",
            "region": "us-east-2",
            "tableName": "MainTable"
        },
    },
    "http": {
        "address": "127.0.0.1",
        "port": "8080"
    },
    "log": {
        "level": "debug"
    }
}

```
</details>


## Configuring zot storage

Filesystem storage is configured with the `storage` attribute in the zot configuration file, as shown in the following example.

``` json
    "storage":{
        "rootDirectory":"/tmp/zot",
        "commit": true,
        "dedupe": true,
        "hydrateBlobOnRead": false,
        "gc": true,
        "gcDelay": "1h",
        "gcInterval": "24h"
    }
```

### Configurable attributes

The following table lists the attributes of the `storage` configuration.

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
<tr>
<td style="text-align: left;"><p><code>maxRepoBytes</code></p></td>
<td style="text-align: left;"><p>(Optional, v2.1.23+) Maximum logical bytes per repository. Zero or omission disables the quota. Available at the top level and in individual <code>subPaths</code> entries; changes require a restart. See <a href="#repository-quotas">Repository quotas</a>.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>rootDirectory</code></p></td>
<td style="text-align: left;"><p>Location of the images stored in the
server file system.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>commit</code></p></td>
<td style="text-align: left;"><p>For faster performance, data written by
zot is retained in memory before being periodically committed
to disk by the operating system. To eliminate this retention time and
cause data to be written to disk immediately, set to <code>true</code>.
This prevents data loss but reduces performance.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>dedupe</code></p></td>
<td style="text-align: left;"><p>If the server filesystem supports hard
links, you can optimize storage space by enabling inline deduplication
of layers and blobs that are shared among multiple container images.
Deduplication is enabled by default. Set to <code>false</code> to
disable deduplication.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>hydrateBlobOnRead</code></p></td>
<td style="text-align: left;"><p>(Optional) When deduplication is enabled, set to <code>true</code> to materialize a repository-local hard link when a blob read finds the digest only in the global dedupe cache. The default is <code>false</code>, so blob <code>HEAD</code> and <code>GET</code> requests return <code>404</code> unless the blob already exists in the requested repository. Available for the top-level storage configuration and individual subpaths.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>gc</code></p></td>
<td style="text-align: left;"><p>When an image is deleted, either by tag
or by digest, orphaned blobs can lead to wasted storage. Garbage
collection (gc) is enabled by default to reclaim this space. Set to
<code>false</code> to disable garbage collection.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>gcDelay</code></p></td>
<td style="text-align: left;"><p>(Optional) If garbage collection is
enabled, causes it to run once after the specified delay time. The
default is 1 hour. Requires the <code>gc</code> attribute to be
<code>true</code>.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>gcInterval</code></p></td>
<td style="text-align: left;"><p>(Optional) If garbage collection is
enabled, causes periodic collection at the specified interval. Must be
set based on use cases and user workloads. If no value is specified,
there is no periodic collection. Requires the <code>gc</code> attribute
to be <code>true</code>.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>gcTimeWindow</code></p></td>
<td style="text-align: left;"><p>(Optional) Restricts when periodic GC
sweeps may start to a daily UTC <code>HH:MM-HH:MM</code> window (start
inclusive, end exclusive; may cross midnight). Applies only when
periodic GC is enabled (<code>gcInterval</code> greater than zero).
Once a sweep starts inside the window, it runs to completion even if the
window ends. Changes require a zot restart. Available for the top-level
storage configuration and individual subpaths.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>subpaths</code></p></td>
<td style="text-align: left;"><p>You can store and serve images from
multiple filesystems, each with their own repository paths and settings.
The following example shows three subpaths.</p>
<div class="sourceCode" id="cb1"><pre
class="sourceCode json"><code class="sourceCode json"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true" tabindex="-1"></a><span class="er">&quot;storage&quot;:</span><span class="fu">{</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true" tabindex="-1"></a>  <span class="dt">&quot;subPaths&quot;</span><span class="fu">:</span> <span class="fu">{</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true" tabindex="-1"></a>    <span class="dt">&quot;/a&quot;</span><span class="fu">:</span> <span class="fu">{</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;rootDirectory&quot;</span><span class="fu">:</span> <span class="st">&quot;/tmp/zot1&quot;</span><span class="fu">,</span></span>
<span id="cb1-5"><a href="#cb1-5" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;dedupe&quot;</span><span class="fu">:</span> <span class="kw">true</span><span class="fu">,</span></span>
<span id="cb1-6"><a href="#cb1-6" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;gc&quot;</span><span class="fu">:</span> <span class="kw">true</span></span>
<span id="cb1-7"><a href="#cb1-7" aria-hidden="true" tabindex="-1"></a>    <span class="fu">},</span></span>
<span id="cb1-8"><a href="#cb1-8" aria-hidden="true" tabindex="-1"></a>    <span class="dt">&quot;/b&quot;</span><span class="fu">:</span> <span class="fu">{</span></span>
<span id="cb1-9"><a href="#cb1-9" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;rootDirectory&quot;</span><span class="fu">:</span> <span class="st">&quot;/tmp/zot2&quot;</span><span class="fu">,</span></span>
<span id="cb1-10"><a href="#cb1-10" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;dedupe&quot;</span><span class="fu">:</span> <span class="kw">true</span></span>
<span id="cb1-11"><a href="#cb1-11" aria-hidden="true" tabindex="-1"></a>    <span class="fu">},</span></span>
<span id="cb1-12"><a href="#cb1-12" aria-hidden="true" tabindex="-1"></a>    <span class="dt">&quot;/c&quot;</span><span class="fu">:</span> <span class="fu">{</span></span>
<span id="cb1-13"><a href="#cb1-13" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;rootDirectory&quot;</span><span class="fu">:</span> <span class="st">&quot;/tmp/zot3&quot;</span><span class="fu">,</span></span>
<span id="cb1-14"><a href="#cb1-14" aria-hidden="true" tabindex="-1"></a>      <span class="dt">&quot;dedupe&quot;</span><span class="fu">:</span> <span class="kw">false</span></span>
<span id="cb1-15"><a href="#cb1-15" aria-hidden="true" tabindex="-1"></a>    <span class="fu">}</span></span>
<span id="cb1-16"><a href="#cb1-16" aria-hidden="true" tabindex="-1"></a>  <span class="fu">}</span></span>
<span id="cb1-17"><a href="#cb1-17" aria-hidden="true" tabindex="-1"></a><span class="fu">}</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>storageDriver</code></p></td>
<td style="text-align: left;"><p>(Remote storage only) Contains settings for a remote storage service. See <a href="#config-s3"><i>Configuring remote storage with s3</i></a>, <a href="#config-gcs"><i>Configuring remote storage with GCS</i></a>, and <a href="#config-azure"><i>Configuring remote storage with Azure Blob Storage</i></a> for details.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>fastRestart</code></p></td>
<td style="text-align: left;"><p>(Optional) When set to <code>true</code>, zot can skip the startup storage walk if an internal fast-restart stamp matches the running binary identity and storage configuration. This can significantly reduce restart times for large registries. Trade-off: out-of-band storage changes made while zot is down will not be discovered at startup when the walk is skipped. The default is <code>false</code>.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p><code>redirectBlobURL</code></p></td>
<td style="text-align: left;"><p>(Optional, remote storage) When set to <code>true</code>, blob pull requests can be redirected (HTTP 307) to signed backend URLs from the configured storage driver, reducing proxy traffic through zot. If URL generation is unavailable or invalid, zot falls back to normal proxying. Can be configured globally and per-subpath.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"><p><code>cacheDriver</code></p></td>
<td style="text-align: left;"><p>Specifies which database is used to store duplicate blobs when deduplication is enabled. See <a href="#config-cache"><i>Cache drivers</i></a> for details.</p></td>
</tr>
</tbody>
</table>

### Hydrating deduplicated blobs on read

Beginning with zot v2.1.21, blob reads are repository-local by default. Even when the same digest exists in another repository and is present in the dedupe cache, a `HEAD` or `GET` request returns `404` until the blob is mounted or uploaded into the requested repository. This behavior preserves repository boundaries and avoids mutating storage during a read.

Set `hydrateBlobOnRead` to `true` to retain the earlier behavior, in which a successful read creates a repository-local hard link from the dedupe cache. This setting affects full and ranged blob reads. Prefer explicit cross-repository blob mounts for new integrations.


<a name="config-gc"></a>

### Configuring garbage collection

The zot configuration model allows for enabling and disabling garbage collection (`gc`), specifying a periodic interval (`gcInterval`), and restricting periodic collection to a daily UTC window (`gcTimeWindow`).

| `gc`      | `gcInterval` | Result  |
| --------- | ------------ | ------ |
| false     | n/a          | GC disabled |
| omitted   | n/a          | GC enabled with 1 hour interval (default) |
| true      | omitted      | GC enabled with 1 hour interval |
| true      |  0           | GC runs only once |
| true      |  >0          | GC enabled with specified interval |

Optional `gcTimeWindow` further restricts when those periodic sweeps may *start*. It has no effect when GC is disabled or when `gcInterval` is `0`.

The configuration model also allows the configuration of a tunable delay (`gcDelay`), which can be set depending on client network speeds and the size of blobs. The `gcDelay` attribute causes collection to run once after the specified delay time.  This attribute has a default value of one hour (`1h`).

Set `gcTimeWindow` to an `HH:MM-HH:MM` UTC range to start periodic GC sweeps only during off-peak hours. The start is inclusive and the end is exclusive. Windows can cross midnight, for example `22:00-06:00`. Once a sweep starts inside the window, it runs to completion even if the window ends. The setting is available for both the top-level storage configuration and individual subpaths.

```json
"storage": {
    "rootDirectory": "/var/lib/zot",
    "gc": true,
    "gcInterval": "1h",
    "gcTimeWindow": "01:00-08:00"
}
```

Changes to `gcTimeWindow` require a zot restart because already-running periodic GC tasks retain the value with which they were started.

By default, if `retention` is not configured, garbage collection deletes all untagged manifests which are not referenced by indexes or artifacts after the `gcDelay` passes.
This delay can be overwritten using a separate setting if `retention` is configured, for more details see the retention configuration article.

If repository metadata is absent, garbage collection skips retention decisions that require that metadata but still rewrites the repository index and removes eligible blobs. A storage listing or existence-check failure aborts the affected collection pass; it is not treated as an empty repository.

In a [scale-out cluster](scaleout.md), beginning with v2.1.24, each member's garbage collection sweep collects only the repositories that hash to it, so members sharing storage no longer collect the same repository at the same time.

### Running garbage collection on demand

Beginning with v2.1.24, admins can start garbage collection of a store, or of a single repository, before the next periodic run is due. The run uses the store's own GC settings, such as `gcDelay` and retention policies. GC must be enabled for the store, and the `search` extension must be enabled, because the endpoint is part of the `mgmt` API.

```bash
# Collect one repository in the default store
curl -u admin:password -X POST "http://localhost:8080/v2/_zot/ext/mgmt/gc?store=/&repo=alpine"

# Poll its status
curl -u admin:password "http://localhost:8080/v2/_zot/ext/mgmt/gc?store=/&repo=alpine"
```

- `store` is `/` for the default store, otherwise a `subPaths` key.
- With `repo`, only that repository is collected, immediately. Use this after deleting images from known repositories.
- Without `repo`, the whole store is swept with the same pacing as a periodic sweep, with a random delay of up to 30 seconds between repositories. A requested sweep can start outside `gcTimeWindow`.
- A request for a store or repository that is already being collected returns `409`. Retry after the run finishes.
- The status reports `running` until the run finishes, then `startedAt`, `finishedAt`, and `error` if listing or collecting failed. Repository status is kept in memory until zot restarts or reloads its configuration.

Only users matching `accessControl.adminPolicy`, including its conditions, can use this endpoint. With authentication but without `accessControl`, no user is an admin. Without authentication, anyone can request GC. See the [API reference](../developer-guide/api-reference.md#v2_zotextmgmtgc).

<a name="config-s3"></a>

## Configuring remote storage with s3

To configure an Amazon Simple Storage Service (s3) bucket for zot, use the `storageDriver` attribute in the zot configuration file, as shown in the following example:

``` json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "storageDriver": {
            "name": "s3",
            "region": "us-east-2",
            "bucket": "zot-storage",
            "secure": true,
            "skipverify": false,
            "accesskey": "<YOUR_ACCESS_KEY_ID>",
            "secretkey": "<YOUR_SECRET_ACCESS_KEY>"
        }
    }
```

The following table lists the attributes of `storageDriver` when configuring s3 for remote storage:

| Attribute                   | Required | Description                                                                                                                        |
|-----------------------------|----------|------------------------------------------------------------------------------------------------------------------------------------|
| name                        | yes      | Name of storage driver. Use `s3` for Amazon S3 and S3-compatible object storage.                                                    |
| accesskey                   | no       | Your AWS Access Key. If you use IAM roles, omit to fetch temporary credentials from IAM.                                           |
| secretkey                   | no       | Your AWS Secret Key. If you use IAM roles, omit to fetch temporary credentials from IAM.                                           |
| region                      | yes      | The AWS region in which your bucket exists.                                                                                        |
| regionendpoint              | no       | Endpoint for S3 compatible storage services (Minio, etc).                                                                          |
| forcepathstyle              | no       | To enable path-style addressing when the value is set to true. The default is true.                                                |
| bucket                      | yes      | The bucket name in which you want to store the registry’s data.                                                                    |
| encrypt                     | no       | Specifies whether the registry stores the image in encrypted format or not. A boolean value. The default is false.                 |
| keyid                       | no       | Optional KMS key ID to use for encryption (encrypt must be true, or this parameter is ignored). The default is none.               |
| secure                      | no       | Indicates whether to use HTTPS instead of HTTP. A boolean value. The default is true.                                              |
| skipverify                  | no       | Skips TLS verification when the value is set to true. The default is false.                                                        |
| v4auth                      | no       | Indicates whether the registry uses Version 4 of AWS’s authentication. The default is true.                                        |
| chunksize                   | no       | The S3 API requires multipart upload chunks to be at least 5MB. This value should be a number that is larger than 5 * 1024 * 1024. |
| multipartcopychunksize      | no       | Default chunk size for all but the last S3 Multipart Upload part when copying stored objects.                                      |
| multipartcopymaxconcurrency | no       | Max number of concurrent S3 Multipart Upload operations when copying stored objects.                                               |
| multipartcopythresholdsize  | no       | Default object size above which S3 Multipart Upload will be used when copying stored objects.                                      |
| rootdirectory               | no       | This is a prefix that is applied to all S3 keys to allow you to segment data in your bucket if necessary.                          |
| storageclass                | no       | The S3 storage class applied to each registry file. The default is STANDARD.                                                       |
| useragent                   | no       | The User-Agent header value for S3 API operations.                                                                                 |
| usedualstack                | no       | Use AWS dual-stack API endpoints.                                                                                                  |
| accelerate                  | no       | Enable S3 Transfer Acceleration.                                                                                                   |
| objectacl                   | no       | The S3 Canned ACL for objects. The default value is “private”.                                                                     |
| loglevel                    | no       | The log level for the S3 client. The default value is off.                                                                         |

For more information, see the [s3 storage driver docs](https://distribution.github.io/distribution/storage-drivers/s3/).

> :warning:
> **S3 storage and Windows:** The S3 storage driver is implemented by the [distribution](https://github.com/distribution/distribution) project, which does not support Windows. On Windows, the driver receives paths that use the backslash (`\`) separator instead of the forward slash (`/`) expected by S3, which can cause zot to hang at startup ("parsing storage and initializing"), exhaust memory, and consume high CPU. **Do not use the S3 storage driver when running zot on Windows.** Use local filesystem storage or run zot on Linux or MacOS when S3 storage is required.

### s3 Credentials

In the s3 configuration file example, the s3 credentials were configured with the attributes `accesskey` and `secretkey.` As an alternative, you can omit these attributes from the configuration file and you can configure them using environment variables or a credential file.

-   Environment variables

    zot looks for credentials in the following environment
    variables:

        AWS_ACCESS_KEY_ID
        AWS_SECRET_ACCESS_KEY
        AWS_SESSION_TOKEN (optional)

-   Credential file

    A credential file is a plaintext file that contains your access
    keys, as shown in the following example.

        [default]
        aws_access_key_id = <YOUR_DEFAULT_ACCESS_KEY_ID>
        aws_secret_access_key = <YOUR_DEFAULT_SECRET_ACCESS_KEY>

        [test-account]
        aws_access_key_id = <YOUR_TEST_ACCESS_KEY_ID>
        aws_secret_access_key = <YOUR_TEST_SECRET_ACCESS_KEY>

        [prod-account]
        ; work profile
        aws_access_key_id = <YOUR_PROD_ACCESS_KEY_ID>
        aws_secret_access_key = <YOUR_PROD_SECRET_ACCESS_KEY>

    The `[default]` heading defines credentials for the default profile,
    which zot will use unless you configure it to use another
    profile. You can specify a profile using the `AWS_PROFILE`
    environment variable as in this example:

        AWS_PROFILE=test-account

    The credential file must be named `credentials.` The file must be
    located in the `.aws/` subdirectory in the home directory of the same
    server that is running your zot application.

For more details about specifying s3 credentials, see the [AWS documentation](https://docs.aws.amazon.com/sdk-for-go/v1/developer-guide/configuring-sdk.html#specifying-credentials).

### S3 permissions scopes

The following AWS policy is required by zot for push and pull.

> :pencil2: Replace S3_BUCKET_NAME with the name of your s3 bucket.

```json
[AWS CONFIGURATION]
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:ListBucketMultipartUploads"
      ],
      "Resource": "arn:aws:s3:::<S3_BUCKET_NAME>"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListMultipartUploadParts",
        "s3:AbortMultipartUpload"
      ],
      "Resource": "arn:aws:s3:::<S3_BUCKET_NAME>/*"
    }
  ]
}
```

For more details about configuring AWS policies, see the [AWS documentation](https://docs.aws.amazon.com/index.html).

<a name="config-gcs"></a>

## Configuring remote storage with GCS

To configure a Google Cloud Storage bucket for zot, use the `storageDriver` attribute in the zot configuration file, as shown in the following example:

``` json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "storageDriver": {
            "name": "gcs",
            "bucket": "zot-storage",
            "rootdirectory": "/zot",
            "keyfile": "/path/to/gcs-credentials.json"
        }
    }
```

The following table lists the main attributes of `storageDriver` when configuring GCS for remote storage:

| Attribute     | Required | Description                                                                                                                                                                   |
|---------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name          | yes      | Name of storage driver. Use `gcs` for Google Cloud Storage.                                                                                                                   |
| bucket        | yes      | The GCS bucket name in which you want to store the registry's data.                                                                                                           |
| rootdirectory | no       | The GCS bucket root directory which zot uses to write files to. defaults to "/zot", if not given. ("/" is overridden with default as this is technically not valid as of now) |
| keyfile       | no       | Path to a JSON key file for GCS authentication. Omit when using Application Default Credentials (for example, workload identity or `GOOGLE_APPLICATION_CREDENTIALS`).         |

For more details, see the [distribution GCS storage driver documentation](https://distribution.github.io/distribution/storage-drivers/gcs/).

<a name="config-azure"></a>

## Configuring remote storage with Azure Blob Storage

To configure Azure Blob Storage for zot, use the `storageDriver` attribute in the zot configuration file, as shown in the following example:

``` json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "storageDriver": {
            "name": "azure",
            "accountname": "myaccount",
            "container": "zot-storage",
            "rootdirectory": "/zot",
            "credentials": {
                "type": "default_credentials"
            }
        }
    }
```

The following table lists the main attributes of `storageDriver` when configuring Azure Blob Storage:

| Attribute | Required | Description |
|-----------|----------|-------------|
| `name` | yes | Name of storage driver. Use `azure` for Azure Blob Storage. |
| `accountname` | yes | Azure storage account name. |
| `container` | yes | Azure Blob container name used for registry data. |
| `rootdirectory` | no | Optional prefix applied to blob keys. If not provided, zot defaults to `/zot` semantics similar to other remote drivers. |
| `credentials.type` | yes | Authentication method. Supported values: `shared_key`, `client_secret`, `default_credentials`. |

For `credentials.type`:

- `shared_key` uses account key-based authentication.
- `client_secret` uses a service principal.
- `default_credentials` uses Azure default credential resolution (for example, managed identity or Azure Workload Identity).

> :pencil2:
> Azure Blob Storage support is based on the distribution v3 storage driver and follows the same remote-storage behavior model as S3 and GCS.

## Redirecting Blob Pulls to Backend URLs

When `storage.redirectBlobURL` is enabled for a remote backend, zot can return `307 Temporary Redirect` for blob pull requests and direct clients to backend signed URLs.

Typical use cases:

- Reduce load and egress through zot for large blob downloads
- Let cloud object storage serve blob payloads directly

Example:

```json
{
    "storage": {
        "rootDirectory": "/tmp/zot",
        "storageDriver": {
            "name": "s3",
            "region": "us-east-2",
            "bucket": "zot-storage"
        },
        "redirectBlobURL": true
    }
}
```

If the storage driver cannot generate a valid redirect URL for a request, zot automatically falls back to proxying the blob through the registry.

<a name="config-cache"></a>

## Cache drivers

A cache driver is used to store duplicate blobs when `dedupe` is enabled.  zot supports database caching using BoltDB as the cache driver for local filesystems and DynamoDB and Redis for remote filesystems.

### BoltDB

If you don't specify a cache driver, zot defaults to [BoltDB](https://dbdb.io/db/boltdb).  BoltDB is stored either in zot's root directory or in the subpath root directory.

```json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "dedupe": true
    }
```

In this example, BoltDB can be found at /tmp/zot/cache.db.

> :warning:
> Because BoltDB does not provide concurrent access for writes, multiple instances/replicas of zot are not supported with a BoltDB configuration.

### DynamoDB

To use [DynamoDB](https://aws.amazon.com/dynamodb/) as the cache driver, the following storage configuration must be present:

- `dedupe` is enabled
- `remoteCache` is enabled
- `cacheDriver` attribute is configured as in the following example:

```json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "dedupe": true,
        "remoteCache": true,
        "cacheDriver": {
            "name": "dynamodb",                  // driver name
            "endpoint": "http://localhost:4566", // aws endpoint
            "region": "us-east-2",               // aws region
            "cacheTablename": "ZotBlobTable"     // table to store deduped blobs
        }
    },
```

The AWS GO SDK loads additional configuration and credentials values from your environment variables, shared credentials, and shared configuration files.

If the search extension is enabled, additional parameters are required:

```json
        "cacheDriver": {
            "name": "dynamodb",
            "endpoint": "http://localhost:4566",
            "region": "us-east-2",
            "cacheTablename": "ZotBlobTable",
            // used by auth
            "userDataTablename": "ZotUserDataTable",
            "apiKeyTablename": "ZotApiKeyDataTable",
            // used by search extension
            "repoMetaTablename": "ZotRepoMetadataTable",
            "imageMetaTablename": "ZotImageMetaTable",
            "repoBlobsInfoTablename": "ZotRepoBlobsInfoTable",
            "versionTablename": "ZotVersion"
        }
```

#### DynamoDB permission scopes

The following AWS policy is required by zot for caching blobs.

> :pencil2: Replace DYNAMODB_TABLE with the name of your table, which should be the value of `cacheTablename` in the zot configuration.
>
> In this case, the AWS `Resource` value would be `arn:aws:dynamodb:*:*:table/ZotBlobTable`

```json
[AWS CONFIGURATION]
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:CreateTable",
        "dynamodb:DescribeTable",
        "dynamodb:DeleteTable",
        "dynamodb:Scan",
        "dynamodb:BatchGetItem",
        "dynamodb:GetItem",
        "dynamodb:UpdateItem",
        "dynamodb:DeleteItem"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/<DYNAMODB_TABLE>"
    }
  ]
}
```

Note `dynamodb:DeleteTable` is used only in running the zot tests, should not be needed in production.

For more details about configuring AWS DynamoDB, see the [AWS documentation](https://docs.aws.amazon.com/dynamodb/).

### Redis

[Redis](https://redis.io/) is an alternative to BoltDB (which cannot be shared by multiple zot instances) and DynamoDB (which requires access to AWS).

To use Redis as the cache driver, the following storage configuration must be present:

- `remoteCache` is enabled
- `cacheDriver` attribute is configured as in the following example:

```json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "remoteCache": true,
        "cacheDriver": {
            "name": "redis",
            "url": "redis://localhost:6379",
            "keyprefix": "zot"
        }
    },
```

The cache driver name `redis` selects the Redis driver implementation.

The key `keyprefix` is a string prepended to all Redis keys created by this zot instance. If no string is specified, the default value is `zot`.
If multiple zot instances share the same Redis database and storage, `keyprefix` should be the same in all their configurations.
If multiple zot instances share the same Redis database, but have different storage locations containing different images, `keyprefix` should be different in all their configurations.

The `url` string can contain query parameters for various settings, and it can be used for both Redis single instance and cluster configurations.
More details on how `url` is parsed are available at:
- https://github.com/redis/go-redis/blob/v9.7.0/options.go#L247
- https://github.com/redis/go-redis/blob/v9.7.0/osscluster.go#L144

At this time the library we import for `url` parsing does not support Redis sentry. For this reason we also support passing the parameters individually as keys in the same `cacheDriver` map.
If and only if the `url` setting is missing, the other parameters are read from `cacheDriver`.
The keys are the same as the attributes that would otherwise be included in the `url`.

In the case of a Redis Sentinel setup, you would need to add each key manually in the `cacheDriver` map and make sure to specify
a `master_name` key, see https://github.com/redis/go-redis/blob/v9.7.0/universal.go#L240

#### Redis cluster configuration

The following storage configuration is for a Redis cluster:

```json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "remoteCache": true,
        "cacheDriver": {
            "name": "redis",
            "url": "redis://user:password@host1:6379?addr=host2:6379&addr=host3:6379",
            "keyprefix": "zot"
        }
    }
```

#### Add Redis configuration parameters

The following storage configuration contains all Redis parameters:

```json
    "storage": {
        "rootDirectory": "/tmp/zot",
        "remoteCache": true,
        "cacheDriver": {
            "name": "redis",
            "keyprefix": "zot",
            "addr": ["host1:6379", "host2:6379", "host3:6379"],
            "client_name": "client",
            "db": 1,
            "protocol": 3,
            "username": "user1",
            "password": "pass1",
            "sentinel_username": "user2",
            "sentinel_password": "pass2",
            "max_retries": 3,
            "min_retry_backoff": "5s",
            "max_retry_backoff": "5s",
            "dial_timeout": "5s",
            "read_timeout": "5s",
            "write_timeout": "5s",
            "context_timeout_enabled": false,
            "pool_fifo": false,
            "pool_size": 3,
            "pool_timeout": "5s",
            "min_idle_conns": 1,
            "max_idle_conns": 3,
            "max_active_conns": 3,
            "conn_max_idle_time": "5s",
            "conn_max_lifetime": "5s",
            "max_redirects": 3,
            "read_only": false,
            "route_by_latency": false,
            "route_randomly": false,
            "master_name": "zotmeta",
            "disable_identity": false,
            "identity_suffix": "zotmeta",
            "unstable_resp3": false
        },
    }
```

> :warning: setting all of the parameters above for the same use case does not make sense, as some parameters for single instance, cluster and sentry configurations exclude one another.

## Remote storage subpaths

As in the case with local filesystem storage, you can use multiple remote storage locations using the `subpath` attribute, as in the following example.

``` json
"subPaths": {
    "/a": {
        "rootDirectory": "/zot-a",
        "storageDriver": {
            "name": "s3",
            "region": "us-east-2",
            "bucket": "zot-storage",
            "secure": true,
            "skipverify": false
        }
    },
    "/b": {
       .
       .
       .
    }
}
```

The `subPaths` feature ties together several separate storage filesystems and backends behind the same HTTP API interface. In the example above, both repository paths "/a" and "/b" are exposed to clients. Content on these two paths can be hosted completely separately by different storage services, locations, or filesystems, with no difference to the user interface and no perceptible difference to the user experience. This is useful if one wants to serve existing OCI images from different backends or if storage can be expanded only by using different backing stores.

> :bulb: zot also supports different storage drivers for each subpath.
