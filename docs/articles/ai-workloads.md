# Using zot for AI Workloads

> :point_right: AI workloads distribute very large container images, model weights, and agent tooling. This article describes how zot stores and serves this content, and how to shorten the time between scheduling a workload and starting it.

AI workloads stress a registry in three ways:

- **Large images.** Inference and training images that bundle CUDA, PyTorch, or other frameworks are often several gigabytes. Pulling them dominates the startup time of a pod or job.
- **Model weights as artifacts.** Models are increasingly packaged as OCI artifacts and versioned, signed, and promoted like images.
- **Agent supply chains.** AI agents and Model Context Protocol (MCP) servers are built as container images, recorded in a catalog, and deployed by a controller, so the registry is part of a software supply chain.

zot is a pure OCI registry, so all of this content is stored as ordinary OCI manifests, indexes, and blobs. No zot plugin or conversion is needed. The sections below describe the zot features that apply to each case.

## Starting large images faster

There are two approaches, which can be combined:

| Approach | Image format | What the cluster needs | What zot provides |
|----------|--------------|------------------------|-------------------|
| Pull-through caching with streaming | Regular OCI or Docker images, unchanged | Nothing; the default containerd snapshotter | A nearby cache that serves blobs while it is still downloading them |
| Lazy pulling | A lazy-pulling format such as Nydus or eStargz, or a SOCI index | A lazy-pulling snapshotter on every node | Byte-range blob reads and the OCI referrers API |

### Regular images with on-demand streaming

With [on-demand sync](mirroring.md), zot acts as a pull-through cache for an upstream registry. Normally, zot downloads and verifies an entire image before it serves it. For a multi-gigabyte image, the first client waits for the whole download.

