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
export SCRIPT_DB_DUMP=""
export SCRIPT_COMPOSE_PROFILES=""
```

Then, I can initialize the environment using the command:

```shell
dockgento init
```

Finally, to install a new Magento platform, I can run the following command:

```shell
dockgento mage-install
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
export SCRIPT_DB_DUMP=""
export SCRIPT_COMPOSE_PROFILES="cron"
```

Then, I can initialize the environment using the command:

```shell
dockgento init
```

Finally, to install a new Magento platform, I can run the following command:

```shell
dockgento mage-install
```

I should now be able to access the platform at `https://magento.live/`.

> [!NOTE]
> The environment can be managed like any other [Docker Compose](https://docs.docker.com/compose/) environment.
