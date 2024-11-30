This repository also store the docker images used for the project. They can be found in [`src/images`](https://github.com/d3p1/dockgento/tree/main/src/images).

All images are based in [Magento Docker cloud images](https://github.com/magento/magento-cloud-docker). Most of them were implemente just to add a health check script to them (just because of my personal taste that does not like having to create or populate a Docker compose file with distracted healthcheck instructions).

I will give brief notes about each image:

[d3p1/magento-elasticsearch](https://github.com/d3p1/dockgento/tree/main/src/images/elasticsearch)
It has [healthcheck by its parent image](https://github.com/magento/magento-cloud-docker/blob/develop/images/elasticsearch/7.11/Dockerfile#L19). 
It is added a ES_JAVA_OPTS environment variable with a default value of 1G for min and max for the JVM heap size.
It is added bootstrap.memory_lock=true to disable memory swapping as [it is recommended by Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#_disable_swapping). This should be mixed with the ulimits memlock set to -1, [but this was causing issues with the rootless mode execution](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/services/search/elasticsearch/docker-compose.yml#L7). There is the following [issue](https://github.com/d3p1/dockgento/issues/11) to proceed with its fix.
[Elasticsearch recommended to set the heap size manually instead of using the environment variable approach](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#docker-set-heap-size), but I think that this way of setting a default heap size should be ok.


[d3p1/magento-opensearch](https://github.com/d3p1/dockgento/tree/main/src/images/opensearch)

[d3p1/magento-nginx](https://github.com/d3p1/dockgento/tree/main/src/images/nginx)

[d3p1/magento-mariadb](https://github.com/d3p1/dockgento/tree/main/src/images/mariadb)

[d3p1/magento-php](https://github.com/d3p1/dockgento/tree/main/src/images/php)

[d3p1/magento-varnish](https://github.com/d3p1/dockgento/tree/main/src/images/varnish)

[d3p1/magento-traefik](https://github.com/d3p1/dockgento/tree/main/src/images/traefik)

[d3p1/magento-redis](https://github.com/d3p1/dockgento/tree/main/src/images/redis)

[d3p1/magento-rabbitmq](https://github.com/d3p1/dockgento/tree/main/src/images/rabbitmq)

[d3p1/magento-mailhog](https://github.com/d3p1/dockgento/tree/main/src/images/mailhog)