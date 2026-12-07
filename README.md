# Homelab Infrastructure (`pve2`)

Architecture overview, network topology, storage design, and automation breakdown for a single-node Proxmox VE homelab running 17 LXC containers (16 active) on a compact Dell OptiPlex 7060.

---

## Hardware & Hypervisor

| Component | Specification |
| :--- | :--- |
| **Host Node** | `pve2` — Dell OptiPlex 7060 |
| **CPU** | Intel Core i7-8700 @ 3.20 GHz (6 Cores / 12 Threads, Intel UHD 630 QuickSync) |
| **Memory** | 32 GB DDR4 (8 GB swap) |
| **OS / Hypervisor** | Proxmox VE 9.2 (Debian 13 `trixie`, Linux 7.0 PVE kernel) |
| **Primary SSD** | 512 GB Intel Optane H10 NVMe (`local` 94 GB OS root + `local-lvm` 348 GB thin pool) |
| **Bulk Storage HDD** | 3.0 TB Enterprise HDD (`hdd-3tb`, 2.7 TB ext4) |
| **Network** | 1 GbE LAN bridge (`vmbr0`, `10.0.0.0/24`) + Tailscale mesh (`100.64.0.0/10`) |

---

## Network Architecture & Remote Access

Traffic is segmented into four paths: public HTTPS web ingress, encrypted Tailscale admin access, local Pi-hole DNS filtering/overrides, and a WireGuard-isolated VPN tunnel for torrent traffic.

```mermaid
flowchart LR
    subgraph WAN["External / Internet"]
        ExtUser["Remote Users"]
        CF["Cloudflare DNS & Edge<br/>(5-min DDNS Sync)"]
        TSNet["Tailscale Mesh VPN<br/>(100.64.0.0/10)"]
        AirVPN["WireGuard VPN<br/>(Forwarded Port)"]
    end

    subgraph Edge["Home Edge"]
        Router["Home Router<br/>(10.0.0.1 / Gateway)"]
    end

    subgraph LAN["Proxmox Host pve2 — vmbr0 (10.0.0.0/24)"]
        NPM["115 Nginx Proxy Manager<br/>10.0.0.57 (:80/:443/:81)"]
        Pihole["106 Pi-hole DNS<br/>10.0.0.150 (:53/:80)"]
        PVE["Proxmox Web UI<br/>10.0.0.2 (:8006)"]

        subgraph PublicApps["Publicly Exposed Media Apps"]
            JF["100 Jellyfin (10.0.0.152:8096)<br/>DNS-Only (No CF Proxy)"]
            JS["101 Jellyseerr (10.0.0.60:5055)<br/>CF Proxied"]
            KV["102 Kavita (10.0.0.81:5000)<br/>CF Proxied"]
            ABS["109 Audiobookshelf (10.0.0.9:13378)<br/>CF Proxied"]
        end

        subgraph InternalApps["LAN / Tailscale-Only Services"]
            Arr["*arr Stack: Radarr (103), Sonarr (104),<br/>Prowlarr (108), Bindery (117)"]
            SAB["105 SABnzbd (10.0.0.19:7777)<br/>Usenet Downloader"]
            QBit["110 qBittorrent (10.0.0.104:8090)<br/>wg0 + 3-Layer Killswitch"]
            HA["112 Home Assistant (10.0.0.216:8123)<br/>Mosquitto, Matterbridge, Local Bridge"]
            Homarr["107 Homarr (10.0.0.101:7575)"]
            RomM["118 RomM (10.0.0.192:8080)"]
            AGY["116 AI Ops & Dev (10.0.0.183)<br/>CLI Agent, MCP, Chat Bridge"]
        end
    end

    ExtUser --> CF --> Router --> NPM
    NPM --> JF
    NPM --> JS
    NPM --> KV
    NPM --> ABS

    ExtUser --> TSNet --> PVE
    TSNet --> InternalApps
    Router --> Pihole
    QBit <--> AirVPN
```

### Networking Design Decisions
- **Cloudflare DDNS (`cloudflare-ddns.timer`)**: Systemd timer runs every 5 minutes on `pve2` and patches only the IPv4 `content` field so per-record proxy settings are preserved.
  - `jellyfin.example.com` stays **DNS-only** (avoids Cloudflare media-streaming TOS issues and WAN hairpinning).
  - `jellyseerr`, `kavita`, and `audiobook` stay **Cloudflare Proxied** for TLS edge protection and origin IP masking.
