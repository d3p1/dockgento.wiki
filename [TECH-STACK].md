## [INTRODUCTION]

This document provides an overview of the technologies and configurations implemented by the [Docker environment](https://docs.docker.com/compose/) created using this CLI tool. It aims to offer a concise yet comprehensive understanding of its tech stack and additional components.

## [BASICS]

The CLI tool sets up a [Docker environment](https://docs.docker.com/compose/) tailored for running Magento. It incorporates [Magento's recommended technologies and configurations](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/system-requirements), including:

- Nginx
- PHP
- MariaDB
- Redis
- Varnish
- Elasticsearch/OpenSearch
- RabbitMQ

Additionally, the environment includes two auxiliary services crucial for development and production workflows.

## [TRAEFIK: SSL TERMINATION & CERTIFICATES]

[Traefik](https://doc.traefik.io/traefik/) is implemented as a reverse proxy sitting atop the Magento tech stack. It manages SSL termination, directing traffic to Varnish for further processing in line with Magento's architecture.

For production environments, Traefik simplifies SSL certificate generation through its [ACME integration](https://doc.traefik.io/traefik/https/acme/). It uses [Let's Encrypt](https://letsencrypt.org/) by default, with configurations managed via [Docker Compose labels and environment variables](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.prod.yml#L18).

In development environments, SSL certificates are generated using [mkcert](https://github.com/FiloSottile/mkcert). T[hese certificates are then registered in Traefik using its file provider settings](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L37), ensuring a smooth local development experience.

## [MAILHOG: DEVELOPMENT SMTP SERVICE]

[MailHog](https://github.com/mailhog/MailHog) is used as the [SMTP server for development environments](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.dev.yml#L73). It captures outgoing emails, offering a user-friendly web dashboard to review and validate sent messages without the need for external mail services. This ensures reliable testing of Magento's email functionalities during development.