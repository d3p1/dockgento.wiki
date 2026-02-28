## Introduction

The main idea of this document is to give examples on how to use this tool to initialize a new project.

## Development example

Assuming `dockgento` is already installed, and I want to create a development site pointing to the domain `magento.test`, the steps are as follows:

In the folder where I want to host the environment files, I need to create a [`.dockgento_profile`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/.dockgento_profile.dev.sample):

```shell
export SCRIPT_MODE="development"
export SCRIPT_USER_EMAIL="d3p1@d3p1.dev"
export SCRIPT_DOMAIN="magento.test"
export SCRIPT_MARIADB_VERSION="10.6"
export SCRIPT_TRAEFIK_VERSION="3.6"
export SCRIPT_PHP_SENDMAIL_PATH="/usr/local/bin/mhsendmail --smtp-addr=mailhog:1025"
export SCRIPT_PHP_VERSION="8.2"
export SCRIPT_SEARCH_SERVICE="elasticsearch"
export SCRIPT_COMPOSER_MAGENTO_USERNAME="<COMPOSER_MAGENTO_USERNAME>"
export SCRIPT_COMPOSER_MAGENTO_PASSWORD="<COMPOSER_MAGENTO_PASSWORD>"
export SCRIPT_MAGENTO_VERSION="2.4.6"
export SCRIPT_MAGENTO_ADMIN_FIRSTNAME="Test Firstname"
export SCRIPT_MAGENTO_ADMIN_LASTNAME="Test Lastname"
export SCRIPT_MAGENTO_ADMIN_USER="test"
export SCRIPT_MAGENTO_ADMIN_PASSWORD="Test123456."
export SCRIPT_DOC_ROOT_DIR="./www"
export SCRIPT_WEB_IMAGE_NAME="d3p1/magento-live"
export SCRIPT_DB_DUMP=""
export SCRIPT_COMPOSE_PROFILES=""
```

Then, I can initialize the environment using the command:

```shell
dockgento init
```

Then, to install a new Magento platform, I can run the following command:

```shell
dockgento mage-install
```

After that, to [generate and copy to the project source code](https://github.com/d3p1/dockgento/blob/v1.21.0/src/bin/lib/mage-configure/configure-services.sh#L60) the [`Dockerfile`](https://github.com/d3p1/dockgento/blob/v1.21.0/src/bin/etc/Dockerfile.prod) that could be used to [build the image of the project for production environments](https://github.com/d3p1/dockgento/blob/v1.21.0/src/bin/etc/docker-compose.prod.yml#L29), I must run the following command:

```shell
dockgento mage-configure
```

Finally, I can start the environment with:

```shell
docker compose up -d
```

I should now be able to access the platform at `https://magento.test/` and the test SMTP server dashboard at `https://magento.test:8025/`.

> [!NOTE]
> The environment can be managed like any other [Docker Compose](https://docs.docker.com/compose/) environment.

## Production example

Assuming `dockgento` is already installed and the `DNS` records are pointing to the live server, I want to create a live site for the domain `magento.live`. The steps are as follows:

In the folder where I want to host the environment files, I need to create a [`.dockgento_profile`](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/etc/.dockgento_profile.prod.sample):

```shell
export SCRIPT_MODE="production"
export SCRIPT_USER_EMAIL="d3p1@d3p1.dev"
export SCRIPT_DOMAIN="magento.live"
export SCRIPT_MARIADB_VERSION="10.6"
export SCRIPT_TRAEFIK_VERSION="3.6"
export SCRIPT_SMTP_HOST=""
export SCRIPT_SMTP_PORT=""
export SCRIPT_PHP_VERSION="8.2"
export SCRIPT_SEARCH_SERVICE="elasticsearch"
export SCRIPT_COMPOSER_MAGENTO_USERNAME="<COMPOSER_MAGENTO_USERNAME>"
export SCRIPT_COMPOSER_MAGENTO_PASSWORD="<COMPOSER_MAGENTO_PASSWORD>"
export SCRIPT_MAGENTO_VERSION="2.4.6"
export SCRIPT_MAGENTO_ADMIN_FIRSTNAME="Cristian Marcelo"
export SCRIPT_MAGENTO_ADMIN_LASTNAME="de Picciotto"
export SCRIPT_MAGENTO_ADMIN_USER="dock"
export SCRIPT_MAGENTO_ADMIN_PASSWORD="StrongPasswordWithAlphanumericCharacters"
export SCRIPT_WEB_IMAGE_NAME="d3p1/magento-live"
export SCRIPT_DB_DUMP=""
export SCRIPT_COMPOSE_PROFILES="cron"
```

Then, I can initialize the environment using the command:

```shell
dockgento init
```

After that, to install a new Magento platform, I can run the following command:

```shell
dockgento mage-install
```

Finally, I can start the environment with:

```shell
RELEASE_ID="<release_id>" docker compose up -d
```

> [!NOTE]
> Replace `<release_id>` with the respective value.

I should now be able to access the platform at `https://magento.live/`.

> [!NOTE]
> This is the case if I want to directly create a Magento store in a production environment.
> For projects under development, a recommended production release approach could be:
> 1. In your local/CI environment, pull latest code from the repository.
> 2. Build the `web` image.
> 3. Push `web` image to the registry.
> 4. In your production environment, execute `RELEASE_ID="<release_id>" docker compose up -d`. Update `<release_id>` with the respective value. Because the [`pull_policy` is set to `always` for the `web` service](https://github.com/d3p1/dockgento/blob/main/src/bin/etc/docker-compose.prod.yml#L28), the latest image will be pulled and used.

> [!NOTE]
> This implementation [creates a volume to share source code between the services `web`, `fpm`, `cli` and `cron`](https://github.com/d3p1/dockgento/blob/v1.22.0/src/bin/etc/docker-compose.prod.yml#L68). This does not follow Docker best practice of being each container a self-contained unit. However, for now, it is considered that this approach has more advantages than creating an image for each service (so each container is a self-contained unit). Sharing the source code with a named volume allows us to avoid having to maintain multiple images for each service. Additionally, it allows us to have a different volume for each release, which could be useful for rollbacks.

> [!NOTE]
> The [named volume](https://github.com/d3p1/dockgento/blob/v1.22.0/src/bin/etc/docker-compose.prod.yml#L68) that shares the source code uses a `RELEASE_ID` so it is created a new one for each release. This is necessary because the new image content of the `web` service will be overridden by old named volume content. This is why we should init this environment with a command similar to: `RELEASE_ID="<release_id>" docker compose up -d`.

> [!NOTE]
> The environment can be managed like any other [Docker Compose](https://docs.docker.com/compose/) environment.
