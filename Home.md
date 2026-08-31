# RaspyJack

RaspyJack is a security research and radio toolkit for Raspberry Pi and M5Stack CardputerZero. It provides 200+ payloads across WiFi, Bluetooth, NFC, Sub-GHz, SDR, network attacks, and utilities — all controlled from a pocket-sized LCD with physical keyboard or via a full WebUI.

## Key Features

### Radio & RF
- **Sub-GHz CC1101** — 116 protocol decoders, 41 encoders, Flipper Zero .sub file compatible, bruteforce, TX/RX
- **NFC/RFID** — MIFARE Classic read/write/clone, EMV contactless reader (Visa/MC/CB/Amex), Ultralight, NDEF, card emulation
- **SDR Suite** — Spectrum analyzer, waterfall, recording, FM/AM scanner, ADS-B aircraft tracker, APRS, NOAA/Meteor satellite receiver, POCSAG pager decoder, ISM decoder
- **LoRa** — SX1262 868/915MHz support via Cap LoRa+GPS

### Network & WiFi
- **Wardriving** — GPS-mapped WiFi scanning with WebUI map
- **WiFi attacks** — Deauth, Evil Twin, Handshake capture, PMKID, WPS Pixie, Karma AP
- **Network attacks** — ARP MITM, DNS hijack, DHCP starve, VLAN hopping, LLMNR poison, STP root claim
- **Credentials** — WPA cracker, SSH/FTP bruteforce, NTLM relay, Kerberoasting, credential sniffing
- **Honeypot SIEM** — 40+ exploit pattern detection with SOC dashboard

### NFC/RFID Tools
- **Proxmark3** — Full PM3 integration (LF/HF read, clone, brute, sniff)
- **Chameleon Ultra** — Multi-slot NFC emulation, Crypto1 attacks
- **Built-in ST25R3916** — Via Cap CC1101+NFC HAT

### AI & Utilities
- **BirdNet AI** — Real-time bird species identification
- **YouTube** — Video/music player with download
- **DOOM** — Chocolate Doom on the LCD
- **30+ games** — Tetris, Pac-Man, Snake, Space Invaders, Asteroids, etc.
- **GNSS Tracker** — 3D globe, skyplot, satellite stats
- **ISS Tracker**
- **System Monitor** — btop-like per-core CPU, memory, swap, processes

### WebUI
- Full remote control via browser
- ADS-B Radar, Wardriving Map, GNSS Tracker, Meteor Receiver, APRS Monitor
- Honeypot SIEM Dashboard, SDR Waterfall, PCAP Analyzer
- Kismet Scanner, Torrent Client (transmission-daemon)
- System Monitor, Payload Studio

## Supported Hardware

See [[Compatible Hardware]] for tested devices and affiliate links.

| Hardware | Purpose |
|----------|---------|
| CardputerZero v5 | Main device |
| Raspberry Pi 3B+/4/5 | Alternative host |
| Cap CC1101+NFC | Sub-GHz + NFC |
| Cap LoRa-1262+GPS | LoRa + GNSS |
| RTL-SDR (V4/clone) | SDR reception |
| Proxmark3 | RFID/NFC tools |
| Chameleon Ultra | NFC emulation |
| WiFi dongle (monitor mode) | Wardriving, attacks |

## Quick Start

See [[Installation]] for setup instructions.
