# k3s-manifests

Kubernetes manifests for my home cluster, which runs [k3s](https://k3s.io) on Raspberry Pi.

## What runs on it

| Directory | What it is |
|---|---|
| [`wordpress/`](wordpress), [`mysql/`](mysql) | A public WordPress site and its database |
| [`media/`](media) | Plex and Jellyfin, sharing the same media volumes |
| [`pihole/`](pihole) | Pi-hole for network-wide ad blocking, with Unbound as its DNS resolver |
| [`ollama/`](ollama) | Ollama and Open WebUI, for running language models locally |
| [`postgres/`](postgres) | PostgreSQL |
| [`metallb/`](metallb) | Gives services an IP address on the home network |
| [`ingress-nginx/`](ingress-nginx) | Routes HTTP traffic to the right service |
| [`cert-manager/`](cert-manager) | Issues Let's Encrypt certificates |

## How it fits together

- **The ingress sits behind Cloudflare.** It only accepts connections from Cloudflare's address ranges and the home network, so web requests can't bypass Cloudflare by going straight to the home IP address.
- **Certificates are automatic.** cert-manager proves domain ownership through Cloudflare DNS, then issues and renews them.
- **Ollama is kept off the internet.** A network policy only lets its pods connect to addresses inside the cluster.
- **Data stays on local disks.** Persistent volumes point to an SSD or hard drive attached to a node.

## Setting it up

These files describe my own network, so change the IP addresses, hostnames, node names and disk paths before using them.

k3s comes with its own ingress controller and load balancer. Install it with `--disable traefik --disable servicelb` so they don't conflict with ingress-nginx and MetalLB.

1. Install the three cluster add-ons with the commands in [`metallb/setup.md`](metallb/setup.md), [`ingress-nginx/README.md`](ingress-nginx/README.md) and [`cert-manager/setup.md`](cert-manager/setup.md).
2. Create the secrets listed below.
3. Configure the add-ons:

   ```bash
   kubectl apply -f metallb/ -f ingress-nginx/ -f cert-manager/
   ```

4. For each app, create the namespace first and then everything else:

   ```bash
   kubectl apply -f mysql/mysql-ns.yaml
   kubectl apply -R -f mysql/
   ```

## Secrets

No secret values are stored in this repo. The manifests expect these to exist already:

| Secret | Namespace | Contains |
|---|---|---|
| `cloudflare-api-token-secret` | `cert-manager` | `api-token` |
| `pihole-secret` | `pihole` | `password` |
| `plex-secret` | `media` | `claim` |
| `mysql-secret` | `mysql` | Environment variables for the MySQL image |
| `postgres-secret` | `postgres` | Environment variables for the PostgreSQL image |
| `wordpress-secret` | `wordpress` | Environment variables for the WordPress image |
