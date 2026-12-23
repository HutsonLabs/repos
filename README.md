<p align="center">
  <img src="logo.svg" width="120" alt="Repos">
</p>

<h1 align="center">Repos</h1>

<p align="center">
  A self-hosted Git forge: repositories, pull requests, issues, releases and a web UI, in one container.
</p>

<p align="center">
  <a href="https://github.com/HutsonLabs/repos/releases"><img alt="Latest release" src="https://img.shields.io/github/v/release/HutsonLabs/repos?label=release&color=ff7a62"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/linux-amd64%20%7C%20arm64-ff7a62">
</p>

---

This repository holds **releases only**. The source isn't published here; each
release on the [Releases page](https://github.com/HutsonLabs/repos/releases)
names its exact image tag and attaches a `compose.yaml` to start from.

## Quick start

Copy the example files and start the server:

```sh
curl -fsSLO https://raw.githubusercontent.com/HutsonLabs/repos/main/compose.yaml
curl -fsSL  https://raw.githubusercontent.com/HutsonLabs/repos/main/env.example -o .env
# edit .env: set REPOS_ROOT_URL and the admin password
docker compose up -d
```

Then open <http://localhost:3000/> and sign in as the admin user you set in `.env`.

The image is published for `linux/amd64` and `linux/arm64`:

```sh
docker pull ghcr.io/hutsonlabs/repos:latest
```

To run a specific release, set `REPOS_TAG` in `.env` to the release ID shown on its
release page (for example `REPOS_TAG=261223.510.164`).

## What's in this repository

| File | Purpose |
| --- | --- |
| `compose.yaml` | A single-service Compose file: the server on port `3000`, SSH on `2222`, data in a named volume. |
| `env.example` | The settings the example uses, with placeholder values. Copy it to `.env`. |
| `logo.svg` | The Repos mark. |

## Configuration

Settings are read in this order, each layer overriding the one before:

1. Built-in defaults.
2. An `app.ini` file, named by `REPOS_CONFIG` (for example `/data/app.ini`).
3. Environment variables starting with `REPOS`:
   - `REPOS_<KEY>` sets a key of the `[server]` section, for example `REPOS_ROOT_URL`.
   - `REPOS__<section>__<KEY>` sets a key of any other section, for example `REPOS__quota__ENABLED=true`.
   - A `__FILE` suffix reads the value from a file instead, for example `REPOS__security__SECRET_KEY__FILE`.

Settings changed in the site administration pages are stored in the database, not in `app.ini`.

### The first admin

If `REPOS_ADMIN_USER` and `REPOS_ADMIN_PASSWORD` are set and no user by that name exists when the
server starts, it creates that user as an administrator. `REPOS_ADMIN_EMAIL` sets the email address.

You can also create users from the command line:

```sh
docker compose exec repos repos admin user create --username NAME --password PASS --email EMAIL --admin
```

## Data and backups

Everything the server keeps lives in the data volume (`/data` in the container): repositories,
the database and the secret key. Stop the stack before copying it.

```sh
docker compose stop
docker run --rm -v repos-data:/data -v "$PWD":/backup alpine tar -czf /backup/repos-data.tar.gz -C /data .
docker compose start
```

## Metrics

`GET /metrics` serves Prometheus text when `[metrics] ENABLED = true` is set.

## Versions

Each release is named by its ID, `<yymmdd>.<build>.<run>`, and the server reports it at
`/api/v1/version`. The release notes list what changed.

## Links

- Releases: <https://github.com/HutsonLabs/repos/releases>
- Other projects from Hutson Labs: <https://hutsonlabs.com/>

---

<p align="center"><sub>Made by Hutson Labs. Source not published here; releases only.</sub></p>
