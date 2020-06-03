>THIS IS A DRAFT!!! If this looks incomplete, it is! If you have any questions in the wording, feel free to put up and issue. If anyone is able to assist in writing docs, feel free to message me in Pterodactyl Support, my discord name is Zyphys#2739.

> **WARNING!** Before you start, it is recommended that you have a good understanding of Pterodactyl and Docker. This quick start will be going through with using docker-compose.

## Downloading Project from Git

While git is not required to download, it does make it easier to download and stay up to date.
```
mkdir /srv/app;
cd /srv/app;
git clone https://github.com/ccarney16/pterodactyl-docker pterodactyl;
```

## Enabling required compose files

This project has split multiple services into different compose files as to suit the needs of certain workloads. Each compose file provides different services in regards to functionality, here are the following files:

* `docker-compose.panel.yml` - web panel and worker services
* `docker-compose.daemon.yml` - game node service
* `docker-compose.db.yml` - database(mysql & redis) services for the web panel
* `docker-compose.extra.yml` - extra services not required to run the panel

To enable each service, you need to edit `.env` and modify the `COMPOSE_FILE` variable (ex. provided in `.env.example`). Each compose file enabled needs to be separated by a `:`.

> If you are planning to modify any of the services, I recommend making a new compose file. For example, `docker-compose.panel.override.yml`.

## Configure Panel

All environment configurations are within `./conf.d`. The following configs are listed

### panel.env

**Web Service Settings**
- `SSL=false` - Enables SSL.
- `SSL_CERT="/etc/certs/cert.pem"` - Location of SSL Certificate.
- `SSL_CERT_KEY="/etc/certs/cert.key"` - Location of SSL Key.

**Pterodactyl Application Settings**
- `APP_URL=http://localhost/` - Application URL
- `APP_ENV=production`
- `APP_DEBUG=false` - Enables debugging within the web browser, you should not need to enable this.
- `APP_TIMEZONE=America/New_York` - Timezone this panel is in.
- `APP_ENVIRONMENT_ONLY=true` - Enable/Disables editing of certain settings within the panel.

**Pterodactyl Database Settings**
- `CACHE_DRIVER=redis`
- `SESSION_DRIVER=redis`
- `QUEUE_CONNECTION=redis`
- `REDIS_HOST=redis`
- `REDIS_PORT=6379`
- `DB_HOST=mysql`
- `DB_PORT=3306`
- `DB_DATABASE=pterodactyl`
- `DB_USERNAME=ptero`
- `DB_PASSWORD=pterodbpass`

**Pterodactyl Mail Settings**
- `MAIL_DRIVER=smtp`
- `MAIL_HOST=mailtrap.io`
- `MAIL_PORT=2525`
- `MAIL_USERNAME=`
- `MAIL_PASSWORD=`
- `MAIL_ENCRYPTION=tls`
- `MAIL_FROM=no-reply@example.com`

### mariadb.env
 - `MYSQL_ROOT_PASSWORD=apassword`
 - `MYSQL_DATABASE=pterodactyl`
 - `MYSQL_USER=ptero`
 - `MYSQL_PASSWORD=pterodbpass`

## Starting

If you have enabled `docker-compose.db.yml`, it is recommended to start the database before the panel. This ensures the database has been generated before the initial configuration. Run the following command: `docker-compose up -d mysql redis`

For the first startup, just run this command: `docker-compose up -d panel`.
When the control panel can be loaded into the web browser, start the pterodactyl workers: `docker-compose run -d cron worker`.

To Create a user for pterodactyl, you can issue this command: `docker-compose exec panel php artisan p:user:make`

To Setup the daemon, make the daemon configuration within the web panel, copy the configuration to `/var/lib/pterodactyl/config.yml`. Startup the daemon by using this: `docker-compose up -d daemon`