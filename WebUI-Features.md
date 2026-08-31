<div align="center">

# 🌐 WebUI Features

**Browser-based interface for RaspyJack**

</div>

---

## 📋 Overview

The RaspyJack WebUI runs on port **8080** and provides a full browser-based interface for remote control, monitoring, and data visualization. Access it at `http://<CZ_IP>:8080`.

Authentication is required — set up a username and password on first access.

---

## 📊 Pages

### System Monitor (`/monitor.html`)

btop-like system monitor with real-time data:

| Section | Features |
|---------|----------|
| **CPU** | 4 per-core bars + sparkline graphs, aggregate %, load averages (1m/5m/15m) |
| **Memory** | Used/Total/Free with progress bar |
| **Swap** | Used/Total/Free with orange progress bar (hidden if no swap) |
| **Disk** | Used/Total/Free with progress bar |
| **Processes** | Sortable table (PID, name, CPU%, MEM%), search filter, kill button |
| **Network** | Interface badges with IP addresses |
| **Temperature** | CPU temp with mini sparkline in topbar |
| **Payload** | Currently running payload name + status dot |

Polls every 2 seconds. All data from `/api/system/status`.

---

### ADS-B Radar (`/adsb.html`)

Real-time aircraft tracking map:

- Aircraft markers with callsign, altitude, speed
- Flight trails on map
- Aircraft database (registration, type, operator)
- Airline + route lookup
- Session recording
- Live start/stop control

---

### Wardriving Map (`/wardriving.html`)

WiFi access point mapping:

- Real-time AP markers color-coded by security (WPA3/WPA2/WPA/WEP/Open)
- Signal strength indicators
- Live mode with GPS tracking
- Session history + replay
- Route polyline

---

### GNSS Tracker (`/gnss.html`)

GPS/GNSS satellite tracking:

- 3D globe with satellite positions
- Skyplot (polar view of visible satellites)
- Map with position + accuracy circle + trail
- Satellite cards with SNR, elevation, azimuth
- Stats by constellation (GPS/GLONASS/Galileo/BeiDou)
- **Set Position** button for manual lat/lon entry

---

### Meteor Receiver (`/noaa.html`)

NOAA/Meteor satellite receiver:

- Pass prediction with countdown timer
- Satellite ground track on map
- Live capture status
- Image gallery of decoded satellite images
- **Set Position** button for manual lat/lon entry

---

### APRS Monitor (`/aprs.html`)

APRS station tracking:

- Station markers on map with distance/bearing
- Real-time packet decoding
- Observer position
- **Set Position** button for manual lat/lon entry

---

### Honeypot SIEM (`/honeypot.html`)

Security event dashboard:

- Real-time exploit pattern detection (40+ patterns)
- Credential extraction
- Attack source geolocation
- Session history
- SOC-style dashboard

---

### SDR Suite (`/sdr.html`)

Software Defined Radio interface:

- Real-time waterfall display
- Spectrum analyzer
- Frequency tuning + zoom
- Recording + playback
- Bookmark management

---

### Radio Scanner (`/scanner.html`)

Band scanner with pre-configured frequencies.

---

### PCAP Analyzer (`/pcap.html`, `/pcap-analyzer.html`)

Network packet capture analysis in the browser.

---

### Payload Studio (`/index.html`)

Main dashboard:

- Payload list with search, launch, and stop controls
- Device shell (terminal)
- Live LCD screen mirror
- Settings management
- Sidebar with all tool links

---

## 🗺️ Map Themes

All map pages share the same 4 themes (via `map-styles.js`):

| Theme | Provider | Background |
|-------|----------|------------|
| **Dark** | OpenStreetMap | `#0d1117` |
| **Satellite** | Esri/ArcGIS | `#0a0a0a` |
| **Topo** | OpenTopoMap | `#1a1a2e` |
| **OSM** | OpenStreetMap | `#e8e8e8` |

All providers are **free and require no API key**.

Theme selection is saved in `localStorage` and persists across sessions.

---

## 🔌 Proxied Services

Some tools run as separate daemons, proxied through the WebUI:

| Service | Internal Port | WebUI Path | Auth |
|---------|--------------|------------|------|
| **Transmission** (Torrent) | 127.0.0.1:9091 | `/torrent/` | RaspyJack auth |
| **Kismet** (WiFi/BT scanner) | 127.0.0.1:2501 | `/kismet/` | Kismet own auth (kismet:kismet) |

Both daemons auto-start on first access and can be stopped from the WebUI.

---

## 📍 Manual Position

For devices without GPS, position can be set manually via the **Set Pos** button (available on GNSS, Meteor, and APRS pages). This calls:

- `GET /api/system/location` — returns current position (GNSS live → observer.json → none)
- `POST /api/system/set_location` — saves manual lat/lon to `config/observer.json`

All payloads that need position (Meteor pass prediction, APRS distance, wardriving, etc.) use this fallback chain automatically.

---

## 🔐 Authentication

The WebUI uses session-based authentication:

- First access prompts for username/password creation
- Session cookie (`rj_session`) with configurable timeout
- API token support for programmatic access
- All endpoints except `/api/auth/*` require authentication