With [streaming on-demand sync](mirroring.md#streaming-on-demand-sync), available beginning with v2.1.23, zot returns the manifest right away and serves each blob to clients while it downloads that blob from upstream. Several nodes that pull the same image at the same time share one upstream download. Beginning with v2.1.24, a blob that a client is waiting for is downloaded ahead of other queued blobs.

The following example configures a streaming pull-through cache for a framework image registry:

```json
{
  "storage": {
    "rootDirectory": "/var/lib/registry"
  },
  "http": {
    "address": "0.0.0.0",
    "port": "5000",
    "compat": ["docker2s2"]
  },
  "extensions": {
    "sync": {
      "enable": true,
      "registries": [{
        "urls": ["https://nvcr.io"],
        "onDemand": true,
        "stream": true,
        "maxConcurrentStreams": 32,
        "manifestCheckInterval": "1h",
        "manifestCheckTimeout": "10s",
        "content": [{"prefix": "nvidia/**"}]
      }]
    }
  }
}
```

- `stream` requires an HTTPS upstream with TLS verification enabled. Streaming stages blobs on local disk, so allow staging space for the largest images that are synced at the same time. See [Staging space](mirroring.md#staging-space).
- `manifestCheckInterval` serves a cached tag without contacting upstream for the given interval, and `manifestCheckTimeout` serves the cached manifest when upstream is slow to answer. For tags that never change, a negative `manifestCheckInterval` disables the upstream check entirely. See [Never checking stored tags upstream](mirroring.md#never-checking-stored-tags-upstream).
- Add `credentialsFile` if the upstream requires authentication.
- To fill the cache before workloads start, add periodic sync with `pollInterval` and `content` rules for the images you use.

Point the container runtime of each node at zot, for example with a containerd `hosts.toml` mirror. See [containerd mirroring from zot](containerd.md).

Several other zot features reduce the cost of serving large blobs:

- Beginning with v2.1.24, local blob downloads over plain HTTP use `sendfile`, which avoids copying blob data through zot. TLS is often terminated by a load balancer in front of zot, in which case this applies.
- With S3, GCS, or Azure storage, [`redirectBlobURL`](storage.md#redirecting-blob-pulls-to-backend-urls) redirects blob downloads to signed backend URLs, so large blobs do not pass through zot at all.
- Deduplication stores a layer once, even when many framework images or image versions share it.

### Lazy-pulling image formats

Lazy pulling starts a container before its image is downloaded. A snapshotter on the node mounts the image, then fetches only the file data that the container reads, on demand. A container often reads only a small part of a large framework image at startup, so it can start much sooner.

Lazy pulling needs support in two places:

- **On the node**, a lazy-pulling snapshotter for containerd, such as [nydus-snapshotter](https://github.com/containerd/nydus-snapshotter), [stargz-snapshotter](https://github.com/containerd/stargz-snapshotter), or [soci-snapshotter](https://github.com/awslabs/soci-snapshotter).
- **In the registry**, the snapshotter must be able to read parts of a blob with HTTP range requests, and for some formats it must find related artifacts through the OCI referrers API.

zot needs no lazy-pulling configuration. It stores these images and artifacts as ordinary OCI content and supports what the snapshotters need:

- `GET /v2/<name>/blobs/<digest>` with a `Range` header returns `206 Partial Content`. Requests for several ranges at once return a `multipart/byteranges` response. Beginning with v2.1.24, a multi-range request returns the ranges that fit within the blob instead of failing when one of them does not.
- The [OCI referrers API](../developer-guide/api-reference.md#v2namereferrersdigest) lists artifacts attached to an image.
- Layers and artifacts with any media type are accepted, including the media types of lazy-pulling formats.

#### Nydus

Nydus images are built differently from regular images. Each layer is converted to the Nydus format, which stores file data in chunks that can be fetched separately, together with metadata that lets the snapshotter mount the image before downloading it. You convert an existing image with [nydusify](https://github.com/dragonflyoss/nydus/blob/master/docs/nydusify.md) and push the result as a separate tag:

```shell
nydusify convert \
  --source zot.example.com/ml/pytorch-inference:2.5 \
  --target zot.example.com/ml/pytorch-inference:2.5-nydus
```

- zot stores the converted image like any other image. It does not inspect or convert layers.
- Nodes need nydus-snapshotter to run a Nydus image. Nodes without it cannot use the Nydus tag, so keep the original tag for them.
- Keep both tags in a [retention policy](retention.md), so that garbage collection keeps them together.
- [Signatures](verifying-signatures.md) and SBOMs apply to a specific manifest digest. Sign and scan the converted image separately from the original.

#### eStargz

eStargz layers are gzip-compressed tar archives with an index that allows lazy pulling. Clients without stargz-snapshotter pull them as ordinary layers, so an eStargz image can replace the original image instead of being kept alongside it. Build eStargz images with a client that supports the format, for example `nerdctl image convert --estargz --oci`, and push them to zot as usual.

#### SOCI

A SOCI v1 index is an artifact that is attached to an unchanged image through the referrers API. The image itself is not converted, and zot serves the index through its referrers API. SOCI index manifest v2, which current versions of soci-snapshotter use by default, instead packages the image and its index together in a conversion step, and does not use the referrers API. See the [soci-snapshotter documentation](https://github.com/awslabs/soci-snapshotter) for the version your nodes run.

> :bulb:
> Lazy pulling reads blobs at random offsets, repeatedly, while containers run. Serve lazy-pulled images from content that is already stored in zot, for example by pushing them directly or filling the cache with periodic sync, rather than from a cold pull-through cache.

## Storing models as OCI artifacts

Model weights, tokenizers, and configuration files can be stored in zot as OCI artifacts. Each file becomes a layer with its own media type, and the manifest records an `artifactType` that identifies the content. For example, with [ORAS](https://oras.land):

```shell
oras push zot.example.com/models/sentiment:v3 \
  --artifact-type application/vnd.example.model.v1 \
  model.safetensors:application/vnd.example.model.weights.v1 \
  config.json:application/json
```

Tools such as [Docker Model Runner](https://docs.docker.com/ai/model-runner/) also package models as OCI artifacts and can push them to any OCI registry, including zot.

Storing models in zot gives them the same lifecycle as images:

- **Versioning and promotion.** Tags, digests, and [sync](mirroring.md) between registries work the same way for models as for images, including mirroring models into disconnected environments.
- **Discovery.** [Search](graphql.md) reports each artifact's `artifactType` and size.
- **Provenance.** Model cards, SBOMs, evaluation results, and [signatures](verifying-signatures.md) can be attached to a model with the referrers API. See [Software provenance workflow using OCI artifacts](workflow.md).
- **Storage control.** Models are large and are often retrained. Use [repository quotas](storage.md#repository-quotas) to limit the size of each model repository, and [retention policies](retention.md) to remove old versions. Deduplication stores a weights file once when it is unchanged across versions.
- **Parallel downloads.** Large weight files can be downloaded in parallel ranges, as described for lazy pulling above.

Kubernetes [image volumes](https://kubernetes.io/docs/concepts/storage/volumes/) can mount an OCI image or artifact read-only into a pod, so an inference pod can use model weights stored in zot without copying them into the application image. Check the feature state for your Kubernetes version.

## Agent and MCP server supply chains

AI agents and MCP servers are distributed as container images, so the registry is one link in a chain from build to deployment. The zot project tests this chain end to end with [AgentRegistry](https://github.com/agentregistry-dev/agentregistry), which catalogs MCP servers, agents, and skills, and [kagent](https://kagent.dev), a Kubernetes-native framework for running AI agents. The nightly test, added in v2.1.24, runs these steps on a [kind](kind-deploy.md) cluster:

1. AgentRegistry's `arctl` scaffolds an MCP server, builds its image, and pushes it to zot.
2. The test confirms that zot lists the tag, and records the manifest digest.
3. `arctl` registers the server in the AgentRegistry catalog, with the zot image reference.
4. The kagent MCP server controller deploys the server from the catalog record.
5. The test confirms that the running container's image digest matches the digest zot served, then calls a tool on the MCP server.

Because the deployed digest is checked against the digest that zot served, the test proves that the cluster runs exactly the image that was built and cataloged. You can reproduce the setup with [kind-agentregistry.sh](https://github.com/project-zot/zot/blob/main/examples/kind/kind-agentregistry.sh) in the zot repository, by running `make run-kind-agentregistry`.

The test routes the cluster's pulls to zot with a containerd `hosts.toml` file on each node, so the same image reference works for pushes from the host and pulls from the cluster:

```toml
# /etc/containerd/certs.d/localhost:5000/hosts.toml
[host."http://zot:5000"]
  capabilities = ["pull", "resolve"]
```

For production agent supply chains, combine this flow with zot's security features:

- Require signed images with [image signature verification](verifying-signatures.md), and scan agent images for vulnerabilities with [CVE scanning](cve-scanning.md).
- Use [access control](authn-authz.md#authorization) so that only the build pipeline can push to agent repositories, and use [workload identity](authn-authz.md#oidc-bearer-workload-identity) for CI jobs and cluster pulls instead of static credentials.
- Require annotations such as the source repository or license on pushed agent images with the [lint extension](../admin-guide/admin-configuration.md#lint_config).
- Use [events](events.md) to notify a catalog or deployment system when a new agent image is pushed.
