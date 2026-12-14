# K7 Unraid templates

Unraid Community Applications templates for [K7](https://github.com/kaybi-gh/K7), a self-hosted media server for movies, series and music.

## Install

1. Install a PostgreSQL container (for example the official `postgres` image from Apps) and note its password.
2. In Apps, search for **K7** and install it.
3. Fill in the database fields and the API key hash secret (a long random string, for example `openssl rand -hex 32`).
4. Open the WebUI and create the administrator. The setup token is the one you set in the **Setup token** field, or else the one in the container log, on the line `K7_SETUP_TOKEN=...`.

Full documentation: [install](https://github.com/kaybi-gh/K7/blob/main/docs/admin/install.md) and [configuration](https://github.com/kaybi-gh/K7/blob/main/docs/admin/configuration.md).

## Updates

The template uses the `latest` image tag. Unraid shows an update when a new K7 release is published.

## Support

Open an issue on [K7](https://github.com/kaybi-gh/K7/issues).
