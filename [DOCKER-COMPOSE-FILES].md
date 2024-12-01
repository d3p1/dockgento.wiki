## Introduction

The main idea of this document is to provide a brief overview of the Docker Compose files that make the Docker environment implmented by this CLI tool.

Talk about the env file and env files of services.

docker-compose.yml base file
Traefik is the entrypoint of the environment and its binded to 80 and 443 ports. Traefik does SSL termination and redirects traffic to Varnish that is the only service that it is exposed to it. Then Varnish redirects to web/nginx that redirects request to Magento.
Traefik SSL termination and redirect request to Varnish. Other services does not interact with traefik. Check traefik.enable=false label
cli and cron services only run on setup profile.
Mention why nginx service should be called `web`.
Nginx service needs code mounted on app.
Mention that platform code is mounted on volume docroot that is shared between nginx, fpm, cli and cron.
profiles are implemented as a way to avoid start optional service.

docker-compose.dev.yml
it is also added the port 8025 to be exposed by traefik in order to connect to mailhog web dashboard.
traefik use file provider to define manually create SSL certificates using cert utility.
Mention how Traefik file provider configuration works and why SSL certificates needs to be called magento.crt and magento.key and should be located in certs folder.
It is enabled xdebug host for nginx (web service)
It is mounted source code to fpm and fpm-dev services
It is enabled xdebug and disabled OPcache from PHP services

docker-compose.prod.yml
Mounted acme.json to registed generated Let's Encrypt certificates. Register cert resolver for varnish service. Register cert resolver is Let Encrypt by defailt.
In the web service/nginx, it is disabled to redirect to xdebug host.

Mention cron service and development container service