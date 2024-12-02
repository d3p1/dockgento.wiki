## Introduction

This section provides a series of troubleshooting solutions aimed at helping users fix problems that might encounter.

## Issues & Solutions

These were some errors encountered while using this tool:

### Error during [`docker` rootless mode](https://docs.docker.com/engine/security/rootless/) configuration

Different types of error were dispatched while the tool were configuring [`docker` in rootless mode](https://docs.docker.com/engine/security/rootless/) (on `dockgento init production`). This was caused by the following known issues:

- https://github.com/docker/docs/issues/14491

- https://unix.stackexchange.com/questions/587674/systemd-not-detected-dockerd-daemon-needs-to-be-started-manually

It is recommended to avoid switching to a specific user using `sudo` and `su` before executing `dockgento init production`

### Error during SSL certificate generation

The following error was thrown when Traefik was trying to generate the SSL certificates:

```
Unable to obtain ACME certificate for domains \"<domain>,www.<domain>\": unable to generate a certificate for the domains [<domain> www.<domain>]: error: one or more domains had a problem:\n[www.<domain>] acme: error: 400 :: urn:ietf:params:acme:error:dns :: DNS problem: NXDOMAIN looking up A for www.<domain> - check that a DNS record exists for this domain; DNS problem: NXDOMAIN looking up AAAA for www.<domain> - check that a DNS record exists for this domain\n" ACME CA="https://acme-v02.api.letsencrypt.org/directory" routerName=https-magento@docker rule="Host(`<domain>`) || Host(`www.<domain>`)" providerName=le-http.acme
```

The problem was caused because there was no `CNAME` record that points `www.<domain>` to `<domain>`. It was created a new one and the problem was solved.