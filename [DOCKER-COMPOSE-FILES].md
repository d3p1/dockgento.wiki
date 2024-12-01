## Introduction

The main idea of this document is to provide a brief overview of the [Docker Compose files that make the Docker environment](https://github.com/d3p1/dockgento/tree/main/src/bin/etc) implemented by this `CLI` tool.

## Understanding environment variables

This section is more a Docker topic reminder than a `CLI` behavior understanding, but I think that has important aspects of the environment behavior highlighted.

Inside the different [Docker Compose files](https://github.com/d3p1/dockgento/tree/main/src/bin/etc), there are referenced different environment variables that define how a specific service behaves. For example:

- [The `BASE_PHP_VERSION` used on different services related to PHP](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L83) to define what PHP version to use. 

- [The `BASE_DOCKER_PATH` that defines the location of the Docker socket to mount it in the `traefik` service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L32) so it can communicate with it. 

These environment variables could be obtained from the host environment variables or from an `.env` file located in the same folder as the Docker Compose file. In our case, [this last option is used](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/.env), but don't worry, [this `.env` file will be handled and verified by the `CLI` tool](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/deploy.sh#L46) to avoid potential errors and ensure that the environment will work smoothly.

Then, [there are the `env_files` related to each service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L75). [These `env_files`](https://github.com/d3p1/dockgento/tree/main/src/bin/etc/services) are used to define environment variables inside the container. The defined environment variables are used by the service running inside the container to define its runtime behavior. Also, do not worry because the `CLI` tool will ensure that required environment variables are properly defined.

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