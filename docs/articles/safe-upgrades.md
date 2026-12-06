# Upgrading zot Safely

> :point_right: This article describes how to upgrade a zot registry with a tested path back. It applies to every release, whether it is a patch release or a release that changes storage.

A registry holds content that other systems depend on. Some upgrades change on-disk storage or metadata in place, and an earlier release might not be able to read the result. The steps below make sure that you can return to the previous release, with its data, if an upgrade fails.

## Before you upgrade

### Read the release notes

Read [What's New](../general/whats-new.md) and the [GitHub release notes](https://github.com/project-zot/zot/releases) for every release between your current version and the target version. Look for:

- **Upgrade impact** notes, which describe behavior changes that can require configuration changes or affect clients.
- Changes to the storage layout or metadata that run a migration when zot starts.
- Whether you can downgrade. If a release says that running an earlier release against upgraded storage is not supported, your only way back is a backup.

### Back up the registry

Take a backup that you can restore without the new release. A consistent backup needs zot to be stopped, or at least to receive no writes, while you copy.

Back up all of the following:

| Item | Location |
|------|----------|
| Image storage | `storage.rootDirectory`, and the `rootDirectory` of every `storage.subPaths` entry |
| Local metadata and cache | `meta.db` and `cache.db` (BoltDB), stored under the root directory by default |
| Remote storage | The S3 bucket, GCS bucket, or Azure container prefix used by zot |
| Remote metadata and cache | DynamoDB tables or the Redis database, when configured as cache or metadata drivers |
| Configuration | The zot configuration file, and the files it references: `htpasswd`, LDAP and OpenID credentials files, session keys, TLS certificates and keys, and sync credentials |

For local storage, use a copy tool that preserves hard links, because deduplication stores one copy of a blob under several names. For example:

```shell
sudo systemctl stop zot
sudo rsync -aH --numeric-ids /var/lib/zot/ /backup/zot-$(date +%F)/
sudo cp -a /etc/zot /backup/zot-config-$(date +%F)
```

Without `-H`, deduplicated blobs are copied once per name, which can make the backup much larger than the registry.

For remote storage, use the provider's own tools, such as bucket versioning, a bucket-to-bucket copy, DynamoDB backups, or Redis persistence snapshots. On Kubernetes, take a volume snapshot of the persistent volume that holds zot's storage.

### Check integrity before you upgrade

With zot stopped, run `zot scrub` with your current binary to check that manifests and blobs are intact. A problem found now is a problem of the current release, not of the upgrade:

```shell
zot scrub /etc/zot/config.json
```

`zot scrub` refuses to run while the zot server is running.

### Verify the configuration with the new binary

Configuration options can be added, deprecated, or validated more strictly in a new release. Before you deploy, run `zot verify` from the **new** binary against your **current** configuration:

```shell
./zot-new verify /etc/zot/config.json
```

Fix any error before you continue. `zot verify` only reads the configuration file; it does not open storage.

With a container image, run the same command from the new image:

```shell
docker run --rm -v /etc/zot:/etc/zot:ro ghcr.io/project-zot/zot:<new-release> verify /etc/zot/config.json
```

### Test on a copy

When a release changes storage or metadata, start the new release on a copy of your storage first, for example from the backup, with a different port and storage path:

1. Start the new release on the copy, and watch its log until it is ready. A migration or metadata rebuild can make the first start slow.
2. List the catalog, pull a few images, and check that search, signatures, and other extensions you use work as before.
3. Check the log for errors and warnings.
4. If you use retention policies, run `zot verify-feature retention` from the new binary against the copy to preview which images the new release would remove. Run it only against a copy: although retention runs in dry-run mode, garbage collection runs for real and deletes orphan blobs. See [Retention policies](retention.md).

## Upgrading

1. Stop zot. In a [scale-out cluster](scaleout.md) or another deployment where several instances share storage, stop all of them. Do not run different releases against the same storage at the same time.
2. Replace the binary, or change the image tag. Pin a specific release tag rather than `latest`.
3. Start zot and wait until it is ready, for example with `zot healthcheck` or the `/readyz` endpoint. If a migration or metadata rebuild makes startup slow, raise the startup timeout of your service manager or probes, such as `TimeoutStartSec` for systemd or the startup probe of a Kubernetes deployment.
4. Check the log, list the catalog, and pull an image.
5. Start the remaining instances.

## Rolling back

- **If the release supports downgrades**, stop zot, restore the previous binary or image tag, and start it again.
- **If the release migrated storage and does not support downgrades**, stop zot and restore the backup together with the previous release. Content pushed after the upgrade is lost, so keep the time between upgrade and decision short, or keep clients from pushing until you have decided.
- To keep content pushed after the upgrade, run a separate instance of the previous release and [sync](mirroring.md) the content into it from the upgraded registry.

Keep the backup until you are confident that you will not need to roll back.
