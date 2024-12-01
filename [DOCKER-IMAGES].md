## [INTRODUCTION]

This repository also stores the [Docker images](https://github.com/d3p1/dockgento/tree/main/src/images) used for the project. Most of these images are based on the [Magento Cloud Docker images](https://github.com/magento/magento-cloud-docker). In most of the cases, just a `healthcheck` script was added. This was because of my personal taste that does not like having to create or populate a Docker compose file with distracted `healthcheck` instructions.

Now, I would like to mention relevant information about some images that could be useful having into account if some customization could be required.

## [IMAGES]

The relevant images to mention are:

### [[D3P1/MAGENTO-PHP]](https://github.com/d3p1/dockgento/tree/main/src/images/php)

This image has different versions:

- CLI: This image is based on the Magento Cloud Docker image. One interisting aspect of this image is that its setup Magento Composer credentials on startup, so you can define them using environment variables. The image of this project implements custom CLI commands to manage a Magento installation, setup and deployment. 
-- The init script works as an entry point, and received a param to define if it is required to install (install script) a Magento platform or to setup (setup script) an already installed to work with this new environment. Then, it is run the commonly deploy script.
-- The install script runs the Magento installation but also configures the Varnish (configure-varnish script) and the SMPT service (configure-smtp script).
-- The setup script, sets the respctive configuration setting to enable the platform to work with this environment (configure Redis, Varnish, etc.).
-- There is a cron script that installs the Magento cron (if it is not already installed), but also runs the cron in the foreground to avoid container exists. That is why there is an [optional service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L108) to enable and execute the Magento cron (sometimes, it may not be required for the project for some reasons)

- FPM: This image is based on the Magento Cloud Docker image. It is added a custom Xdebug configuration so this service connect to an IDE running in the host machine.

- FPM Dev: Its main porpouse was to work as a Development Container. That is why it is installed Composer and other useful development tools in it. Also, that is why Xdebug connects to localhost in this container, instead of the host machine.

The main idea is to use the service that uses the CLI image to run commonly use Magento commands, while the FPM image will handle the PHP requests and redirect them to our IDE to inspect them.
If it is desired to use a Development Container approach then, we can connect our IDE to the FPM Dev container and run everything we need in it.

### [[D3P1/MAGENTO-NGINX]](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)

It is used the [Magento Cloud Docker image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile) as the base image. This image has [an interesting approach to replacing specific environment variables on startup](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/docker-entrypoint.sh#L9). In this way, for example, [it is possible to define how to manage Xdebug requests](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/nginx.conf#L32). In this project image, [the default Xdebug host is set to `fpm`](https://github.com/d3p1/dockgento/blob/main/src/images/nginx/1.24/Dockerfile#L22), because [this is the name of our service that runs `PHP-FPM`](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L44).