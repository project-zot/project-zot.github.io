# Installing zot with Docker or Podman Compose

> :point_right: Using a Compose file, you can run zot as a container on a
> single host with Docker Compose or Podman Compose, with its configuration and
> image storage kept outside the container.

## Before you begin

### Prerequisites

One of the following:

- [Docker Engine](https://docs.docker.com/engine/install/) with the
  [Docker Compose plugin](https://docs.docker.com/compose/install/) (`docker compose`)

- [Podman](https://podman.io/docs/installation) with a Compose provider, either
  `podman compose` (Podman 4.7 or later) or
  [podman-compose](https://github.com/containers/podman-compose)

The commands in this guide use `docker compose`. With Podman, replace
`docker compose` with `podman compose` or `podman-compose`.

### About container images

zot container images are published to the GitHub Container Registry
(`ghcr.io`) for `linux/amd64` and `linux/arm64`:

| Image | Description |
|-------|-------------|
| `ghcr.io/project-zot/zot` | Full image with all extensions, including search and the web UI |
| `ghcr.io/project-zot/zot-minimal` | Distribution-spec only, with no extensions |

Beginning with v2.1.24, each image is also published with `nonroot` and
`<release>-nonroot` tags that run as the unprivileged UID `65532`. This guide
uses the non-root image. The default tags still run as root.

Refer to [*Released Images for zot*](../general/releases.md) for more
information about available zot images.

## Installation

### Step 1: Create a project directory

Create a directory to hold the Compose file and the zot configuration:

    mkdir zot && cd zot

When you are finished, the directory contains these files:

    zot/
    ├── compose.yaml
    └── config.json

### Step 2: Create a zot configuration file

Create `config.json` in the project directory:

```json
{
  "distSpecVersion": "1.1.1",
  "storage": {
    "rootDirectory": "/var/lib/registry"
  },
  "http": {
    "address": "0.0.0.0",
    "port": "5000",
    "compat": ["docker2s2"]
  },
  "log": {
    "level": "info"
  },
  "extensions": {
    "search": {
      "enable": true
    },
    "ui": {
      "enable": true
    }
  }
}
```

- `address` must be `0.0.0.0` so that zot accepts connections forwarded from
  the host.
- `rootDirectory` must match the path where the data volume is mounted in
  Step 3.
- `compat` lets clients such as `docker push` store Docker-format images. See
  [Compatibility with other image schema types](../admin-guide/admin-configuration.md#compat_config).
- With the `zot-minimal` image, remove the `extensions` section.

Refer to [*Configuring zot*](../admin-guide/admin-configuration.md) for all
configuration options.

### Step 3: Create a Compose file

Create `compose.yaml` in the project directory:

```yaml
services:
  zot:
    image: ghcr.io/project-zot/zot:{{ git.tag }}-nonroot
    container_name: zot
    restart: unless-stopped
    ports:
      - "5000:5000"
    volumes:
      - ./config.json:/etc/zot/config.json:ro
      - zot-data:/var/lib/registry
    healthcheck:
      test: ["CMD", "/usr/local/bin/zot-linux-amd64", "healthcheck", "/etc/zot/config.json"]
      interval: 30s
      timeout: 5s
      start_period: 10s
      retries: 3

volumes:
  zot-data:
```

- The image starts `zot serve /etc/zot/config.json`, so the configuration file
  is mounted at that path, read-only.
- Images are stored in the named volume `zot-data`. A new named volume takes
  the ownership of `/var/lib/registry` in the image, so the non-root process
  can write to it.
- The image is based on Distroless and contains no shell or `curl`. The
  health check runs [`zot healthcheck`](install-guide-linux.md#step-4-define-the-zot-service),
  which reads the listener from the configuration file and probes `/readyz`.
  On an ARM host, change `zot-linux-amd64` to `zot-linux-arm64`.
- Pin a release tag rather than `nonroot` or `latest`, so that upgrades
  happen only when you change the tag.

> :pencil2:
> To store images in a host directory instead of a named volume, replace
> `zot-data:/var/lib/registry` with a path such as `./data:/var/lib/registry`,
> and remove the top-level `volumes` section. The directory must be writable by
> UID `65532`. With Docker, run `sudo chown 65532:65532 ./data`. With rootless
> Podman, add the `U` option, as in `./data:/var/lib/registry:U`, and Podman
> changes the owner for you.

### Step 4: Start zot

Start zot in the background:

    docker compose up -d

Check that the container reports `healthy`:

    docker compose ps

    NAME   IMAGE                                  ...   STATUS
    zot    ghcr.io/project-zot/zot:{{ git.tag }}-nonroot   ...   Up 15 seconds (healthy)

To follow the logs, run `docker compose logs -f zot`.

## After the installation

### Verify the installation

Query the repository catalog:

    curl http://localhost:5000/v2/_catalog

The response should be an empty list immediately after installation:

    {"repositories":[]}

Push and pull an image to test the registry:

    docker pull alpine:latest
    docker tag alpine:latest localhost:5000/alpine:latest
    docker push localhost:5000/alpine:latest
    docker pull localhost:5000/alpine:latest

With Podman, add `--tls-verify=false` to `podman push` and `podman pull`
while the registry serves plain HTTP.

With the full image, open `http://localhost:5000` in a browser to use the web
UI.

> :warning:
> Clients on other hosts require HTTPS. Before exposing the registry beyond
> `localhost`, enable TLS and authentication as described below.

### Enable authentication

The following steps add a local `htpasswd` account.

1.  Create an `htpasswd` file with a bcrypt-hashed password:

        mkdir -p auth
        htpasswd -bBn admin <password> > auth/htpasswd

    If the `htpasswd` tool is not installed, you can run it from a container:

        docker run --rm --entrypoint htpasswd httpd:2 -bBn admin <password> > auth/htpasswd

2.  Add the `auth` and `accessControl` sections under `http` in `config.json`:

    ```json
    "http": {
      "address": "0.0.0.0",
      "port": "5000",
      "compat": ["docker2s2"],
      "auth": {
        "htpasswd": {
          "path": "/etc/zot/htpasswd"
        }
      },
      "accessControl": {
        "repositories": {
          "**": {
            "defaultPolicy": ["read", "create", "update", "delete"]
          }
        }
      }
    }
    ```

3.  Mount the file in `compose.yaml`:

    ```yaml
        volumes:
          - ./config.json:/etc/zot/config.json:ro
          - ./auth/htpasswd:/etc/zot/htpasswd:ro
          - zot-data:/var/lib/registry
    ```

4.  Recreate the container and test:

        docker compose up -d --force-recreate
        curl -u admin:<password> http://localhost:5000/v2/_catalog

The file must be readable by UID `65532`. zot reloads the `htpasswd` file when
it changes, so later account changes do not require a restart.

See [User Authentication and Authorization with zot](../articles/authn-authz.md)
for LDAP, OpenID, API keys, and access control policies.

### Enable TLS

Place the certificate and key in a `certs` directory, mount it, and reference
the files in the `http.tls` section of `config.json`:

```yaml
    volumes:
      - ./config.json:/etc/zot/config.json:ro
      - ./certs:/etc/zot/certs:ro
      - zot-data:/var/lib/registry
```

```json
"http": {
  "address": "0.0.0.0",
  "port": "5000",
  "tls": {
    "cert": "/etc/zot/certs/server.crt",
    "key": "/etc/zot/certs/server.key"
  }
}
```

With TLS, `zot healthcheck` connects over HTTPS to `127.0.0.1` and verifies the
certificate against the CA bundle in the image. Unless the certificate is
issued by a public CA for `127.0.0.1`, add `"--insecure-skip-verify"` to the
health check command:

```yaml
      test: ["CMD", "/usr/local/bin/zot-linux-amd64", "healthcheck", "--insecure-skip-verify", "/etc/zot/config.json"]
```

See [Docker Users Guide to zot](../articles/docker.md#https-and-tls) for
client-side requirements.

### Podman notes

- On hosts with SELinux enabled, add the `Z` option to bind mounts so that the
  container can read them, for example `./config.json:/etc/zot/config.json:ro,Z`.
- Rootless Podman cannot bind host ports below 1024 by default. Keep port
  `5000`, or put a reverse proxy in front of zot.
- `restart: unless-stopped` does not restart containers after a host reboot
  unless the `podman-restart` systemd service is enabled. For a service
  managed by systemd, consider a
  [Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
  unit instead of Compose.

### Using the root image

To run the image as root, use a tag without the `-nonroot` suffix, such as
`ghcr.io/project-zot/zot:{{ git.tag }}`. Releases before v2.1.24 are published
only as root images.

Running as non-root is recommended. To move an existing deployment from the
root image to the non-root image, change the owner of the existing data to UID
`65532` first, because files written by the root image are owned by root. For
example, with a named volume:

    docker compose down
    docker run --rm -v zot_zot-data:/data busybox chown -R 65532:65532 /data

Replace `zot_zot-data` with the volume name shown by `docker volume ls`.

### Upgrading zot

Change the image tag in `compose.yaml`, then pull the new image and recreate
the container:

    docker compose pull
    docker compose up -d

Images and metadata are kept in the data volume. Read [What's New](../general/whats-new.md)
for upgrade notes, and follow [Upgrading zot safely](../articles/safe-upgrades.md),
which covers backing up the volume and checking the configuration with the new
release first.

### Uninstalling zot

Stop and remove the container:

    docker compose down

This keeps the `zot-data` volume and the images stored in it. To also delete
all stored images, remove the volume:

    docker compose down -v
