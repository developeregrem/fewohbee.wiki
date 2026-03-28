# Deploying fewohbee with Portainer

This guide describes how to deploy fewohbee using [Portainer](https://www.portainer.io/) CE.

### Table of Contents
* [Prerequisites](#prerequisites)
* [Creating the Stack](#creating-the-stack)
* [Initialize the Application](#initialize-the-application)
* [Database Backups](#database-backups)

---

<a name="prerequisites"></a>
## Prerequisites

* Portainer CE is installed and running
* A Docker environment is configured in Portainer

<a name="creating-the-stack"></a>
## Creating the Stack

### Step 1 – Add Stack

In Portainer, navigate to **Stacks → Add Stack**.

* **Name:** e.g. `fewohbee`
* **Build method:** `Repository`

### Step 2 – Repository Settings

| Field | Value |
|---|---|
| Repository URL | `https://github.com/developeregrem/fewohbee-dockerized` |
| Repository reference | `refs/heads/master` |
| Compose path | `docker-compose.yml` (standard, with SSL) **or** `docker-compose.no-ssl.yml` (reverse proxy, no SSL) |

> **Which compose file to choose?**
> - `docker-compose.yml` — for servers with direct internet access. Manages SSL certificates automatically (self-signed or Let's Encrypt) via the `acme` container.
> - `docker-compose.no-ssl.yml` — for servers behind an external reverse proxy (Traefik, Nginx Proxy Manager, Caddy, etc.) that terminates SSL. The web container only listens on plain HTTP.

### Step 3 – Environment Variables

Add all required variables under **Environment variables**. Use the [`.env.dist`](https://github.com/developeregrem/fewohbee-dockerized/blob/master/.env.dist) file in the repository as a reference for all available variables and their default values.

**Infrastructure variables** (required to start the stack):

| Variable | Description |
|---|---|
| `HOST_NAME` | Hostname of your server, e.g. `fewohbee` or `yourdomain.tld` |
| `TZ` | Timezone, e.g. `Europe/Berlin` |
| `MARIADB_ROOT_PASSWORD` | Database root password _(generate randomly)_ |
| `MARIADB_USER` | Database user, e.g. `fewohbee` |
| `MARIADB_PASSWORD` | Database password _(generate randomly)_ |
| `MARIADB_DATABASE` | Database name, e.g. `fewohbee` |
| `MYSQL_BACKUP_USER` | Backup user name, e.g. `backupuser` |
| `MYSQL_BACKUP_PASSWORD` | Backup user password _(generate randomly)_ |
| `DATABASE_URL` | `mysql://fewohbee:<MARIADB_PASSWORD>@db:3306/fewohbee`; replace _<MARIADB_PASSWORD>_ with the password in `MARIADB_PASSWORD`|
| `APP_SECRET` | Random secret _(generate: `openssl rand -base64 23`)_ |
| `SELF_SIGNED` | `true` to use a self-signed certificate (only for `docker-compose.yml`) |
| `LETSENCRYPT` | `false` unless you want a Let's Encrypt certificate |
| `LETSENCRYPT_DOMAINS` | Your domain(s) for the certificate |
| `EMAIL` | Your e-mail for Let's Encrypt expiry notifications |
| `LISTEN_PORT` | HTTP port exposed by the web container (only for `docker-compose.no-ssl.yml`), e.g. `80` |

> For all application settings (language, mailer, passkey, salutations, etc.) refer to the [Configuration](https://github.com/developeregrem/fewohbee/wiki/Konfiguration) page and [`.env.dist`](https://github.com/developeregrem/fewohbee-dockerized/blob/master/.env.dist).

### Step 4 – Deploy

Click **Deploy the stack**. Portainer will clone the repository, pull the referenced images, and start all containers.

> **Note:** The PHP container clones and sets up the fewohbee application on first start. This takes approximately 1–2 minutes. The database container also needs a moment to initialize. Wait until all containers show status **running** before continuing.

<a name="initialize-the-application"></a>
## Initialize the Application

Once all containers are running, the application must be initialized once to create the first admin user and load required base data.

> **Important:** The PHP container clones the application and runs database migrations on first start. This takes approximately 1–2 minutes. Before proceeding, check the **Logs** of the `php` container and wait until you see `ready to handle connections`. Running the command below too early will fail.

1. In Portainer, navigate to **Containers** and click on the `php` container.

2. Open the **Exec Console** tab.

3. Configure the console:
   * **Command:** `/bin/sh`
   * **User:** `www-data`

4. Click **Connect**, then run:

   ```sh
   php fewohbee/bin/console app:first-run
   ```

   Follow the interactive prompts to create the first admin user.

5. Open the application in your browser: `https://<HOST_NAME>`

> If `SELF_SIGNED=true` is set, your browser will show a security warning on first visit. Accept it to proceed to the login page.

<a name="database-backups"></a>
## Database Backups

Backups are stored in the named Docker volume `db-backup-vol` as compressed `.tar.gz` files. You can browse them directly in Portainer under **Volumes → db-backup-vol → Browse**.

### Running a backup

Open the **Exec Console** of the `db` container (as `root`) and run:

```sh
mariadb-dump -u root -p$MARIADB_ROOT_PASSWORD fewohbee | gzip > /dbbackup/manual_backup.sql.gz
```

### Restoring a backup

Open the Exec Console of the `db` container (as `root`) and run:

```sh
# List available backups
ls /dbbackup

# Decompress and restore
gunzip < /dbbackup/<file>.sql.gz | mariadb -u root -p$MARIADB_ROOT_PASSWORD fewohbee
```

### Database backup user

The automatic database backup user (`MYSQL_BACKUP_USER`) is normally created during the first start of the database container. In Portainer CE, this step may be skipped due to a bind-mount limitation. If you want to use automated backups, create the user manually via the `db` container Exec Console (as `root`):

```sh
mariadb -u root -p$MARIADB_ROOT_PASSWORD -e \
  "GRANT LOCK TABLES, SELECT ON *.* TO '$MYSQL_BACKUP_USER'@'%' IDENTIFIED BY '$MYSQL_BACKUP_PASSWORD';"
```
