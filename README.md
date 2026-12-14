# K7 Unraid templates

Unraid Community Applications templates for [K7](https://github.com/kaybi-gh/K7), a self-hosted media server for movies, series and music.

## Install

### 1. PostgreSQL

K7 stores its data in PostgreSQL. If you already run a Postgres server, skip to step 2: K7 creates its own database on it.

Otherwise, add a container from the official image:

| Field | Value |
|---|---|
| Repository | `postgres:18` (keep a fixed major version, do not use `latest`) |
| Name | `postgresql18` |
| Network | a custom network shared with K7 (recommended, see below), or `bridge` |
| Path | host `/mnt/user/appdata/postgresql18` -> container `/var/lib/postgresql` |
| Variable | `POSTGRES_PASSWORD` = a strong password |
| Port (only on `bridge`) | `5432` |

Postgres 18 stores its data under `/var/lib/postgresql`. Mapping `/var/lib/postgresql/data`, as older Postgres templates do, makes the container stop at start.

### 2. Network

The simplest setup puts Postgres and K7 on the same custom Docker network, so K7 reaches Postgres by its container name:

1. In **Settings -> Docker**, enable **Preserve user defined networks** (stop the Docker service to change it).
2. In a terminal: `docker network create k7`.
3. Set **Network Type** to `k7` on both containers.

On the default `bridge` network, use your Unraid IP as the database host instead.

### 3. K7

1. In Apps, search for **K7** and install it.
2. **Database host**: `postgresql18` (custom network) or your Unraid IP (`bridge`).
3. **Database password**: the `POSTGRES_PASSWORD` from step 1.
4. **API key hash secret**: a long random string, for example the output of `openssl rand -hex 32`. Keep it: changing it later invalidates existing API keys.
5. **Media**: the share that holds your movies, series and music. It is mounted read-only.
6. **Setup token** (optional): any string you choose. Leave it empty to read the generated one in the container log, on the line `K7_SETUP_TOKEN=...`.
7. Open the WebUI, create the administrator with the setup token, then add libraries pointing to folders under `/media`.

Hardware transcoding: set the **Intel/AMD GPU** field to `/dev/dri`. For NVIDIA, see the field description.

Full documentation: [install](https://github.com/kaybi-gh/K7/blob/main/docs/admin/install.md) and [configuration](https://github.com/kaybi-gh/K7/blob/main/docs/admin/configuration.md).

## Updates

The template uses the `latest` image tag. Unraid shows an update when a new K7 release is published. K7 upgrades its database by itself at start. Back up `/mnt/user/appdata/k7` and the Postgres appdata before major updates.

## Support

Open an issue on [K7](https://github.com/kaybi-gh/K7/issues).
