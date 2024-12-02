## Introduction

The main idea of this document is to provide common errors and solutions during the use of this tool.

## Error & Solutions

> [!IMPORTANT]
> Avoid switching to a specific user using `sudo` and `su` before executing `dockgento init production`. This caused a known error while configuring `docker` in rootless mode:
> - https://github.com/docker/docs/issues/14491
> - https://unix.stackexchange.com/questions/587674/systemd-not-detected-dockerd-daemon-needs-to-be-started-manually

> [!IMPORTANT]
> To avoid the following error when the traefik service is generating the SSL certificates, remember to create a `CNAME` record with `www.{SCRIPT_DOMAIN}`:
> `Unable to obtain ACME certificate for domains \"docky.binacommerce.com,www.docky.binacommerce.com\": unable to generate a certificate for the domains [docky.binacommerce.com www.docky.binacommerce.com]: error: one or more domains had a problem:\n[www.docky.binacommerce.com] acme: error: 400 :: urn:ietf:params:acme:error:dns :: DNS problem: NXDOMAIN looking up A for www.docky.binacommerce.com - check that a DNS record exists for this domain; DNS problem: NXDOMAIN looking up AAAA for www.docky.binacommerce.com - check that a DNS record exists for this domain\n" ACME CA="https://acme-v02.api.letsencrypt.org/directory" routerName=https-magento@docker rule="Host(`docky.binacommerce.com`) || Host(`www.docky.binacommerce.com`)" providerName=le-http.acme`
