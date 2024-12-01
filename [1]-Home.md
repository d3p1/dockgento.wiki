## What is `dockgento`?

`dockgento` is a `CLI` tool designed to set up a [Docker environment](https://docs.docker.com/compose/) for [Magento](https://business.adobe.com/products/magento/open-source.html):

`dockgento = Docker + Magento`

This command was created to provide a fast and efficient way to set up Magento environments for both development and production purposes. One of its key features is ensuring that the host machine is properly configured to deliver optimal performance. This aspect is critical, as certain services, as certain services, such as [Elasticsearch/OpenSearch, require specific host configurations to function correctly within Docker containers](https://www.elastic.co/guide/en/elasticsearch/reference/7.17/docker.html#docker-prod-prerequisites), or the [`worker_processes` of Nginx that depends on the number of CPU cores](https://nginx.org/en/docs/ngx_core_module.html#worker_processes). Additionally, [configuring Docker in rootless mode](https://docs.docker.com/engine/security/rootless/) for production environments can be challenging, but this tool simplifies the process. For development workflows, `dockgento` also supports [Dev Containers](https://containers.dev/), generating a [pre-configured container that you can easily use for this purpose](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L49).

`dockgento` was inspired by other excellent tools that achieve similar goals, including:

- [Mark Shust's Docker Magento](https://github.com/markshust/docker-magento)
- [Warden](https://docs.warden.dev/environments/magento2.html)

[Mark Shust's Docker Magento](https://github.com/markshust/docker-magento) also provides great video tutorials on configuring your IDE to work seamlessly with Docker. His tutorials help me a lot!

## Index

- [[1] Home](https://github.com/d3p1/dockgento/wiki/%5B1%5D-Home)
- [[2] Tech stack](https://github.com/d3p1/dockgento/wiki/%5B2%5D-Tech-stack)
- [[3] Docker images](https://github.com/d3p1/dockgento/wiki/%5B3%5D-Docker-images)
- [[4] Docker Compose files](https://github.com/d3p1/dockgento/wiki/%5B4%5D-Docker-Compose-files)
- [[5] Command script](https://github.com/d3p1/dockgento/wiki/%5B5%5D-Command-script)
