### Table of Contents
* [Install Docker and docker-compose](#docker-setup)
* [fewohbee-dockerized](#fewohbee-dockerized)
  * [Installation](#installation)
  * [Configuration](#configuration)
    * [Local overrides](#local-overrides)
  * [Start/Stop the application manually](#app-start)
* [Initialize the application](#fewohbee-init)
* [Running behind a reverse proxy](#reverse-proxy)
  * [Serving fewohbee from a subpath](#serving-fewohbee-from-a-subpath)
* [Updates](#updates)
  * [Image tags and debug builds](#image-tags)
* [Backups](#db-backups)
  * [Restore the database](#restore-the-database)
  * [Restore images and fonts](#restore-images-and-fonts)

[fewohbee-dockerized](https://github.com/developeregrem/fewohbee-dockerized) provides a pre-configured docker-compose setup that includes everything needed to run the guesthouse management application in the current stable version. This includes a web server, database server, PHP, and the application itself.

This page describes how to use fewohbee with Docker and docker-compose.

<a name="docker-setup"></a>
# Install Docker and docker-compose

The following example shows how to install Docker and docker compose on Debian 13 (Trixie) on an Odroid C2 (arm64). For other platforms please refer to the Docker [documentation](https://docs.docker.com/engine/install/).

* Make sure all dependencies are available

  `sudo apt install apt-transport-https ca-certificates curl git`

* Add Docker's GPG key

  ```
  sudo install -m 0755 -d /etc/apt/keyrings
  sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
  sudo chmod a+r /etc/apt/keyrings/docker.asc
  ```

* Add Docker's repository for the current architecture (e.g. arm64)

  ```
  sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
  Types: deb
  URIs: https://download.docker.com/linux/debian
  Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
  Components: stable
  Signed-By: /etc/apt/keyrings/docker.asc
  EOF
  ```

* Install Docker and the docker compose plugin

  ````
  sudo apt update
  sudo apt install docker-ce docker-ce-cli containerd.io apparmor docker-compose-plugin
  ````

<a name="fewohbee-dockerized"></a>
# fewohbee-dockerized

<a name="installation"></a>
## Installation
* Navigate to the target directory (recommended: `/opt/`) and download the docker-compose setup

  ````
  cd /opt
  git clone https://github.com/developeregrem/fewohbee-dockerized.git
  cd fewohbee-dockerized
  ````
  > If not already installed, git must be installed first: `apt install git`

## Known issues

* _Installation on a server without a public IPv4 address_

  git clone will fail if you try to run the above command on a server without its own IPv4 address (i.e. IPv6-only). The reason is GitHub's lack of IPv6 support. See also the discussion here: [missing IPv6 support](https://github.com/community/community/discussions/10539)

<a name="configuration"></a>
## Configuration

All configuration lives in a single **`.env`** file (copied from `.env.dist`). It contains both Docker infrastructure settings (database passwords, SSL, hostname) and application settings (language, mailer, passkey, …).

### Option A – Setup container (recommended, all platforms)

The setup container runs on all platforms (Linux, Windows, macOS) and only requires Docker:

````
# Linux / macOS:
docker run --rm -it -v $(pwd):/config developeregrem/fewohbee-setup

# Windows PowerShell:
docker run --rm -it -v ${PWD}:/config developeregrem/fewohbee-setup
````

The container interactively asks a few questions (hostname, SSL, host ports, language), generates passwords, and writes `.env`.

### Option B – install.sh (Linux)

Alternatively, a Bash script is available for Linux that checks the default host ports and can also set up optional cron jobs like automated updates and database backups:

````
chmod +x install.sh
sudo ./install.sh
````

For additional configuration options (such as email or passkey login) see: [Wiki -> Configuration](https://github.com/developeregrem/fewohbee/wiki/Konfiguration)

The host ports published by `docker-compose.yml` can be configured with `LISTEN_PORT` for HTTP (default: `80`) and `HTTPS_LISTEN_PORT` for HTTPS (default: `443`). The Linux script only asks for alternatives when a default port is occupied. The setup container always asks because it cannot reliably inspect the Docker host from inside the container. In reverse proxy mode, only `LISTEN_PORT` is used.

> **Advanced – custom PHP settings:** PHP configuration is baked into the image (`conf.ini`). To add custom settings without modifying the image, set `PHP_INI_SCAN_DIR=:/your/custom/path` in the PHP service environment and mount a bind mount or named volume to that path. Any `.ini` files placed there will be loaded in addition to the built-in configuration.

> **Advanced – custom web server settings:** The `web` service uses the prebuilt image `ghcr.io/developeregrem/fewohbee-nginx:latest`. If you want to customize nginx locally, add bind mounts for the `web` service in `docker-compose.override.yml` instead of changing the base compose files. Typical overrides are replacing `/etc/nginx/conf.d/site.conf`, adding custom files under `/etc/nginx/conf.d/site-enabled-http/` or `/etc/nginx/conf.d/site-enabled-https/`, or replacing snippets/templates under `/etc/nginx/conf.d/snippets/` and `/etc/nginx/conf.d/templates/`.

<a name="local-overrides"></a>
### Local overrides

All local changes to the Compose setup belong in `docker-compose.override.yml`. The setup container, `install.sh` and `update-docker.sh` create it from `docker-compose.override.yml.dist` if it does not exist. The file is not tracked by git, so updates never overwrite it and your changes never block `update-docker.sh`. It is loaded through `COMPOSE_FILE` in `.env` and must exist, even if it contains no overrides.

Do not edit `docker-compose.yml`, `docker-compose.no-ssl.yml` or other tracked files: `update-docker.sh` aborts when tracked files have local changes.

<a name="app-start"></a>
## Start/Stop the application manually

The `install.sh` script starts the application automatically. If you want to make configuration changes, you need to restart the application afterwards. All settings are in `.env`.

* Stop the application from within the fewohbee-dockerized directory (`/opt/fewohbee-dockerized/`)

  `docker compose stop`

* Start it again

  `docker compose up -d`

  > The `-d` flag also ensures that the application starts automatically when the operating system reboots.

* Check that all services are running

  `docker ps`

  The output should look similar to the image below. All services must be listed as "Up" under Status.

  ![docker ps](https://github.com/developeregrem/fewohbee-examples/blob/master/images/docker-ps.png)

  > If one of the services did not start correctly, you can access the container logs with e.g. `docker compose logs web` to see what went wrong. (Valid container names are: web, php, cron, db, acme, redis)

<a name="fewohbee-init"></a>
# Initialize the application

_(not required if the `install.sh` script was used – the setup container prints this command at the end)_

* The full stack reaches a healthy state in roughly 30–60 seconds on a typical server. The app code is pre-built into the image (no runtime clone); the boot time is dominated by the database initialization and the Doctrine migrations run by the php container. Wait until the `php` service reports `healthy`:

  ```
  docker compose ps
  ```

  Once the `php` service is shown as `healthy`, run the following command once:

  `docker compose exec --user www-data php /bin/sh -c "php bin/console app:first-run"`

  This command creates the first admin user, loads the required base templates, and optionally loads sample data.

* Then open the application in a web browser (example):

  https://fewohbee

  > If `SELF_SIGNED=true` is set in the `.env` file, the browser will show a security warning on the first visit. Accept the warning to proceed to the login page.

* To get started with the application, please refer to the [Getting Started](https://www.fewohbee.app/documentation/manual-first-steps.html) guide.

<a name="reverse-proxy"></a>
# Running behind a reverse proxy

If you run fewohbee behind an external reverse proxy (e.g. Traefik, Nginx Proxy Manager, Caddy) that already terminates SSL, you can use the simplified Compose configuration. This omits the acme container and only listens on plain HTTP.

**Differences from `docker-compose.yml`:**
- No acme container (no internal SSL)
- Web container listens on HTTP (default port 80, configurable via `LISTEN_PORT` in `.env`)
- The reverse proxy forwards HTTPS requests to this HTTP port

When using the setup container (Option A) or `install.sh`, selecting `reverse-proxy` as the SSL mode automatically sets `COMPOSE_FILE=docker-compose.no-ssl.yml:docker-compose.override.yml` in `.env`. This means all subsequent `docker compose` commands (including `update-docker.sh`) will automatically use the correct files — no `-f` flag needed.

To switch manually, set in `.env`:

````
COMPOSE_FILE=docker-compose.no-ssl.yml:docker-compose.override.yml
LISTEN_PORT=80
````

> On Windows, separate the files with `;` instead of `:`.

> The reverse proxy must be configured to forward requests to `http://<host>:${LISTEN_PORT}` and manage the TLS certificate itself.

Make sure to set the environment variable `TRUSTED_PROXIES` accordingly (see the description in [Configuration](https://github.com/developeregrem/fewohbee/wiki/Konfiguration#trusted-proxies)). Only add the IP address or network of the reverse proxy; do not trust arbitrary clients.

## Serving fewohbee from a subpath

Fewohbee can also be served alongside other applications on the same domain, for example:

```
https://example.com/fewohbee/
```

No custom nginx configuration is required inside the fewohbee container. The external reverse proxy must:

1. Remove `/fewohbee` from the path before forwarding the request to fewohbee.
2. Set `X-Forwarded-Prefix: /fewohbee`.
3. Forward the original host and protocol.

Symfony then detects `/fewohbee` as the application's base path and automatically includes it in generated links, redirects and asset URLs.

Example configuration for an external nginx reverse proxy:

```nginx
location = /fewohbee {
    return 308 /fewohbee/;
}

location /fewohbee/ {
    # The trailing slash removes /fewohbee/ before forwarding the request.
    proxy_pass http://127.0.0.1:80/;

    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Prefix /fewohbee;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Replace `127.0.0.1:80` with the host and `LISTEN_PORT` used by your installation. Incoming `X-Forwarded-*` headers should be overwritten by the reverse proxy, as in the example above, rather than accepted directly from clients.

In `.env`, configure `TRUSTED_PROXIES` with the IP address or network from which the fewohbee container receives the proxy connection:

```dotenv
TRUSTED_PROXIES=172.18.0.0/16
```

The value above is only an example. Docker network ranges vary between installations; use the narrowest address or network that matches your reverse proxy.

<a name="updates"></a>
# Updates

## Linux / macOS

The `fewohbee-dockerized` directory contains a script that can update the application fully automatically. Run the following commands:

````
chmod +x update-docker.sh
./update-docker.sh
````

This script pulls the latest `docker-compose.yml` and configuration via `git pull`, updates all Docker images and restarts the stack. New environment variables are automatically added to `.env` – existing values are not changed. Newly added variables should be reviewed and adjusted as needed after the update.

> **Update aborts because of `docker-compose.override.yml`:** Older installations still have the override file under version control. If you changed it, `update-docker.sh` stops with "local changes in tracked files". Move your version aside once, update, and put it back:
>
> ```shell
> cp docker-compose.override.yml ../docker-compose.override.yml.mine
> git checkout -- docker-compose.override.yml
> ./update-docker.sh
> cp ../docker-compose.override.yml.mine docker-compose.override.yml
> docker compose up -d
> ```
>
> From then on the file is untracked and no longer affects updates. The two `conf/db/` mounts of the `db` service in your copy are no longer needed and can be removed.

> **One-time legacy migration:** When updating from an older fewohbee-dockerized setup that used the runtime git-clone images (`developeregrem/fewohbee-phpfpm` etc. from Docker Hub), a one-shot `uploads-migration` init container in the compose file copies your user uploads from the legacy `feb-data` volume into the new `uploads-export` / `uploads-roomcat` volumes on the next `docker compose up`. This runs automatically — regardless of whether you use `update-docker.sh`, Portainer's stack redeploy, or plain `docker compose` on Windows. The legacy `feb-data` volume is kept for rollback; remove it manually with `docker volume rm fewohbee-dockerized_feb-data` once everything works.


<a name="image-tags"></a>
## Image tags and debug builds

fewohbee-dockerized uses the same tag for all application images:

- `ghcr.io/developeregrem/fewohbee-nginx:<tag>`
- `ghcr.io/developeregrem/fewohbee-phpfpm:<tag>`
- `ghcr.io/developeregrem/fewohbee-cli:<tag>`

The tag is selected through `FEWOHBEE_VERSION` in `.env`. For normal operation, only change this single variable and then run the update commands again.

Common tags:

| Tag | Meaning | Recommended use |
| --- | --- | --- |
| `latest` | Current stable release image. This points to the latest release tag, not to the latest commit on `master`. It is rebuilt regularly so base image and package fixes are picked up without changing the application version. | Recommended default for most self-hosted installations. |
| `4.8.0` | Stable release line for fewohbee `4.8.0`. This tag may be rebuilt with newer PHP/nginx/Alpine base packages, but the application code remains the `v4.8.0` release. | Use when you want to stay on a specific application version. |
| `4` / `4.8` | Major/minor aliases for the newest matching release. For example `4.8` follows the newest `4.8.x` release. | Useful when you want controlled automatic upgrades within a major or minor line. |
| `edge` | Current build from the default branch. This can contain unreleased changes. | Testing only. Not recommended for production. |
| `branch-master` | Build from the `master` branch. Similar to `edge`, but named as a branch tag. | Testing only. Not recommended for production. |
| `branch-4.9.0-dev` | Build from the `4.9.0-dev` branch. Branch tags move whenever the branch is rebuilt. | Development/testing for a specific branch. |
| `sha-fc4939e` | Build for one specific commit SHA. SHA tags are useful for exact reproduction or rollback. | Troubleshooting, testing, or temporary pinning. |

Debug/dev images use the same tag with a `-debug` suffix, for example:

```shell
FEWOHBEE_VERSION=4.8.0-debug
```

With this one change, PHP-FPM switches to the debug build and the cron container uses the matching debug CLI image. Do not set `APP_ENV`, `APP_DEBUG`, or `USE_REDIS_CACHE` manually in `.env` for dockerized installations. These settings are baked into the selected PHP image:

| Image type | Symfony environment | Debug mode | Cache backend |
| --- | --- | --- | --- |
| Production tag, e.g. `4.8.0` or `latest` | `prod` | off | Redis |
| Debug tag, e.g. `4.8.0-debug` | `dev` | on | filesystem cache, no Redis cache |

After changing `FEWOHBEE_VERSION`, update and recreate the containers:

```shell
docker compose pull
docker compose up --force-recreate -d
```

For production systems, prefer `latest` or a stable version tag such as `4.8.0`. Use `edge`, `branch-*`, `sha-*`, and `*-debug` only when you explicitly want development, testing, or troubleshooting behavior.

## Other platforms (e.g. Windows)

Run the following commands manually from within the `fewohbee-dockerized` directory:

````shell
docker compose pull
docker compose stop
docker compose up --force-recreate -d
# clean up old images
docker image prune -f
````

After the update, check the [`.env.dist`](https://github.com/developeregrem/fewohbee-dockerized/blob/main/.env.dist) file in the repository for any newly added variables and add them manually to your `.env` file if missing. Then restart the affected containers:

````
docker compose up --force-recreate -d php cron
````

<a name="db-backups"></a>
# Backups

The `fewohbee-dockerized` directory contains a script that backs up the database and the uploaded images and fonts. If you enabled backups in `install.sh`, it runs every night at 3:00.

  ````
    chmod +x backup-db.sh
    ./backup-db.sh
  ````

Backups are stored inside the Docker volume `db-backup-vol` as compressed `.tar.gz` files, one per weekday (`1` = Monday … `7` = Sunday), rotated weekly:

* `mysql_<weekday>.tar.gz` – the database dump
* `files_<weekday>.tar.gz` – images uploaded for templates and room categories, and custom PDF fonts

> The volume lives on the same server as fewohbee. Copy the backups to another device regularly, otherwise a disk failure destroys the backups as well.

The dump runs as the read-only database user `MYSQL_BACKUP_USER`, which `install.sh` creates. If you used the setup container instead, or the backup fails with an access error, create the user once:

```shell
docker compose exec -T db /bin/sh -s < conf/db/create-backup-user.sh
```

**Accessing backup files:**

Copy a backup file from the volume to your current directory:

```shell
# List available backups
docker compose exec db ls /dbbackup

# Copy a backup file to the current directory
docker compose cp db:/dbbackup/mysql_1.tar.gz .
```

> In Portainer, backups can also be browsed under **Volumes → db-backup-vol → Browse**.

## Restore the database

```shell
cd /opt/fewohbee-dockerized

# make sure to copy file to be restored into the container
docker compose cp <file>.tar.gz db:/dbbackup/

# enter database container
docker compose exec db /bin/sh
cd /dbbackup

# look for the file you want to restore and untar it to get the sql file
ls -l
tar -xf <file>.tar.gz

# restore backup
mariadb -p$MARIADB_ROOT_PASSWORD -u root fewohbee < <file>.sql

# use Ctrl+D to exit the container at the end
```

## Restore images and fonts

```shell
cd /opt/fewohbee-dockerized

# copy the archive of the desired weekday from the volume to the current directory
docker compose cp db:/dbbackup/files_1.tar.gz .

# extract it into the volumes via the php container
docker compose exec -T php tar -xzf - -C /var/www/html < files_1.tar.gz
```

Files from the backup overwrite files with the same name. Files added after the backup are kept.
