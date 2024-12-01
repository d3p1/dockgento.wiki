## [INTRODUCTION]

This repository also contains the [Docker images](https://github.com/d3p1/dockgento/tree/main/src/images) used in the project. Most of these images are based on the [Magento Cloud Docker images](https://github.com/magento/magento-cloud-docker), with minimal modifications. In most cases, a `healthcheck` script was added. This was a design choice to avoid cluttering Docker Compose files with potentially distracting `healthcheck` configurations.

Below, you’ll find relevant information about specific images, which could be helpful if customization is needed.

## [IMAGES]

The relevant images to mention are:

### [[D3P1/MAGENTO-PHP]](https://github.com/d3p1/dockgento/tree/main/src/images/php)

This image has multiple versions:

#### [[CLI]](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli)

Based on the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/cli/Dockerfile) that has interesting features such as [automatic setup of Magento Composer credentials using environment variables](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/cli/docker-entrypoint.sh#L31). It included custom commands to manage Magento installations, setup, and deployment:

- **[`init`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/init) script:** Acts as an entry point. It accepts a parameter to determine whether to install a new Magento platform ([`install`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/install) script) or configure an existing installation ([`setup`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/setup) script) to work in the new environment. Afterward, it executes the [`deploy`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/deploy) script.

- **[`install`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/install) script:** Installs Magento, configures Varnish ([`configure-varnish`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/configure-varnish) script), and sets up the SMTP service ([`configure-smtp`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/configure-smtp) script).

- **[`setup`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/setup) script:** Configures environment-specific settings, such as Redis, Varnish, and others, to ensure Magento operates seamlessly within the containerized environment.

- **[`cron`](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-cli/bin/run-cron) script:** Ensures Magento's cron is installed (if not already present) and runs the cron in the foreground to prevent the container from exiting.

#### [[FPM]](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-fpm)

This version also uses the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/fpm/Dockerfile) as its base. It includes a [custom Xdebug configuration that connects to an IDE running on the host machine](https://github.com/d3p1/dockgento/blob/main/src/images/php/7.3-fpm/Dockerfile#L40).

#### [[FPM Dev]](https://github.com/d3p1/dockgento/blob/main/src/images/php/8.1-fpm-dev)

Designed specifically for use as a Development Container, this version comes with Composer and additional development tools pre-installed. Unlike the standard FPM image, Xdebug in this container is configured to connect to localhost, enabling local development workflows.

> [!NOTE]
> Intended Use Cases:
> - Use the CLI image’s service to execute Magento CLI commands, manage installations, and perform common tasks.
> - The FPM image processes PHP requests and integrates with your IDE for debugging purposes.
> - If you prefer a Development Container setup, connect your IDE to the FPM Dev container and handle all development tasks directly within it.

### [[D3P1/MAGENTO-NGINX]](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)

It is used the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile) as the base image. This image has [an interesting approach to replacing specific environment variables on startup](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/docker-entrypoint.sh#L9). In this way, for example, [it is possible to define how to manage Xdebug requests](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/nginx.conf#L32). In this project image, [the default Xdebug host is set to `fpm`](https://github.com/d3p1/dockgento/blob/main/src/images/nginx/1.24/Dockerfile#L22), because [this is the name of our service that runs `PHP-FPM`](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L44).