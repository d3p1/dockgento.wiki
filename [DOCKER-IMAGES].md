## [INTRODUCTION]

This repository also stores the docker images used for the project. They can be found in [`src/images`](https://github.com/d3p1/dockgento/tree/main/src/images).

Most of the images are based on [Magento Docker cloud images](https://github.com/magento/magento-cloud-docker). In most of the cases, just a `healthcheck` script was added. This was because of my personal taste that does not like having to create or populate a Docker compose file with distracted `healthcheck` instructions.

The main idea of this document is to mention relevant information about some images that could be useful having into account if some customization could be required.

## [IMAGES]

The relevant images to mention are:

### [d3p1/magento-nginx](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)

It is used the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile). This image has [an interesting approach to replacing specific environment variables on startup](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/docker-entrypoint.sh#L9). In this way, for example, [it is possible to define how to manage Xdebug requests](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/nginx.conf#L32). In this project image, [the default Xdebug host is set to `fpm`](https://github.com/d3p1/dockgento/blob/main/src/images/nginx/1.24/Dockerfile#L22), because [this is the name of our service that runs `PHP-FPM`](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L44).

### [d3p1/magento-php](https://github.com/d3p1/dockgento/tree/main/src/images/php)

This image has different versions:

- CLI: This image is based in Magento Docker Cloud image. One interisting aspect of this image is that its setup Magento Composer credentials on startup, so you can define the, using environment variables. The image of this project is focused on CLI commands required to manage a Magento installation, setup and deploy. It has custom script to encapsulate these tasks. The init script works as an entry point, and received a param to define if it is required to install (install script) a Magento plataform or to setup (setup script) an already installed to work with this new environment. Then, it is run the commonly deploy script.
The install script runs the Magento installation but also configures the Varnish (configure-varnish script) and the SMPT service (configure-smtp script)
The setup script, sets the respctive configuration setting to enable the platform to work with this environment.
The cron script, install the Magento cron (if it is not already installed), but also runs the cron in the foreground to avoid container exists. That is why there is an [optional service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L108) to enable and execute the Magento cron (sometimes, it may not be required for the project for some reasons)

- FPM: Handles PHP requests. It is added a custom Xdebug configuration so this service connect to an IDE running in the host machine.

- FPM Dev: Its main porpouse was to work as a Development Container. That is why it is installed Composer and other useful development tools in it. Also, that is why Xdebug connects to localhost in this container, instead of the host machine.