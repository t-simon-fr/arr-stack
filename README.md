# 🎬 Media Stack (Jellyfin + *arr + qBittorrent + Jellyseerr)

A fully automated, self-hosted media server stack using Docker Compose.

It enables a complete automation pipeline for discovering, downloading, organizing, and streaming media.

---

## 🚀 Overview

This stack automates your entire media workflow:

- 🎯 Request movies & TV shows via Jellyseerr
- 📥 Download via qBittorrent
- 🧠 Manage automation via Radarr (movies) and Sonarr (series)
- 🔍 Index and route content via Prowlarr
- 📝 Download subtitles via Bazarr
- 📺 Stream content via Jellyfin

---

## 🧱 Architecture

```
Jellyseerr → Radarr / Sonarr → Prowlarr → qBittorrent → Media Library → Jellyfin
```

---

## 📁 Folder Structure

```text
C:/Media/
├── data/
│   ├── downloads/
│   │   ├── movies/
│   │   └── series/
│   ├── movies/
│   └── series/
└── config/
    ├── jellyfin/
    ├── qbittorrent/
    ├── radarr/
    ├── sonarr/
    ├── prowlarr/
    ├── bazarr/
    └── jellyseerr/
```

---

## 🐳 Deployment

### 1. Start the stack

```bash
cd C:/docker/media-stack
docker compose up -d
```

### 2. Verify containers

```bash
docker ps
```

---

## ⚙️ Initial Setup

---

## 🔑 qBittorrent

**Login**
- Username: `admin`
- Password: check logs

```bash
docker logs qbittorrent
```

**Settings**

Default save path:
```
/data/downloads
```

**Categories (IMPORTANT)**

| Category | Path |
|----------|------|
| movies   | /data/downloads/movies |
| series   | /data/downloads/series |

---

## 🎬 Radarr (Movies)

Root folder:
```
/data/movies
```

Download client:
- Host: qbittorrent
- Port: 8080
- Category: movies

Language:
- Set to ANY (no restrictions)

---

## 📺 Sonarr (Series)

Root folder:
```
/data/series
```

Download client:
- Host: qbittorrent
- Port: 8080
- Category: series

Language:
- Set to ANY

---

## 🔍 Prowlarr (Indexers)

Add indexers (examples):
- 1337x
- other trackers

Connect apps:

Radarr:
```
http://radarr:7878
```

Sonarr:
```
http://sonarr:8989
```

Enable sync.

---

## 🎟️ Jellyseerr (Requests)

Login with Jellyfin account.

Connect services:

Radarr:
```
http://radarr:7878
```

Sonarr:
```
http://sonarr:8989
```

---

## 📝 Bazarr (Subtitles)

Connect:

Radarr:
```
http://radarr:7878
```

Sonarr:
```
http://sonarr:8989
```

Languages:
- English
- Hungarian (optional)

---

## 📺 Jellyfin

Libraries:

Movies:
```
/data/movies
```

Series:
```
/data/series
```

Optional:
- Enable hardware acceleration (RX 5700 XT recommended)

---

## 🔄 End-to-End Flow

1. Request content in Jellyseerr  
2. Radarr / Sonarr processes request  
3. Prowlarr finds indexers  
4. qBittorrent downloads content  
5. Files are organized into library folders  
6. Jellyfin streams content  

---

## ⚠️ Common Issues

### ❌ Release rejected (language mismatch)
Fix:
- Set Language Profile in Radarr/Sonarr to **ANY**

---

### ❌ Downloads not imported
Check:
- Consistent `/data` paths across all containers
- Matching qBittorrent categories (`movies`, `series`)

---

### ❌ Empty Jellyfin library
- Verify folder mapping
- Trigger manual library scan

---

## 💡 Recommendations

- Use SSD storage for `/Media`
- Enable renaming in Radarr/Sonarr
- Use quality profiles (1080p / 4K)
- Enable Jellyfin auto library scanning

---

## 📌 Notes

- Single-node Docker Compose setup
- Unified `/data` structure for hardlink support
- Stable and simple architecture (no Swarm complexity)
