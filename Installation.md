# Installation

## Quick Install

```bash
git clone https://github.com/7h30th3r0n3/Raspyjack.git /root/Raspyjack
cd /root/Raspyjack
chmod +x install_raspyjack.sh
sudo ./install_raspyjack.sh
```

The installer is idempotent — safe to run multiple times. Run `sudo ./install_raspyjack.sh --update` to update without reinstalling everything.

## What the installer does

### 1. System packages

Core packages installed via apt:

| Category | Packages |
|----------|----------|
| Python | python3, python3-pip, python3-scapy, python3-netifaces, python3-serial, python3-spidev, python3-pil, python3-numpy, python3-cryptography, python3-requests, python3-websockets, python3-evdev, python3-bluez |
| Network tools | nmap, ncat, tcpdump, tshark, arp-scan, dsniff, ettercap-text-only |
| WiFi | aircrack-ng, wireless-tools, wpasupplicant, iw, hostapd, dnsmasq-base, reaver |
| SDR | rtl-sdr, rtl-433 (CardputerZero) |
| Audio/Video | ffmpeg, yt-dlp, alsa-utils |
| GPS | gpsd, gpsd-clients |
| Radio | direwolf, multimon-ng |
| Torrent | transmission-daemon, transmission-cli |
| Other | git, i2c-tools, john, sshpass, bridge-utils, unzip |

### 2. Kismet (from official repo)

Kismet is installed from the [official Kismet repository](https://www.kismetwireless.net/packages/) for Debian trixie:

```bash
wget -O - https://www.kismetwireless.net/repos/kismet-release.gpg.key | gpg --dearmor | sudo tee /usr/share/keyrings/kismet-archive-keyring.gpg
echo "deb [signed-by=...] https://www.kismetwireless.net/repos/apt/release/trixie trixie main" | sudo tee /etc/apt/sources.list.d/kismet.list
sudo apt install kismet
```

A RaspyJack-specific config is created at `/etc/kismet/kismet_raspyjack.conf` (binds to localhost:2501).

### 3. dump1090 (compiled from source)

[dump1090-fa](https://github.com/flightaware/dump1090) is compiled for ADS-B aircraft tracking:

```bash
git clone --depth 1 https://github.com/flightaware/dump1090
cd dump1090 && make BLADERF=no HACKRF=no LIMESDR=no
sudo cp dump1090 /usr/local/bin/
```

### 4. RTL-SDR driver (Osmocom)

For RTL-SDR Blog V4 support, the [Osmocom librtlsdr](https://gitea.osmocom.org/sdr/rtl-sdr) is built from source, replacing the Debian package. This also works with generic RTL-SDR clones.

### 5. Python packages (pip)

```bash
pip3 install --break-system-packages sgp4 smbus2
```

- `sgp4` — Satellite orbit prediction (Meteor receiver)
- `smbus2` — I2C bus access

### 6. CardputerZero extras

On CardputerZero (auto-detected): mpv, chocolate-doom, freedoom, xvfb, xdotool, bluez-alsa-utils

## Post-install

The installer configures:
- SPI and I2C enabled
- UART enabled
- DVB kernel module blacklisted (for RTL-SDR)
- Systemd services: raspyjack, raspyjack-webui, raspyjack-device

## CardputerZero-specific config

For optimal RAM on CZ, add to `/boot/firmware/config.txt`:
```
gpu_mem=16
dtoverlay=miniuart-bt
```

The `miniuart-bt` overlay frees ttyAMA0 for the GNSS module (Cap LoRa+GPS). A udev rule auto-enables `ext_5v_out` at boot to power the cap.