- **Nginx Proxy Manager (LXC 115)**: Reverse proxy terminating Let's Encrypt SSL certificates and routing `:80/:443` traffic to internal LXCs.
- **Tailscale Mesh VPN**: Encrypted remote access to Proxmox, SSH, `*arr` services, Home Assistant, and the dev workspace without exposing management interfaces to the public internet.
- **Pi-hole (LXC 106)**: Network-wide DNS ad-blocking plus custom local DNS records (including redirecting legacy IoT bulb domains to the local Home Assistant bridge for cloud-free control).
- **3-Layer VPN Killswitch (LXC 110)**:
  1. Boot-time firewall killswitch (`vpn-killswitch.service`) allowing only loopback, LAN `10.0.0.0/24`, DHCP, and WireGuard fwmark traffic on `eth0` (all non-VPN IPv6 dropped).
  2. Kernel WireGuard (`wg0`) bound directly inside `qBittorrent` with `BindsTo=wg-quick@wg0.service` and an open forwarded VPN port.
  3. Automated 2-minute watchdog (`wg-watchdog.timer`) that detects stale handshakes (>180s), re-resolves the VPN endpoint DNS via local Pi-hole, and live-updates WireGuard without leaking traffic.

---

## Container & Service Catalog

| VMID | Service | Category | LAN IP | Tailscale | Port | Purpose |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| Host | Proxmox VE (`pve2`) | Hypervisor | `10.0.0.2` | Yes | `8006` | Container orchestration, storage, QSV host |
| `100` | Jellyfin | Media Server | `10.0.0.152` | Yes | `8096` | Media streaming, Intel QSV `/dev/dri` transcoding, Live TV |
| `101` | Jellyseerr / Seerr | Requests | `10.0.0.60` | Yes | `5055` | User request frontend for Radarr & Sonarr |
| `102` | Kavita | E-Books / Comics | `10.0.0.81` | — | `5000` | E-books, manga, and ComicVine-indexed comics |
| `103` | Radarr | Movies (*arr) | `10.0.0.28` | Yes | `7878` | Automated movies with tiered 4K/1080p quality profiles |
| `104` | Sonarr | TV Shows (*arr) | `10.0.0.7` | Yes | `8989` | Automated TV shows writing to local layer of MergerFS |
| `105` | SABnzbd | Usenet | `10.0.0.19` | — | `7777` | NVMe incomplete unpack -> 3 TB HDD completed imports |
| `106` | Pi-hole | DNS / Ad-Block | `10.0.0.150` | Yes | `80`, `53` | Network DNS filtering and local IoT DNS overrides |
| `107` | Homarr | Dashboard | `10.0.0.101` | — | `7575` | Self-hosted homelab dashboard |
| `108` | Prowlarr | Indexers | `10.0.0.51` | — | `9696` | Centralized Usenet & torrent indexer manager |
| `109` | Audiobookshelf | Audiobooks | `10.0.0.9` | — | `13378` | Audiobooks and podcasts streaming server |
| `110` | qBittorrent | Torrents | `10.0.0.104` | — | `8090` | WireGuard VPN + 3-layer killswitch + port forwarding |
| `111` | Cockpit | Host Admin | `10.0.0.181` | — | `9090` | Stopped (`onboot=0`, preserved) |
| `112` | Home Assistant | Smart Home | `10.0.0.216` | Yes | `8123` | Docker Compose: HA Core, Mosquitto, Matterbridge, Sengled bridge |
| `115` | Nginx Proxy Manager | Reverse Proxy | `10.0.0.57` | Yes | `81`, `80`, `443` | Public HTTPS ingress and SSL certificate management |
| `116` | Dev & AI Ops Host | Automation / Dev | `10.0.0.183` | Yes | `22`, `8000` | Always-on AI operations agent, MCP server, chat bridge, weekly reports |
| `117` | Bindery | Books / Audio (*arr) | `10.0.0.229` | — | `8787` | Automated audiobook and ebook acquisition |
| `118` | RomM | Game ROMs | `10.0.0.192` | — | `8080` | Docker Compose (`rommapp/romm` + MariaDB) retro ROM manager |

---

## Storage & Hybrid Local + Cloud TV Architecture

