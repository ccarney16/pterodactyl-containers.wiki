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

Copy all contents of `manifest/config` to `conf.d`. This Directory houses all the runtime variables required for the panel and database to operate. The settings are listed below:

### panel.env
```
##
# Pterodactyl Container Variables
#
# DO NOT OVERWRITE WITH PTERODACTYL ".env" CONFIGURATIONS!
# This configuration may look like it has pterodactyl
# variables, and it does, however this config also contains
# variables to initialize/setup the containers. If you are migrating
# or planning to use /data/pterodactyl.conf for all your variables,
# remove anything after "panel variables" stated.
##

##
# Container Variables
##

SSL=false
SSL_CERT="/etc/certs/cert.pem"
SSL_CERT_KEY="/etc/certs/cert.key"

##
# Panel Variables
# These variables can be used within pterodactyl.conf (.env when symlinked 
# into the docker webroot). These variables are also set via pterodactyl:env
# and pterodactyl:mail.
##
APP_URL=http://localhost/ 
APP_ENV=production
APP_DEBUG=false # DO NOT ENABLE!!! This toggles the ability to enable debug messages on errors.
APP_TIMEZONE=America/New_York
APP_ENVIRONMENT_ONLY=true

# Cache/Session Settings
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis

# Redis Settings
REDIS_HOST=redis
REDIS_PORT=6379

# MySQL Settings
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=pterodactyl
DB_USERNAME=ptero
DB_PASSWORD=pterodbpass

# Mail Settings
MAIL_DRIVER=mail
MAIL_HOST=mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM=no-reply@example.com
```
### mariadb.env
```
##
# MySQL Settings
#
# These can be ignored if you are not using docker-compose.db.yml.
# Please refer to https://hub.docker.com/_/mariadb for all database 
# environment variables.
##

MYSQL_ROOT_PASSWORD=apassword
MYSQL_DATABASE=pterodactyl
MYSQL_USER=ptero
MYSQL_PASSWORD=pterodbpass

```

## Starting

If you have enabled `docker-compose.db.yml`, it is recommended to start the database before the panel. This ensures the database has been generated before the initial configuration. Run the following command: `docker-compose up -d mysql redis`

For the first startup, just run this command: `docker-compose up -d panel`.
When the control panel can be loaded into the web browser, start the pterodactyl workers: `docker-compose run -d cron worker`.

To Create a user for pterodactyl, you can issue this command: `docker-compose exec panel php artisan p:user:make`

To Setup the daemon, make the daemon configuration within the web panel, copy the configuration to `/var/lib/pterodactyl/config.yml`. Startup the daemon by using this: `docker-compose up -d daemon`