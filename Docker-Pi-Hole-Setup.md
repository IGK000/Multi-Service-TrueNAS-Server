# Pi-hole – TrueNAS SCALE (Docker)

## Overview

Deployed Pi-hole as a Docker container on my TrueNAS server to provide network-wide DNS filtering and ad blocking.

The deployment uses Docker Compose with persistent storage, custom port mappings, and automatic container restart settings.

Pi-hole was deployed on TrueNAS instead of the Raspberry Pi to keep these responsibilities separate.

My Raspberry Pi is also located in the basement, where accidental disconnection of its power or network cables is a possibility and has happened before.

This also keeps the Raspberry Pi focused on NVR traffic while TrueNAS provides centralized storage and network services.

## Deployment

- **Platform:** TrueNAS
- **Container image:** `pihole/pihole:latest`
- **Deployment:** Docker Compose
- **Network:** Docker bridge
- **Configuration directory example:** `/mnt/Your_Storage/DockerStacks/pihole/`
- **Persistent data example:** `/mnt/Your_Storage/DockerStacks/pihole/etc-pihole/`
For the official installation instructions and Docker configuration, see:

[Official Pi-hole Docker GitHub Repository](https://github.com/pi-hole/docker-pi-hole)

## TrueNAS-Specific Configuration

Several adjustments were needed to get Pi-hole running properly on my TrueNAS installation.

| Setting | Configuration |
|---|---|
| Web interface HTTP | 81 → 80 |
| Web interface HTTPS | 444 → 443 |
| DNS listening mode | ALL |
| Network | Bridge |
| Restart policy | unless-stopped |

### Additional configuration

- Changed the web interface ports to avoid conflicts with the TrueNAS admin panel.
- Set `FTLCONF_dns_listeningMode` to `ALL` because the container uses Docker bridge networking.
- Added persistent bind mounting with `./etc-pihole:/etc/pihole` to preserve configuration and databases.
- Added container capabilities:
  - `NET_ADMIN`
  - `SYS_TIME`
  - `SYS_NICE`
- Configured the container to restart automatically unless manually stopped.
- Configured Docker/containerd startup services for boot persistence with `sudo systemctl enable docker` and `sudo systemctl enable containerd`


## Adlists / Blocklists

The following blocklists were added to Pi-hole:

1. **StevenBlack Unified Hosts**
   - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts

2. **OISD Big**
   - https://big.oisd.nl/

3. **HaGeZi Multi**
   - https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/multi.txt

4. **HaGeZi Threat Intelligence Feeds (TIF)**
   - https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/tif.txt

5. **HaGeZi Pop-Up Ads**
   - https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/popupads.txt

## Result

Pi-hole is deployed directly on TrueNAS through Docker, providing DNS filtering without requiring a separate Raspberry Pi installation and using block lists that shouldn't break websites.

The deployment keeps its configuration persistent, uses custom web interface ports, and is configured to restart automatically.
