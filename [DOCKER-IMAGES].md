This repository also store the docker images used for the project. They can be found in [`src/images`](https://github.com/d3p1/dockgento/tree/main/src/images).

All images are based in [Magento Docker cloud images](https://github.com/magento/magento-cloud-docker). Most of them were implemente just to add a health check script to them (just because of my personal taste that does not like having to create or populate a Docker compose file with distracted healthcheck instructions).

I will give brief notes about each image:

[d3p1/magento-elasticsearch](https://github.com/d3p1/dockgento/tree/main/src/images/elasticsearch)
It has [healthcheck from its parent image](https://github.com/magento/magento-cloud-docker/blob/develop/images/elasticsearch/7.11/Dockerfile#L19). 
It is added a ES_JAVA_OPTS environment variable with a default value of 1G for min and max for the JVM heap size.
It is added bootstrap.memory_lock=true to disable memory swapping as [it is recommended by Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#_disable_swapping). This should be mixed with the ulimits memlock set to -1, [but this was causing issues with the rootless mode execution](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/services/search/elasticsearch/docker-compose.yml#L7). There is the following [issue](https://github.com/d3p1/dockgento/issues/11) to proceed with its fix.
[Elasticsearch recommended to set the heap size manually instead of using the environment variable approach](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#docker-set-heap-size), but I think that this way of setting a default heap size should be ok.


[d3p1/magento-opensearch](https://github.com/d3p1/dockgento/tree/main/src/images/opensearch)
It has [healthcheck from its parent image](https://github.com/magento/magento-cloud-docker/blob/develop/images/opensearch/2.5/Dockerfile#L17). 
It is added a ES_JAVA_OPTS environment variable with a default value of 1G for min and max for the JVM heap size.
It is added bootstrap.memory_lock=true to disable memory swapping as [it is recommended by Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#_disable_swapping). This should be mixed with the ulimits memlock set to -1, [but this was causing issues with the rootless mode execution](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/services/search/elasticsearch/docker-compose.yml#L7). There is the following [issue](https://github.com/d3p1/dockgento/issues/11) to proceed with its fix.

[d3p1/magento-nginx](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)
It is used the [Magento official image](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/Dockerfile). It is added an environment variable to define [the name of the host to redirect FPM request for debug porpouse](https://github.com/magento/magento-cloud-docker/blob/develop/images/nginx/1.24/etc/xdebug-upstream.conf#L2) as [`fpm_dev`](https://github.com/d3p1/dockgento/blob/main/src/images/nginx/1.24/Dockerfile#L22). That is why it is used this name in the [Docker Compose file for development environments](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L49).

[d3p1/magento-mariadb](https://github.com/d3p1/dockgento/tree/main/src/images/mariadb)
It is based in [MariaDB official image](https://hub.docker.com/_/mariadb) and it is just added a healthcheck.

[d3p1/magento-php](https://github.com/d3p1/dockgento/tree/main/src/images/php)
It has a CLI version, and FPM version and FPM version for debug porpouse.
The CLI version has scripts to init, install, setup, deploy, run cron, configure varnish and configure SMTP. All the environment variables that are used to setup Magento, are prefixed by `MAGENTO_` to difference them from others.
The init script received a param to define if it is required to install (install script) a Magento plataform or to setup (setup script) an already installed to work with this new environment. Then, it is run the commonly deploy script.
The install script runs the Magento installation but also configures the Varnish (configure-varnish script) and the SMPT service (configure-smtp script)
The setup script, sets the respctive configuration setting to enable the platform to work with this environment.
The cron script, install the Magento cron (if it is not already installed), but also runs the cron in the foreground to avoid container exists. That is why there is an [optional service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.yml#L108) to enable and execute the Magento cron (sometimes, it may not be required for the project for some reasons)
The FPM image version, also enabled Xdebug to be able to debug container. The XDEBUG will connect to IDE in localhost. But XDEBUG will not be enabled by default. It is added a HEALTHCHECK.
The FPM Dev image has composer (it is configured with Magento crendentials in entrypoint) and other useful CLI utilities. Xdebug is configured to connect to an IDE that lives in the container (intended to use in Dev Containers). Xdebug is enabled by default. It is added Magento cache clean watcher. [Check Magento Cloud base image to check how extensions are enabled](https://github.com/magento/magento-cloud-docker/blob/develop/images/php/8.2-fpm/docker-entrypoint.sh#L13).
FPM-DEV will be used just as a dev container. If dev container is not used, then use the FPM and CLI services to execute commands and debug them and debug application.

[d3p1/magento-varnish](https://github.com/d3p1/dockgento/tree/main/src/images/varnish)
It is used [Magento official image](https://github.com/magento/magento-cloud-docker/blob/develop/images/varnish/7.1.1/Dockerfile) that uses Magento recommended configurarion, and it is added a healthcheck.

[d3p1/magento-traefik](https://github.com/d3p1/dockgento/tree/main/src/images/traefik).
It is used as a reverse proxy for SSL termination for development and production environments. It is added a healthcheck.

[d3p1/magento-redis](https://github.com/d3p1/dockgento/tree/main/src/images/redis)
It is based in [Redis official image](https://hub.docker.com/_/redis) and it is just added a healthchek.

[d3p1/magento-rabbitmq](https://github.com/d3p1/dockgento/tree/main/src/images/rabbitmq)
This is based in [RabbitMQ official image](https://hub.docker.com/_/rabbitmq) and it is just added a healthcheck.
Magento does not have a RabbitMQ image.

[d3p1/magento-mailhog](https://github.com/d3p1/dockgento/tree/main/src/images/mailhog)
It is used just for development environments as an SMPT service.