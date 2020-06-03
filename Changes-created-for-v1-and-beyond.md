- Worker instances no longer start up within the container, they are to be executed in their own containers using `p:cron` and `p:worker`. This feature was removed as these processes were prone to stopping at random, requiring the reboot of the entire container.

- Services have been split up into multiple compose files for modularity. As such, within `.env`, `COMPOSE_FILE` can be set to only lookup certain compose files, and not others. For example, if a user wanted to only use the daemon, they do not have to include the `docker-compose.panel.yml` and `docker-compose.deps.yml`.
