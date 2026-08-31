# WebUI Features

RaspyJack includes a full WebUI accessible at `http://<device-ip>:8080`. It requires authentication (set on first access).

## Dashboard (`index.html`)

- Device screen mirror with virtual buttons
- Payload launcher and manager
- Sidebar with links to all specialized pages
- Payload search
- System status (battery, temperature)

## Specialized Pages

| Page | URL | Description |
|------|-----|-------------|
| **System Monitor** | `/monitor.html` | btop-like: 4 per-core CPU bars with sparklines, memory, swap, disk, processes with sort/filter/kill, temperature, network interfaces |
| **Wardriving Map** | `/wardriving.html` | Live GPS WiFi scanning map, session replay, network list with security color coding |
| **ADS-B Radar** | `/adsb.html` | Aircraft tracking map, aircraft list with callsign/altitude/speed, session history |
| **GNSS Tracker** | `/gnss.html` | 3D globe, map, skyplot, satellite stats, position history |
| **Meteor Receiver** | `/noaa.html` | Satellite pass prediction map, capture gallery, live status |
| **APRS Monitor** | `/aprs.html` | Station map with distance/bearing, message list |
| **Radio Scanner** | `/scanner.html` | Band selection, signal display |
| **SDR Radio** | `/sdr.html` | Spectrum, waterfall, tuning, recording, bookmarks |
| **Honeypot SIEM** | `/honeypot.html` | Attack dashboard, event timeline, credential extraction |
| **PCAP Analyzer** | `/pcap.html` | Upload and analyze packet captures |
| **Payload Studio** | `/ide.html` | Code editor for payloads |
| **LLM Chat** | `/llm.html` | AI assistant |
| **Kismet Scanner** | `/kismet/` | Full Kismet WebUI (proxied, auto-start daemon) |
| **Torrent Client** | `/torrent/` | Transmission WebUI (proxied, auto-start daemon) |

## Map Themes

All map pages share a unified theme selector with 4 free tile providers (no API key required):

| Theme | Provider |
|-------|----------|
| Dark | OpenStreetMap |
| Satellite | Esri/ArcGIS |
| Topo | OpenTopoMap |
| OSM | OpenStreetMap |

## Manual Position

Pages that use GPS (GNSS, Meteor, APRS) have a "Set Pos" button to manually enter latitude/longitude when no GPS hardware is available. The position is stored in `/root/Raspyjack/config/observer.json` and used as fallback.

Position priority: GNSS live → observer.json → IP geolocation

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/system/status` | GET | CPU, memory, swap, disk, temp, processes |
| `/api/system/location` | GET | Current position (GNSS or manual) |
| `/api/system/set_location` | POST | Set manual position |
| `/api/payloads/list` | GET | All payloads |
| `/api/payloads/start` | POST | Launch a payload |
| `/api/adsb/start` | POST | Start ADS-B tracking |
| `/api/gnss/live` | GET | Live GNSS data |
| `/api/meteor/live` | GET | Meteor receiver status |
| `/api/aprs/live` | GET | APRS station data |
| `/api/honeypot/live` | GET | Honeypot events |
| `/kismet/status` | GET | Kismet daemon status |
| `/kismet/stop` | GET | Stop Kismet daemon |

## Proxied Services

| Service | Internal | External | Auth |
|---------|----------|----------|------|
| Kismet | 127.0.0.1:2501 | `/kismet/` | Kismet own (kismet:kismet) |
| Transmission | 127.0.0.1:9091 | `/torrent/` | RaspyJack session |