Fast NVMe storage handles OS, container rootfs disks, active Usenet unpack scratch space, and Rclone VFS caching. Bulk media lives on the 3 TB HDD and is shared directly across containers via Proxmox bind mounts (`mp0`) for zero-copy hardlinking and no network filesystem overhead.

To keep the 3 TB HDD from filling up with multi-season TV archives, finished TV shows can be offloaded to Google Drive while remaining seamlessly streamable in Jellyfin and tracked as downloaded in Sonarr via a **Rclone + MergerFS** stack.

```mermaid
flowchart TD
    subgraph NVMe["512 GB NVMe SSD (pve)"]
        Root["local — / (94 GB)<br/>Proxmox OS & /var/cache/rclone (10 GB max)"]
        Thin["local-lvm — pve/data (348 GB Thin)<br/>LXC Rootfs Disks + SABnzbd Incomplete Unpack"]
    end

    subgraph HDD["3.0 TB HDD — hdd-3tb (/mnt/old_proxmox)"]
        Media["/mnt/old_proxmox/srv/media<br/>Movies, Books, Comics, Manga,<br/>Audiobooks, Games, Downloads"]
        LocalTV["/mnt/old_proxmox/srv/media/TV Shows<br/>(RW Layer 1 — Priority)"]
        Dump["/mnt/old_proxmox/dump<br/>Weekly VZDump LXC Snapshots"]
    end

    subgraph Cloud["Google Drive (rclone offsite remote)"]
        GDTV["Google Drive TV Archive<br/>Mounted RO at /mnt/gdrive/tv"]
        GDBak["Offsite Backup Root<br/>(Non-Movie Media, VZDump, Movie Catalog)"]
    end

    subgraph Merged["Host Unified TV Layer"]
        MFS["mergerfs-tv.service -> /mnt/tv/shows<br/>category.create=ff, category.search=ff, statfs_ignore=ro"]
    end

    LocalTV -->|"RW Priority"| MFS
    GDTV -->|"RO Fallback + NVMe VFS Cache"| MFS
    Root -.->|"10 GB / 1h VFS Cache"| GDTV

    MFS -->|"rslave Bind Mount /mnt/tv"| TVApps["Jellyfin (100) & Sonarr (104)"]
    Media -->|"Bind Mount mp0 to /mnt/media"| MediaApps["Jellyfin, Radarr, SABnzbd, qBit,<br/>Kavita, Audiobookshelf, Bindery, RomM"]
    Dump -->|"Sunday 04:00 rclone"| GDBak
    Media -->|"Sunday 04:00 rclone (Excl. Movies)"| GDBak
    LocalTV -->|"Sunday 04:00 rclone & offload-tv"| GDTV
```

### Key Storage Design Choices
- **Local-First Reads (`category.search=ff`)**: When a TV show exists both locally and in the cloud archive, MergerFS always serves the local HDD copy.
- **Local-Only Writes (`statfs_ignore=ro`)**: Mounting `/mnt/gdrive/tv` strictly read-only guarantees Sonarr only writes to the local HDD and reports true local free space.
- **Bounded NVMe VFS Cache**: Active cloud playback chunks cache on NVMe up to `10 GB` and expire after `1 hour` of inactivity, keeping seeking snappy without risking NVMe bloat.
- **Zero-Downtime Remounts**: `/mnt/tv` is bind-mounted into Jellyfin and Sonarr with `rslave` propagation so host mount restarts propagate into running containers automatically.
- **Safe Offloading (`offload-tv`)**: Custom host script syncs a show to Google Drive, verifies 100% file parity with `rclone check`, unmonitors it in Sonarr, and deletes the local copy.

---

## Media Automation Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Seerr as Jellyseerr (101)
    participant Arr as Radarr (103) / Sonarr (104) / Bindery (117)
    participant Prowl as Prowlarr (108)
    participant DL as SABnzbd (105) / qBittorrent (110, WireGuard)
    participant HDD as /mnt/media & /mnt/tv/shows
    participant Player as Jellyfin (100) / ABS (109) / Kavita (102)

    User->>Seerr: Request movie or TV show
    Seerr->>Arr: Dispatch request with target quality profile
    Arr->>Prowl: Query Usenet & torrent indexers
    Prowl-->>Arr: Return scored releases (Custom Formats)
    Arr->>DL: Send NZB (Usenet) or magnet (VPN torrent)
    DL->>HDD: Download & unpack (NVMe -> 3 TB HDD)
    Arr->>HDD: Rename & hardlink/import (ID-tagged naming)
    Arr-->>Player: Push instant library refresh notification
    Player-->>User: Ready to stream (QSV hardware transcode if needed)
