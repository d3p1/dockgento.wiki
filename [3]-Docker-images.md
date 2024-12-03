## Introduction

This repository also contains the [Docker images](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images) used in the project. Most of these images are based on the [Magento Cloud Docker images](https://github.com/magento/magento-cloud-docker), with minimal modifications. In most cases, a `healthcheck` script was added. This was a design choice to avoid cluttering Docker Compose files with potentially distracting `healthcheck` configurations.

Below, you’ll find relevant information about specific images, which could be helpful if customization is needed.

## Images

The relevant images to mention are:

### [d3p1/magento-php](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php)

This image has multiple versions:

#### [CLI](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli)

Based on the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/cli/Dockerfile) that has interesting features such as [automatic setup of Magento Composer credentials using environment variables](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/cli/docker-entrypoint.sh#L31), or [enable extensions defined in the `PHP_EXTENSIONS` environment variable](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/cli/docker-entrypoint.sh#L17) (this is useful to enable/disable OPcache or Xdebug for development and production environments). It included custom commands to manage Magento installations, setup, and deployment:

- **[`init`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/init) script:** Acts as an entry point. It accepts a parameter to determine whether to install a new Magento platform ([`install`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/install) script) or configure an existing installation ([`setup`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/setup) script) to work in the new environment. Afterward, it executes the [`deploy`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/deploy) script.

- **[`install`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/install) script:** Installs Magento, configures Varnish ([`configure-varnish`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/configure-varnish) script), and sets up the SMTP service ([`configure-smtp`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/configure-smtp) script).

- **[`setup`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/setup) script:** Configures environment-specific settings, such as Redis, Varnish, and others, to ensure Magento operates seamlessly within the containerized environment.

- **[`cron`](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-cli/bin/run-cron) script:** Ensures Magento's cron is installed (if not already present) and runs the cron in the foreground to prevent the container from exiting.

#### [FPM](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-fpm)

This version also uses the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/fpm/Dockerfile) as its base. This base image also has the possibility to [enable extensions defined in the `PHP_EXTENSIONS` environment variable](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/fpm/docker-entrypoint.sh#L13) (that is useful to enable/disable OPcache or Xdebug for development and production environments). The project image includes a [custom Xdebug configuration that connects to an IDE running on the host machine](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/7.3-fpm/Dockerfile#L40).

#### [FPM for Development Containers](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/php/8.1-fpm-dev)

Designed specifically for use as a Development Container, this version comes with Composer and additional development tools pre-installed. Unlike the standard FPM image, Xdebug in this container is configured to connect to localhost, enabling local development workflows.

### [d3p1/magento-nginx](https://github.com/d3p1/dockgento/tree/v1.11.4/src/images/nginx)

It is used the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile) as the base image. This image has [an interesting approach to replacing specific environment variables on startup](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/docker-entrypoint.sh#L9). In this way, for example, [it is possible to define how to manage Xdebug requests](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/nginx.conf#L32). The [default Xdebug host is set to `fpm_xdebug`](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile#L4), and that is why our [PHP-FPM service with Xdebug feature enabled is called like this](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/docker-compose.dev.yml#L70).