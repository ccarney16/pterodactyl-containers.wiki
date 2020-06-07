>THIS IS A DRAFT!!! If this looks incomplete, it is! If you have any questions in the wording, feel free to put up and issue. If anyone is able to assist in writing docs, feel free to message me in Pterodactyl Support, my discord name is Zyphys#2739.

> **WARNING!** Before you start, it is recommended that you have a good understanding of Pterodactyl and Docker. This quick start will be going through with using docker-compose.

## Downloading Project from Git

While git is not required to download, it does make it easier to download and stay up to date.
```
mkdir /srv/app;
cd /srv/app;
git clone https://github.com/ccarney16/pterodactyl-docker pterodactyl;
```

## Create the Project

This project allows users to create a customized version of docker-compose. This allows for easier deployment while maintaining updates. `bin/create-project` is the script that initializes the project, generating the `docker-compose.yml`
and copies default project values to `conf.d`.

`bin/create-project`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--enable-panel` - Enables The Control Panel

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--enable-db` - Enables the use of an in project database

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--enable-daemon` - Enables the game daemon.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--enable-letsencrypt` - Allows the use of Let's Encrypt Scripts

>Optional Parameters:
>
> --db-address [ip:port] - Allows the database to be used outside the docker compose project
>
> --daemon-dir [directory] - Changes the daemon's directory (default. /var/lib/pterodactyl)
> 
> --daemon-docker-socket [path] - path for the daemon to talk to docker (default. /var/run/docker.sock)
> 
> --daemon-docker-path [directory] - root directory of docker (default. /var/lib/docker)
>
> --enable-build-options - Adds in build parameters within the project, allowing the building of containers


## Configure Panel

Within `conf.d`, you can edit the following files listed below:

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

If you have enabled the database service, it is recommended to start the database before the panel. This ensures the database has been generated before the initial configuration. Run the following command: `docker-compose up -d mysql redis`

For the first startup, just run this command: `docker-compose up -d panel`.
When the control panel can be loaded into the web browser, start the pterodactyl workers: `docker-compose run -d cron worker`.

To Create a user for pterodactyl, you can issue this command: `docker-compose exec panel php artisan p:user:make`

To Setup the daemon, make the daemon configuration within the web panel, copy the configuration to `/var/lib/pterodactyl/config.yml`. Startup the daemon by using this: `docker-compose up -d daemon`