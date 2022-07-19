> **WARNING!** Before you start, it is recommended that you have a good understanding of Pterodactyl and Docker. This quick start will be going through with using docker-compose.

## Requirements

This project will require the following commands/packages to work correctly:
* docker-compose - Can come from Ubuntu/Debian repos, or Docker CE repos if using EL based distros.
* yq - needs to be downloaded from [mikefarah/yq](https://github.com/mikefarah/yq/releases/) github repo.

## Downloading Project from Git

While git is not required to download, it does make it easier to download and stay up to date.
```
mkdir /srv/app;
cd /srv/app;
git clone https://github.com/ccarney16/pterodactyl-docker pterodactyl;
```

## Create the Project

This project allows users to create a customized version of docker-compose. This allows for easier deployment while maintaining updates. `bin/deploy` is the script that initializes the project, generating the `docker-compose.yml`
and copies default project values to `conf.d`.

`bin/deploy`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--panel` - Enables The Control Panel

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--daemon` - Enables the game daemon.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`--certbot` - Allows the use of Let's Encrypt Scripts

>Optional Parameters:
>
> --daemon-dir [directory] - Changes the daemon's directory (default. /var/lib/pterodactyl)
> 
> --daemon-docker-socket [path] - path for the daemon to talk to docker (default. /var/run/docker.sock)
>
> --no-panel-db - Do not deploy with provided database services.
>
> --build - Adds in build parameters within the project, allowing the manual building of the project.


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

For the first startup, just run this command: `docker-compose up -d`.

> This command may take some time as it checks to make sure the panel is healthy before starting the workers. You will be warned if the container failed to properly startup

To create a user for pterodactyl, you can issue this command: `bin/artisan p:user:make`

To setup the daemon, make the daemon configuration within the web panel, copy the configuration to `conf.d/daemon/config.yml`. The daemon container should be able to detect the configuration and start wings.