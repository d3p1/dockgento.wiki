## [INTRODUCTION]

This repository also stores the docker images used for the project. They can be found in [`src/images`](https://github.com/d3p1/dockgento/tree/main/src/images).

Most of the images are based on [Magento Docker cloud images](https://github.com/magento/magento-cloud-docker). In most of the cases, just a `healthcheck` script was added. This was because of my personal taste that does not like having to create or populate a Docker compose file with distracted `healthcheck` instructions.

The main idea of this document is to mention relevant information about some images that could be useful having into account if some customization could be required.

## [IMAGES]
The relevant images to mention are:

### [d3p1/magento-nginx](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)
It is used the [Magento official image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile). It is added an environment variable to define [the name of the host to redirect FPM request for debug porpouse](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/xdebug-upstream.conf#L2) as [`fpm_dev`](https://github.com/d3p1/dockgento/blob/main/src/images/nginx/1.24/Dockerfile#L22). That is why it is used this name in the [Docker Compose file for development environments](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L49).
Mention how cloud magento image works and how it is set XDEBUG_HOST to `fmp_dev` to match Docker Compose environment.

### [d3p1/magento-php](https://github.com/d3p1/dockgento/tree/main/src/images/php)
It has a CLI version, and FPM version and FPM version for debug porpouse.
The CLI version has scripts to init, install, setup, deploy, run cron, configure varnish and configure SMTP. All the environment variables that are used to setup Magento, are prefixed by `MAGENTO_` to difference them from others.
The init script received a param to define if it is required to install (install script) a Magento plataform or to setup (setup script) an already installed to work with this new environment. Then, it is run the commonly deploy script.
The install script runs the Magento installation but also configures the Varnish (configure-varnish script) and the SMPT service (configure-smtp script)
The setup script, sets the respctive configuration setting to enable the platform to work with this environment.
The cron script, install the Magento cron (if it is not already installed), but also runs the cron in the foreground to avoid container exists. That is why there is an [optional service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L108) to enable and execute the Magento cron (sometimes, it may not be required for the project for some reasons)
The FPM image version, also enabled Xdebug to be able to debug container. The XDEBUG will connect to IDE in localhost. But XDEBUG will not be enabled by default. It is added a HEALTHCHECK.
The FPM Dev image has composer (it is configured with Magento crendentials in entrypoint) and other useful CLI utilities. Xdebug is configured to connect to an IDE that lives in the container (intended to use in Dev Containers). Xdebug is enabled by default. It is added Magento cache clean watcher. [Check Magento Cloud base image to check how extensions are enabled](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/8.2-fpm/docker-entrypoint.sh#L13).
FPM-DEV will be used just as a dev container. If dev container is not used, then use the FPM and CLI services to execute commands and debug them and debug application.