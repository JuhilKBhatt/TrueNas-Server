# TrueNAS Scale Automated Media Server (\*arr Stack) Guide

This guide documents the complete setup, configuration, and maintenance of your automated media server running on **TrueNAS Scale** via **Dockge**.

---

## Reference Videos

This stack was built using the following **@ServersatHome** guides:

1. **Dockge Setup:** [Set Up Dockge on TrueNAS Scale in Minutes!](https://www.youtube.com/watch?v=mVbi6xkM-rk)
2. \**Core arr Stack:* [Arr Stack on TrueNAS: Fully Automated Media Server in One Compose File (2026)](https://www.youtube.com/watch?v=ho4NUoyU6tM)
3. **Quality Profiles:** [Profilarr v2: The Best Way to Manage Radarr & Sonarr in 2026](https://www.youtube.com/watch?v=jvir2SmnwWs)

---

## Architecture & Service Ports

All 12 services run in a single Dockge stack and communicate internally over Docker's default bridge network using their container names (e.g., `http://jellyfin:8096`).

| Service | Port | Purpose |
| :--- | :---: | :--- |
| **Jellyfin** | `8096` | Media server & playback (AMD RX 580 VAAPI transcoding) |
| **Seerr** | `5055` | User-friendly request frontend for Movies & TV |
| **Radarr** | `7878` | Automated Movie management |
| **Sonarr** | `8989` | Automated TV Show management |
| **Prowlarr** | `9696` | Indexer manager synced to Radarr & Sonarr |
| **FlareSolverr** | `8191` | Cloudflare bypass proxy for Prowlarr indexers |
| **qBittorrent** | `8080` | Torrent download client (with WireGuard VPN kill switch) |
| **Qui** | `7476` | Modern web frontend for qBittorrent (by autobrr) |
| **Profilarr** | `6868` | Syncs quality profiles, custom formats & upgrades to Radarr/Sonarr |
| **Maintainerr** | `6246` | Automated media cleanup (deletes inactive media after 30 days) |
| **Dozzle** | `8888` | Real-time Docker container log viewer |
| **Watchtower** | — | Automatic container updates daily at 3:00 AM |

---

## 1. Prerequisites & TrueNAS Datasets

Before deploying the stack in Dockge, ensure your TrueNAS datasets and permissions are configured for `UID/GID 568` (`apps` user):

1. **Datasets:**
   * `${CONFIG_PATH}` (e.g., `/mnt/tank/configs`): Contains one subfolder per app (`prowlarr`, `radarr`, `sonarr`, `seerr`, `jellyfin`, `qbittorrent`, `qui`, `profilarr`, `maintainerr`, `dozzle`).
   * `${MEDIA_PATH}` (e.g., `/mnt/tank/media`): Single dataset containing `movies`, `tv`, and `downloads` to allow instant hardlinks/atomic moves.
2. **Permissions:**
   * Ensure `568:568` owns the config directories (especially Seerr, Qui, Maintainerr, and Dozzle):

     ```bash
     chown -R 568:568 /mnt/tank/configs/seerr /mnt/tank/configs/maintainerr /mnt/tank/configs/qui /mnt/tank/configs/dozzle
     ```
3. **WireGuard VPN Config:**
   * Place your WireGuard config file at `${CONFIG_PATH}/qbittorrent/wireguard/wg0.conf`.

---

## 2. Dockge Deployment

### Environment Variables (`.env`)

Set the following variables in Dockge's `.env` section for this stack:

```env
TZ=America/New_York
CONFIG_PATH=/mnt/tank/configs
MEDIA_PATH=/mnt/tank/media
LAN=192.168.1.0/24
```

### Docker Compose (`compose.yaml`)

```yaml
services:
  prowlarr:
    image: lscr.io/linuxserver/prowlarr:latest
    container_name: prowlarr
    environment:
      - PUID=568
      - PGID=568
      - TZ=${TZ}
    volumes:
      - ${CONFIG_PATH}/prowlarr/:/config
      - ${MEDIA_PATH}:/media/
    ports:
      - 9696:9696
    restart: unless-stopped

  radarr:
    image: lscr.io/linuxserver/radarr:latest
    container_name: radarr
    environment:
      - PUID=568
      - PGID=568
      - TZ=${TZ}
    volumes:
      - ${CONFIG_PATH}/radarr/:/config
      - ${MEDIA_PATH}:/media
    ports:
      - 7878:7878
    restart: unless-stopped

  sonarr:
    image: lscr.io/linuxserver/sonarr:latest
    container_name: sonarr
    environment:
      - PUID=568
      - PGID=568
      - TZ=${TZ}
    volumes:
      - ${CONFIG_PATH}/sonarr/:/config
      - ${MEDIA_PATH}:/media
    ports:
      - 8989:8989
    restart: unless-stopped

  seerr:
    image: ghcr.io/seerr-team/seerr:latest
    init: true
    user: 568:568
    container_name: seerr
    environment:
      - LOG_LEVEL=debug
      - TZ=${TZ}
      - PORT=5055
    ports:
      - 5055:5055
    volumes:
      - ${CONFIG_PATH}/seerr:/app/config
    healthcheck:
      test: wget --no-verbose --tries=1 --spider http://localhost:5055/api/v1/settings/public || exit 1
      start_period: 20s
      timeout: 3s
      interval: 15s
      retries: 3
    restart: unless-stopped

  jellyfin:
    image: lscr.io/linuxserver/jellyfin:latest
    container_name: jellyfin
    environment:
      - PUID=568
      - PGID=568
      - TZ=${TZ}
    volumes:
      - ${CONFIG_PATH}/jellyfin:/config
      - ${MEDIA_PATH}:/media
    devices:
      - /dev/dri:/dev/dri
    ports:
      - 8096:8096
    restart: unless-stopped

  flaresolverr:
    image: ghcr.io/flaresolverr/flaresolverr:latest
    container_name: flaresolverr
    environment:
      - LOG_LEVEL=info
      - LOG_HTML=false
      - CAPTCHA_SOLVER=none
      - TZ=${TZ}
    ports:
      - 8191:8191
    restart: unless-stopped

  qbittorrent:
    container_name: qbittorrent
    image: ghcr.io/hotio/qbittorrent:latest
    restart: unless-stopped
    ports:
      - 8080:8080
    environment:
      - PUID=568
      - PGID=568
      - UMASK=002
      - TZ=${TZ}
      - WEBUI_PORTS=8080/tcp
      - VPN_ENABLED=true
      - VPN_CONF=wg0
      - VPN_PROVIDER=generic
      - VPN_LAN_NETWORK=${LAN}
      - VPN_LAN_LEAK_ENABLED=false
      - VPN_EXPOSE_PORTS_ON_LAN=
      - VPN_AUTO_PORT_FORWARD=false
      - VPN_PORT_REDIRECTS=
      - VPN_HEALTHCHECK_ENABLED=true
      - VPN_NAMESERVERS=wg
      - VPN_INTERFACE_PREFIXES=
      - PRIVOXY_ENABLED=false
      - UNBOUND_ENABLED=false
    cap_add:
      - NET_ADMIN
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1
      - net.ipv6.conf.all.disable_ipv6=1
    volumes:
      - ${CONFIG_PATH}/qbittorrent/:/config
      - ${MEDIA_PATH}:/media

  qui:
    image: ghcr.io/autobrr/qui:latest
    container_name: qui
    user: 568:568
    restart: unless-stopped
    ports:
      - 7476:7476
    volumes:
      - ${CONFIG_PATH}/qui/:/config
      - ${MEDIA_PATH}:/media

  profilarr:
    image: ghcr.io/dictionarry-hub/profilarr:latest
    container_name: profilarr
    restart: unless-stopped
    ports:
      - 6868:6868
    volumes:
      - ${CONFIG_PATH}/profilarr:/config
    environment:
      - PUID=568
      - PGID=568
      - UMASK=022
      - TZ=${TZ}

  maintainerr:
    image: ghcr.io/maintainerr/maintainerr:latest
    container_name: maintainerr
    user: 568:568
    environment:
      - TZ=${TZ}
    volumes:
      - ${CONFIG_PATH}/maintainerr:/opt/data
    ports:
      - 6246:6246
    restart: unless-stopped

  watchtower:
    image: nickfedor/watchtower
    container_name: watchtower
    environment:
      - TZ=${TZ}
      - WATCHTOWER_NOTIFICATIONS_HOSTNAME=truenas
      - WATCHTOWER_CLEANUP=true
      - WATCHTOWER_INCLUDE_STOPPED=true
      - WATCHTOWER_SCHEDULE=0 0 3 * * *
      # Never update TrueNAS catalog apps (their containers are named ix-*).
      - WATCHTOWER_DISABLE_CONTAINERS=^ix-.*
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock

  dozzle:
    container_name: dozzle
    image: amir20/dozzle:latest
    # 999 is the group that owns the Docker socket on TrueNAS (stat -c %g /var/run/docker.sock).
    user: 568:568
    group_add:
      - "999"
    environment:
      - TZ=${TZ}
    ports:
      - 8888:8080
    restart: unless-stopped
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ${CONFIG_PATH}/dozzle:/data
      - /proc:/host/proc:ro

networks: {}
```

---

## 3. Core Pipeline Wiring

1. **qBittorrent (`:8080`) & Qui (`:7476`):**
   * Verify the WireGuard VPN kill switch is active before downloading.
   * Set the default save path to `/media/downloads`.
   * Connect **Qui** to `http://qbittorrent:8080` for an enhanced web UI.
2. **Prowlarr (`:9696`) & FlareSolverr (`:8191`):**
   * Add FlareSolverr as an Indexer Proxy (`http://flaresolverr:8191`).
   * Add your indexers and sync them to **Radarr** (`http://radarr:7878`) and **Sonarr** (`http://sonarr:8989`).
3. **Radarr (`:7878`) & Sonarr (`:8989`):**
   * Set Root Folders to `/media/movies` (Radarr) and `/media/tv` (Sonarr).
   * Add qBittorrent (`http://qbittorrent:8080`) as the Download Client.
4. **Profilarr v2 (`:6868`):**
   * Connect your Radarr and Sonarr instances using their API keys.
   * Link the curated database (e.g., Dictionarry / TRaSH Guides) to sync quality profiles, custom formats, delay profiles, and built-in upgrade automation.
5. **Seerr (`:5055`):**
   * Connect to Jellyfin (`http://jellyfin:8096`), Radarr, and Sonarr so users can request content from one interface.

---

## 4. Jellyfin GPU Hardware Acceleration (AMD RX 580)

Your **AMD Radeon RX 580 (Polaris)** is passed into the Jellyfin container via `/dev/dri:/dev/dri` and uses **VAAPI** (`radeonsi` Mesa driver) for hardware transcoding.

### Verification Command

Run this in the TrueNAS shell to confirm Jellyfin sees the GPU:

```bash
sudo docker exec -it jellyfin /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128
```

### Jellyfin Transcoding Settings

Go to **Jellyfin (`:8096`) → Dashboard → Playback → Transcoding**:

* **Hardware acceleration:** `Video Acceleration API (VAAPI)`
* **VAAPI Device:** `/dev/dri/renderD128`
* **Enable hardware decoding for:**
  * `[x]` H264
  * `[x]` HEVC
  * `[x]` MPEG2
  * `[x]` VC1
  * `[x]` HEVC 10bit
  * `[ ]` Leave VP8, VP9, VP9 10bit, and AV1 **unticked** (unsupported on RX 580).
* **Hardware encoding:**
  * `[x]` Enable hardware encoding
  * `[ ]` Allow encoding in HEVC format *(optional; leaving off defaults to H264 for best browser compatibility)*
  * `[ ]` Leave AV1 encoding **unticked**.

---

## 5. Maintainerr Automated Cleanup (30-Day Inactivity)

Maintainerr automatically deletes movies and TV shows if they have not been watched for **30 days**—handling both items that were never opened and items that were watched once and then abandoned.

### Step 1: Connect Services

Open **Maintainerr (`:6246`) → Settings** and connect:

* **Jellyfin:** `http://jellyfin:8096` (with API key from Jellyfin Dashboard → API Keys)
* **Radarr:** `http://radarr:7878`
* **Sonarr:** `http://sonarr:8989`
* **Seerr:** `http://seerr:5055`

### Step 2: Create Rules (`Movies 30 Days Inactive` & `TV 30 Days Inactive`)

Create two separate rule groups under **Rules → + New Rule**:

* **Movies Rule:** Select Movies library & Radarr server. Set Radarr Action to **Unmonitor and delete files**.
* **TV Shows Rule:** Select TV Shows library & Sonarr server. Set Media type to **Shows** and Sonarr Action to **Unmonitor and delete files**.
* **Delete after days:** Set to `0` for immediate deletion at day 30, or `3`–`7` for a "Leaving Soon" grace period.

### Step 3: Rule Builder Logic (Use for Both Movies & TV)

Configure two sections joined by an **OR** operator:

* **Section 1 (Never Opened):**
  1. `Jellyfin → Date added` | Action: `Before` | Custom Days: `30`
  2. `AND` `Jellyfin → Last viewed` | Action: `Not exists`
* **OR**
* **Section 2 (Watched, Then Left Alone):**
  1. `Jellyfin → Last viewed` | Action: `Before` | Custom Days: `30`

> **Warning:** Maintainerr permanently deletes files from disk with no undo. Always click **Run Rules** manually and inspect the **Collections** tab after making rule changes.