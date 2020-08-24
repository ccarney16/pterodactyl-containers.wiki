Let's Encrypt has been included in this project for secure connections and management. 
To enable certbot, you must create or recreate your project using `bin/create-project`.

>Please do note that you need to add other service params or your project will be empty!

Once certbot has been enabled in your project, you can run certbot using docker-compose. For example, `docker-compose run --rm certbot certonly -d <domain>`. webroot/standalone methods need to be specified as that is taking care of upon project creation.

Once your certificates have been generated, all you need to do now is configure the panel/daemon. Here are the steps for the following services:

### Panel
Find conf.d/panel.env and edit the following variables:

**Original**
```
SSL=false 
SSL_CERT="/etc/certs/cert.pem"
SSL_CERT_KEY="/etc/certs/cert.key"
```

**new**
```
SSL=true
SSL_CERT="/etc/letsencrypt/live/<domain>/fullchain.pem"
SSL_CERT_KEY="/etc/letsencrypt/live/<domain>/privkey.pem"
```

Go to the project root and rebuild your panel container using `docker-compose up -d panel cron worker`
You should now be able to login to the panel using https://<domain>.

### Daemon

When deploying the daemon for the first time, set Allow Secure Connections to true, and copy the daemon config from the panel. Make sure the node domain matches what was generated with certbot.