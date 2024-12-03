## Introduction

The main idea of this document is to provide a brief overview of the [Docker Compose files that make the Docker environment](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc) implemented by this `CLI` tool.

## Understanding environment variables

This section is more a Docker topic reminder than a `CLI` behavior understanding, but I think that has important aspects of the environment behavior highlighted.

Inside the different [Docker Compose files](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc), there are referenced different environment variables that define how a specific service behaves. For example:

- [The `BASE_PHP_VERSION` used on different services related to PHP](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L83) to define what PHP version to use. 

- [The `BASE_DOCKER_PATH` that defines the location of the Docker socket to mount it in the `traefik` service](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L32) so it can communicate with it. 

These environment variables could be obtained from the host environment variables or from an `.env` file located in the same folder as the Docker Compose file. In our case, [this last option is used](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/.env), but don't worry, [this `.env` file will be handled and verified by the `CLI` tool](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/lib/init/deploy.sh#L46) to avoid potential errors and ensure that the environment will work smoothly.

Then, [there are the `env_files` related to each service](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L74). [These `env_files`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/services) are used to define environment variables inside the container. The defined environment variables are used by the application running inside the container to define its runtime behavior. Also, do not worry because [the `CLI` tool will ensure that required environment variables are properly defined](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/lib/init/deploy.sh#L46).

## Understanding files and services

The project has a [base `docker-compose.yml` file](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.yml) used to define general behaviors of the different services. Then, there is a [`docker-compose.dev.yml` file](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.dev.yml) used to customize the behaviors for a development environment. Also, there is a [`docker-compose.prod.yml` file](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.prod.yml) used for a production environment. I will highlight some important points about all of them:

### [docker-compose.yml](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.yml)

It is important to understand how this file is structured because it helps to understand how the architecture of the environment works.
[Traefik is the service used to handle all requests](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L22). This is the only service exposed from the host ([it is bound to its `80` port and `443` ports](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L25)). This service does SSL termination and redirects traffic to [Varnish](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L41). That is the only service that interacts with it ([check `traefik.enable=false` on other service definitions](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L77)). [Varnish](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L41) works on top of [Nginx (the `web` service)](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L62) as a caching HTTP reverse proxy. It redirects cache `miss` requests to [Nginx](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L62). Finally, [Nginx](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L62) interacts with the application.

> [!NOTE]
> It is important to highlight that the [Nginx service must be called `web`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L62) because [that is the hostname configured in Varnish to interact with it](https://github.com/magento/magento-cloud-docker/blob/develop/images/varnish/7.1/etc/default.vcl#L8).

An other important thing to highlight is that the [Nginx service (`web`)](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L62) and PHP services ([`fpm`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L81), [`cli`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L95), [`cron`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L108)) share [the same `volume` that has the application source code](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L73), so they can work with it.

> [!NOTE]
> The [application source code must be mounted in `/app` folder](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile#L9) because [Nginx is configured to use this folder as part of the document root folder](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/vhost.conf#L57).

The final thing to highlight is that it is used [Docker Compose profiles feature](https://docs.docker.com/compose/how-tos/profiles/) to run optional services (like the [`cli`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L95) and [`cron`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L108) services). The main idea is to have a cleaner way to start environment services using just `docker compose up -d`. If the [`COMPOSE_PROFILES`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/.env#L105) environment variable is empty, then only core services are started. However, if it is defined as the value [`cron`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L118) for the [`COMPOSE_PROFILES`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/.env#L105) environment variable, then the [`cron` service](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L108) is also started.

> [!NOTE]
> The [`cron` service](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L108) has a [`profile`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L118) because some specific cases do not require running [Magento cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) in the environment.

> [!NOTE]
> The [`cli` service](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L95) has a [`profile`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L106) because it should be run on demand when it is required to execute some specific Magento commands.

### [docker-compose.dev.yml](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.dev.yml)
One customization important to notice for development environments is that the [MailHog SMTP server is added](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.dev.yml#L114). That is why [it is configured Traefik](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.dev.yml#L55) to communicate to [it](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.dev.yml#L121).
Also, it is added [file provider support to Traefik](https://doc.traefik.io/traefik/providers/file/). This allows us to define [configuration files inside the `/etc/traefik/file-provider` directory](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.dev.yml#L56) that Traefik will automatically detect to set up its behaviour. Here, it is mounted a [tls.yml configuration file](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/services/traefik/etc/file-provider/tls.yml) to determine where Traefik should look for SSL certificates to establish secure communication (in our case, certificate files will be generated automatically by the `CLI` inside [the `certs/` folder](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/services/traefik/etc/file-provider/tls.yml#L27), taking into consideration a [defined platform URL](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/lib/init/development/configure-host.sh#L61)).

### [docker-compose.prod.yml](https://github.com/d3p1/dockgento/tree/v1.11.4/src/bin/etc/docker-compose.prod.yml)
The most important thing to highlight for this file is the use of [Trafik Let's Encrypt feature](https://doc.traefik.io/traefik/https/acme/) that allows the automatic SSL certificates creation for [detected domains](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.yml#L51). They are stored in the [`acme.json`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.prod.yml#L19) file that should be [mounted](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.prod.yml#L16) to avoid generating already generated certificates.
