Has commands dockgento init, dockgento mage-install, dockgento mage-setup.
Requires the file .dockgento_profile in the folder where it is executed. It is defined required environment variables for init, mage-install, mage-setup.
Environment variables prefixes by SCRIPT to diffirence them.

The init script required "development" or "production" param. It is installed host dependencies (for now, just docker). It is configured host (for development, configure docker with sudo, generate locally trusted SSL certificates, add domain to hosts | for production: docker in rootless mode, search engine host configuration and it is created acme file to store Lets Encrypt certificates), It is configured services (random credentials and it is defined host parameters for services like defining 50% ram por JVM heap size or number of CPUs for Nginx workers) and it is generated the Docker Compose files (it is created .env file used by Docker Compose with environment variables defined in this process. Remember that the .env file defines environment variables that are used in the Docker Compose files and the env_files defines environment variables used in the containers - it is deployed docker compsoe files).

The mage-install script execute the cli service and its init script for installation.

The mage-setup script executes the cli service and its init script for setup. It must receive a DB dump path so it is deployed.

-- *How to use `BASE_` host environment variables to update container environment variables*
-- *Document `SCRIPT_` environment variables used to generate env files*
-- *Difference between `BASE_`, `SCRIPT_` and `MAGENTO_` environment variables* 
-- *Explain how the `dockgento` script works (the use of the environment variables, `envsubst` command, `.dockgento_profile` file, etc.)* 

-- *Explain the `.dockgento_profile` file (based in `.bash_profile`) and what each environment variable does (and when it is used - when it is required for certain environment)*

-- *Explain the it is possible to use just `docker compose up -d` because it is used the environment variable `COMPOSE_FILE` inside the `.env` to the define the respective `Docker Compose` files to use taking into consideration the environment defined*

You must have a user with `sudo` privileges. This is required because the script [installs `docker`](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/install-dependencies.sh#L29), [installs `mkcert`](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/development/install-dependencies.sh#L30) (for development environments), [updates the `/etc/hosts` file](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/development/configure-host.sh#L76) (for development environments), [configures `docker` in rootless mode](https://github.com/d3p1/dockgento/blob/main/src/bin/lib/init/production/configure-host.sh#L44) (for production environments), etc.
