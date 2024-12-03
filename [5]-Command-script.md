## Introduction

The main idea of this document is to explain how this tool is structured and how it works.

## The `.dockgento_profile` file

To use this tool, you should have a `.dockgento_profile` in the current folder where this tool is executed.
This file helps to define environment variables that will adjust how the environment should be generated.
The idea is that the `.dockgento_profile` file will have environment variables that should be defined manually by the user, and the script will generate other environment variables from current host information (like number of CPUs or available RAM).
Then, all the environments variables (the ones defined by the user in the `.dockgento_profile` file, and the ones created by the script) are used to generate the `.env` files that the Docker Compose environment will use to define how the services work and how the applications that run inside these services behave.

> [!NOTE]
> The environment variables defined in the `.dockgento_profile` file and the ones created by the script, use the `SCRIPT_` prefix. This allow us to difference them from other ones, like the ones used in the `.env` files that have the `BASE_` prefix, and the ones used in the `cli` service, that have a `MAGENTO_` prefix.

## Commands

This tool has several commands:

### `dockgento init <environment>`
This is the most important command because it will configure the host machine

### `dockgento mage-install`

### `dockgento mage-setup`


The init script required "development" or "production" param. It is installed host dependencies (for now, just docker). It is configured host (for development, configure docker with sudo, generate locally trusted SSL certificates, add domain to hosts | for production: docker in rootless mode, search engine host configuration and it is created acme file to store Lets Encrypt certificates), It is configured services (random credentials and it is defined host parameters for services like defining 50% ram por JVM heap size or number of CPUs for Nginx workers) and it is generated the Docker Compose files (it is created .env file used by Docker Compose with environment variables defined in this process. Remember that the .env file defines environment variables that are used in the Docker Compose files and the env_files defines environment variables used in the containers - it is deployed docker compsoe files).

The mage-install script execute the cli service and its init script for installation.

The mage-setup script executes the cli service and its init script for setup. It must receive a DB dump path so it is deployed.

-- *Explain how the `dockgento` script works (the use of the environment variables, `envsubst` command, `.dockgento_profile` file, etc.)* 

-- *Explain the it is possible to use just `docker compose up -d` because it is used the environment variable `COMPOSE_FILE` inside the `.env` to the define the respective `Docker Compose` files to use taking into consideration the environment defined*

You must have a user with `sudo` privileges. This is required because the script [installs `docker`](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/install-dependencies.sh#L29), [installs `mkcert`](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/development/install-dependencies.sh#L30) (for development environments), [updates the `/etc/hosts` file](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/development/configure-host.sh#L76) (for development environments), [configures `docker` in rootless mode](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/production/configure-host.sh#L44) (for production environments), etc.
