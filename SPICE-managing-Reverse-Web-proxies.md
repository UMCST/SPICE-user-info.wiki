Options:
1) Traefik
Simple configuration
Can run with binary or official docker image
Release binaries: https://github.com/traefik/traefik/releases

2) nginx


**Traefik configuration on revwebproxy0.dcp.spicelab.org**

binary in: /opt/traefik/
Default configs location: /etc/traefik/
Service unit: /etc/systemd/system/traefik.service

Proxy URLs config: /etc/traefik/provider.yaml

Updating traefik binary via wget latest release
tar -xf release.tar.gz

Consider what the reverse web proxy can reach. nmap helps