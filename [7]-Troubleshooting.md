## Introduction

This section provides a series of troubleshooting solutions aimed at helping users fix problems that they might encounter.

## Issues & Solutions

These were some errors encountered while using this tool:

### Error during [`docker` rootless mode](https://docs.docker.com/engine/security/rootless/) configuration

Different types of error were dispatched while the tool was configuring [`docker` in rootless mode](https://docs.docker.com/engine/security/rootless/) (on `dockgento init` for production environments). This was caused by the following known issues:

- https://github.com/docker/docs/issues/14491

- https://unix.stackexchange.com/questions/587674/systemd-not-detected-dockerd-daemon-needs-to-be-started-manually

It is recommended to avoid switching to a specific user using `sudo` and `su` before executing `dockgento init` for production environments.

### Error during SSL certificate generation

The following error was thrown when Traefik was trying to generate the SSL certificates:

```
Unable to obtain ACME certificate for domains \"<domain>,www.<domain>\": unable to generate a certificate for the domains [<domain> www.<domain>]: error: one or more domains had a problem:\n[www.<domain>] acme: error: 400 :: urn:ietf:params:acme:error:dns :: DNS problem: NXDOMAIN looking up A for www.<domain> - check that a DNS record exists for this domain; DNS problem: NXDOMAIN looking up AAAA for www.<domain> - check that a DNS record exists for this domain\n" ACME CA="https://acme-v02.api.letsencrypt.org/directory" routerName=https-magento@docker rule="Host(`<domain>`) || Host(`www.<domain>`)" providerName=le-http.acme
```

The problem was caused because there was no `CNAME` record that points `www.<domain>` to `<domain>`. It was created a new one and the problem was solved.

### Permission denied ... `/var/run/docker.sock`

When you execute `dockgento init` for development environments and then try to run `dockgento init mage-install` or `dockgento init mage-setup`, you could receive a permission denied message related to the `/var/run/docker.sock`. This is caused because the script [adds your current user to the `docker` group](https://github.com/d3p1/dockgento/blob/v1.11.4/src/bin/lib/utils/docker/configure.sh#L20), but it is required to log out and log in so that the user groups are refreshed. For now, [there was not found a cleaner way to implement this group refresh logic](https://superuser.com/questions/272061/reload-a-linux-users-group-assignments-without-logging-out) inside the script, and that is why it is required this log out/log in workaround.