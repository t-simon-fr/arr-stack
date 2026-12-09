# 🎬 Media Stack — Jellyfin + *arr + qBittorrent + Jellyseerr

Fully automated, self-hosted media server stack built with Docker Compose. It covers the whole
pipeline: discovering, requesting, downloading, organizing and streaming media.

---

## 🚀 Overview

- 🎯 **Jellyseerr** — request movies & TV shows
- 🧠 **Radarr** / **Sonarr** — manage and automate movies / series
- 🔍 **Prowlarr** — indexer management, syncs indexers to Radarr/Sonarr
- 🛡️ **Flaresolverr** — bypasses Cloudflare on protected indexers
- 📥 **qBittorrent** — download client
- 📝 **Bazarr** — subtitle management
- 📺 **Jellyfin** — streaming
- 📊 **Homarr** — dashboard for all services
- 🐳 **Portainer** — web UI for Docker
- 🔄 **Watchtower** — automatic image updates

### Architecture

```
Jellyseerr → Radarr / Sonarr → Prowlarr → qBittorrent → Media Library → Jellyfin
```

---

## 📁 Folder Structure

Media lives on the dedicated 2 TB HDD (`E:`), configs and databases stay on the SSD (`C:`).

```
E:/media/data/                 # mounted as /data in every container
├── downloads/
│   ├── incomplete/            # qBittorrent temp dir
│   ├── movies/
│   ├── series/
│   └── manual/
├── movies/                    # Radarr root folder → /data/movies
└── series/                    # Sonarr root folder → /data/series

C:/Media/config/               # persistent app config (NOT in git)
├── jellyfin/
├── qbittorrent/
├── radarr/
├── sonarr/
├── prowlarr/
├── bazarr/
├── jellyseerr/
├── portainer/
└── homarr/

C:/Docker/media-stack/         # this repo
```

A single `/data` mount for downloads **and** the library is intentional: it allows instant
hardlinks, so imported files do not use extra disk space and seeding keeps working.

---

## 🐳 Deployment

### 1. Configure secrets

```bash
cp .env.example .env
# edit .env: set QBIT_WEBUI_PASSWORD and a 64-char hex HOMARR_SECRET_KEY
# generate a key with: openssl rand -hex 32
```

`.env` is git-ignored and never committed.

### 2. Start the stack

```bash
cd C:/Docker/media-stack
docker compose up -d
```

### 3. Verify

```bash
docker compose ps
```

---

## 🌐 Services & Ports

| Service     | URL                     | Container port |
| ----------- | ----------------------- | -------------- |
| Jellyfin    | http://localhost:8096   | 8096           |
| Jellyseerr  | http://localhost:5055   | 5055           |
| Radarr      | http://localhost:7878   | 7878           |
| Sonarr      | http://localhost:8989   | 8989           |
| Prowlarr    | http://localhost:9696   | 9696           |
| Bazarr      | http://localhost:6767   | 6767           |
| qBittorrent | http://localhost:8085   | 8085           |
| Flaresolverr| http://localhost:8191   | 8191           |
| Homarr      | http://localhost:7575   | 7575           |
| Portainer   | http://localhost:9000   | 9000 (9443 TLS)|

---

## ⚙️ Initial Setup

### qBittorrent

Login with `admin` and `QBIT_WEBUI_PASSWORD` from `.env`.

Categories (important — they drive import paths):

| Category | Save path                |
| -------- | ------------------------ |
| movies   | `/data/downloads/movies` |
| series   | `/data/downloads/series` |
| seed-only| `/data/downloads/manual` |

Temporary/incomplete path: `/data/downloads/incomplete`.

> **Note (2026-12):** qBittorrent no longer runs in Docker — it runs as a native
> Windows app (same ports: WebUI `8085`, peers `6881` TCP+UDP, needed for IPv6
> inbound which Docker Desktop can't forward). The compose service is kept
> stopped as a rollback option. Sonarr/Radarr use host `host.docker.internal`
> with remote path mapping `E:\media\data\` → `/data/`.

### Radarr / Sonarr

- Root folder: `/data/movies` / `/data/series`
- Download client: `host.docker.internal`, port `8085`, category `movies` / `series` (+ remote path mapping `E:\media\data\` → `/data/`)
- Indexers: managed by Prowlarr (sync via `http://prowlarr:9696`)

### Prowlarr

Add indexers, then connect apps:

```
http://radarr:7878
http://sonarr:8989
```

### Jellyseerr

Log in with the Jellyfin account, then add `http://radarr:7878` and `http://sonarr:8989`.

### Bazarr

Connect Radarr/Sonarr over the internal names, set languages (e.g. English + Hungarian).

### Jellyfin

Add libraries mounted at `/data/movies` and `/data/series`.
Hardware acceleration (e.g. AMD VAAPI) can be enabled later.

---

## 🔧 Maintenance

### Updates

Watchtower checks for new images every 24 h (`WATCHTOWER_POLL_INTERVAL=86400`) and removes
old images (`WATCHTOWER_CLEANUP=true`). It runs whenever the machine is up, so no overnight
schedule is required.

Manual update:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

Single service:

```bash
docker compose pull sonarr && docker compose up -d sonarr
```

Or use **Portainer** → Stacks → `media-stack` → *Pull and redeploy*.

### Config backup

`E:/backup/backup-media-config.ps1` mirrors `C:/Media/config` to `E:/backup/media-config`
(robocopy `/MIR`). It runs daily at 03:00 via Task Scheduler `MediaConfigBackup` and once
after logon via the Startup folder, since the machine is normally off at night.

---

## ⚠️ Common Issues

**Release rejected (language mismatch)**
Set the language profile in Radarr/Sonarr to **ANY**.

**Downloads not imported**
Check that every container uses the same `/data` paths and that the qBittorrent category
matches the one configured in Radarr/Sonarr.

**Empty Jellyfin library**
Verify the volume mapping and trigger a manual library scan.

**qBittorrent "client version is too old" / downloader offline**
Make sure `WEBUI_PORT` and the published port match (8085 here), and that the temp path
`/data/downloads/incomplete` exists.

---

## 📌 Notes

- Single-node Docker Compose setup, no Swarm.
- Unified `/data` layout for hardlink support.
- All configs and secrets stay local; only this file and `docker-compose.yaml` are tracked.
