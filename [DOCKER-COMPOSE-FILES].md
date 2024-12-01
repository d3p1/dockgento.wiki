docker-compose.yml base file.
Traefik SSL termination and redirect request to Varnish. Other services does not interact with traefik. Check traefik.enable=false label
cli and cron services only run on setup profile.

docker-compose.dev.yml
it is also added the port 8025 to be exposed by traefik in order to connect to mailhog web dashboard.
traefik use file provider to define manually create SSL certificates using cert utility.
It is enabled xdebug host for nginx (web service)
It is mounted source code to fpm and fpm-dev services

docker-compose.prod.yml
Mounted acme.json to registed generated Let's Encrypt certificates. Register cert resolver for varnish service. Register cert resolver is Let Encrypt by defailt.
In the web service/nginx, it is disabled to redirect to xdebug host.

Mention cron service and development container service