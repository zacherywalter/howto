# ServerConfig

updated: 12/11/2025

# Tailscale Hardmetal

go here and run commands for your linux version:

https://pkgs.tailscale.com/stable/#ubuntu-noble

looks something like:

```bash
# sudo apt install curl
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.noarmor.gpg | sudo tee /usr/share/keyrings/tailscale-archive-keyring.gpg >/dev/null
curl -fsSL https://pkgs.tailscale.com/stable/ubuntu/jammy.tailscale-keyring.list | sudo tee /etc/apt/sources.list.d/tailscale.list

sudo apt update
sudo apt install tailscale

sudo tailscale up
```

# Docker

(for rpi: [Install Docker Engine on Raspbian | Docker Documentation](https://docs.docker.com/engine/install/raspbian/))

install docker.io and install docker compose manually

```bash
sudo apt install docker.io 
```

## Docker-Compose Manually

[learning docker compose](https://docs.docker.com/compose/gettingstarted/) [how to install docker-composer manually](https://docs.docker.com/compose/install/linux/#install-the-plugin-manually)
[docker compose github](https://github.com/docker/compose/releases)

```bash
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -SL https://github.com/docker/compose/releases/download/v2.40.3/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
```

https://github.com/docker/compose/releases/download/v2.20.3/docker-compose-linux-armv6 for pi?

```bash
# Apply executable permissions to the binary for all users:
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose
```

# ssh-copy-id

```bash
 ssh-copy-id -i ~/.ssh/id_rsa.pub zachery@zacheryserver
```
~/.ssh/config

# Compose Files

- Portainer [portainer compose file](https://bobcares.com/blog/install-portainer-docker-compose/)

- Archive box 

- Immich [immich docker-compose](https://docs.immich.app/install/docker-compose/)

- nextcloud

- homeassistant

- jellyfin [jellyfin docker-compose](https://jellyfin.org/docs/general/installation/container/)
    upload movies according to the [style guide](https://jellyfin.org/docs/general/server/media/movies/)

# Archive Box

[Docker · ArchiveBox/ArchiveBox Wiki · GitHub](https://github.com/ArchiveBox/ArchiveBox/wiki/Docker)

```bash
# create a folder to store your data (can be anywhere)
mkdir -p ~/archivebox/data && cd ~/archivebox

# download the compose file into the directory
curl -fsSL 'https://docker-compose.archivebox.io' > docker-compose.yml
# (shortcut for getting https://raw.githubusercontent.com/ArchiveBox/ArchiveBox/stable/docker-compose.yml)

# initialize your collection and create an admin user for the Web UI (or set ADMIN_USERNAME/ADMIN_PASSWORD env vars)
docker compose run archivebox init
docker compose run archivebox manage createsuperuser
```

To use [Sonic](https://github.com/valeriansaliou/sonic) for improved full-text search, download this config & uncomment the sonic service in `docker-compose.yml`:

```bash
# download the sonic config file into your data folder (e.g. ~/archivebox)
curl -fsSL 'https://raw.githubusercontent.com/ArchiveBox/ArchiveBox/dev/etc/sonic.cfg' > sonic.cfg

# then uncomment the sonic-related sections in docker-compose.yml
nano docker-compose.yml

# to backfill any existing archive data into the search index, run:
docker compose run archivebox update --index-only
```

## Useful Networking Resources

[ip command cheat sheet](https://access.redhat.com/sites/default/files/attachments/rh_ip_command_cheatsheet_1214_jcs_print.pdf):

## how to fstab:

[How to Write or Edit /etc/fstab](https://linuxhint.com/write-edit-etc-fstab/)

https://wiki.ubuntuusers.de/fstab/

```bash
sudo blkid /dev/sdb3
/dev/sdb3: UUID="25jh6g23-werl-3099-3456-2346lk3bkkjb" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="14c8f2b2-03"
```

Add to /etc/fstab

```bash
cat /etc/fstab
…
# mnt external drive
UUID=25jh6g23-werl-3099-3456-2346lk3bkkjb	/mnt/here	ext4    defaults        0       1
```