```

### Media Stack Highlights
- **Custom Quality Profiles & Watch-Then-Shrink**:
  - **Radarr** uses three 4K tiers (`4K - Reference 40-60GB Atmos`, `4K - High Quality Atmos`, `4K - Compact`) plus `HD-1080p`. Grouping 2160p qualities inside the Compact profile allows switching a watched movie to Compact and letting Radarr automatically downgrade it from 30–50 GB down to 4–12 GB.
  - **Sonarr** separates `TV - Short Shows (1080p HQ)`, `TV - Long Shows (1080p Compact)`, and `TV - Anime (1080p Compact)` with size/codec/Atmos Custom Formats scoped so season packs are never blocked.
- **Hardware Transcoding**: Intel UHD 630 QuickSync (`/dev/dri`) is passed through to Jellyfin with segment throttling and deletion enabled to keep transcode storage bounded.
- **Daily Cumulative Movie Catalog**: Since bulk movies are excluded from cloud backup (easily re-downloadable), a daily `04:30 AM` Python job snapshots every current and previously removed movie (IMDb/TMDB ID, quality, size, dates) as Markdown/CSV/JSON and syncs it to Google Drive.

---

## Smart Home, Gaming & AI Operations

- **Local-First Smart Home (LXC 112)**: Runs Home Assistant Core, Mosquitto MQTT (TLS `:8883`), Matterbridge (bridging Home Assistant entities into Apple Home / Matter), and a local Sengled Wi-Fi bridge paired with Pi-hole DNS overrides to eliminate cloud dependencies.
- **Retro ROM Library (LXC 118)**: RomM + MariaDB managing multi-platform handheld and console ROMs from `/mnt/media/Games`.
- **AI Operations Host (LXC 116)**:
  - Runs an always-on CLI AI agent with auditable, key-only SSH (`ai@pve2`) and structured Markdown documentation/skills loaded on demand (Unix file-and-folder pattern rather than monolithic system prompts).
  - Bridges to mobile chat (locked strictly to self-chat) for on-the-go diagnostics, media management, and infrastructure updates.
  - Exposes a local Streamable HTTP MCP server (`:8000/mcp`) for homelab health tools, browser automation, and developer workflows.
  - Auto-syncs a private Obsidian documentation repository via a repo-scoped deploy key.

---

## Backups, Updates & Observability

All maintenance runs on an automated weekly pipeline with SMTP failure alerting:

| Schedule | Host | Job / Service | Purpose |
| :--- | :--- | :--- | :--- |
| Every 5 min | `pve2` | `cloudflare-ddns.timer` | Updates Cloudflare A records when WAN IP changes |
| Every 2 min | `110` | `wg-watchdog.timer` | Detects stale WireGuard handshakes & refreshes endpoint DNS |
| Daily 04:30 | `pve2` | `movie-catalog.timer` | Updates cumulative movie inventory & syncs to Google Drive |
| Daily | `pve2` | `unattended-upgrades` | Automatic Debian/Proxmox security patches |
| Sunday 02:00 | `pve2` | Proxmox `vzdump` | Zstd snapshot backups of all LXCs to `hdd-3tb` (`keep-last=2`) |
| Sunday 04:00 | `pve2` | `gdrive-backup.sh` | Verifies snapshots, syncs media + TV archive + VZDumps to Google Drive, prunes remote backups >45d |
| Sunday 08:00 | `116` | `homelab-weekly-report.timer` | Emails weekly health report (CPU thermals, fan RPMs, SMART health, storage pools, backups, LXC HTTP checks, task errors) |

### Operational Hardening
- **`nofail` Bulk HDD Mount**: `/mnt/old_proxmox` mounts with `defaults,nofail` so the host still boots cleanly from NVMe if the mechanical drive is swapped or fails.
- **NVMe Thin-Pool Hygiene**: Periodic `pct fstrim` across containers reclaims freed LVM-thin blocks (especially after SABnzbd NVMe unpacks), and `journald` is capped (`100M` / `14d`) across all LXCs.
- **Host Script Isolation**: Host-executed root cron scripts live under `/usr/local/bin` (`750 root`), never inside bind-mounted container-writable directories.
