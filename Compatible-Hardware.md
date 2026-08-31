# Compatible Hardware & Addons

Tested hardware that extends RaspyJack capabilities. These are affiliate links — purchasing through them supports the project at no extra cost to you.

---

## Core Device

| Device | Description | Link |
|--------|-------------|------|
| **M5Stack CardputerZero** | Main device — Raspberry Pi CM0 with keyboard, LCD, battery | [M5Stack](https://shop.m5stack.com/products/m5stack-cardputer-zero?ref=7h30th3r0n3) |
| **Raspberry Pi 3B+** | Quad-core 1 GHz | [AliExpress](https://s.click.aliexpress.com/e/_c4k1RESn) |
| **Raspberry Pi 4B** | Quad-core 1.5 GHz, 4GB | [AliExpress](https://s.click.aliexpress.com/e/_oFOHQdm) |

---

## Official Caps (M5Stack / CardputerZero)

| Cap | Chip | Features | Link |
|-----|------|----------|------|
| **Cap CC1101+NFC** | CC1101 + ST25R3916 | Sub-GHz TX/RX (112 protocols) + NFC (MIFARE, EMV, NDEF, emulation) | [M5Stack](https://shop.m5stack.com/products/cap-cc1101-nfc-for-cardputer-adv?ref=7h30th3r0n3) |
| **Cap LoRa-1262+GPS** | SX1262 + ATGM336H | LoRa 868/915MHz + GNSS (GPS/Galileo/GLONASS/BeiDou) | [M5Stack](https://shop.m5stack.com/products/cap-lora-1262-for-cardputer-adv-sx1262-atgm336h?ref=7h30th3r0n3) |

---

## SDR Receivers

| Device | Frequency Range | Features | Tested Payloads | Link |
|--------|----------------|----------|-----------------|------|
| **RTL-SDR Blog V4** | 500 kHz - 1.7 GHz | LNA, FM notch, bias-tee | SDR Suite, Scanner, Meteor, APRS, POCSAG, ADS-B | |
| **RTL-SDR Blog V4L (Lite)** | 500 kHz - 1.7 GHz | Compact version of V4 | All SDR payloads | |
| **RTL-SDR Generic Clone** | 24 MHz - 1.7 GHz | No LNA, good for ADS-B | ADS-B, Scanner, SDR Suite | |
| **Nooelec NESDR Smart** | 25 MHz - 1.7 GHz | TCXO, aluminium | All SDR payloads | |

> **Note:** The Osmocom driver is auto-installed for V4 support. Generic clones also work out of the box.

---

## SDR Antennas

| Antenna | Frequency | Use Case | Link |
|---------|-----------|----------|------|
| **1090 MHz ADS-B Antenna** | 1090 MHz | Aircraft tracking | |
| **Telescopic Wideband** | 25-1700 MHz | General SDR usage | |
| **137 MHz V-Dipole** | 137 MHz | NOAA/Meteor satellite reception | |
| **433 MHz SMA** | 433 MHz | Sub-GHz, ISM, remotes | |
| **868 MHz LoRa** | 868 MHz | LoRa, Meshtastic | |

---

## NFC / RFID Tools

| Device | Features | Tested Payloads | Link |
|--------|----------|-----------------|------|
| **Proxmark3 Easy** | RFID/NFC 125kHz + 13.56MHz, sniff, clone, brute | PM3 payloads | [AliExpress](https://s.click.aliexpress.com/e/_c30rTC9h) |
| **Proxmark3 RDV4** | Pro version, long range antenna | PM3 payloads | [AliExpress](https://s.click.aliexpress.com/e/_c30rTC9h) |
| **Chameleon Ultra** | NFC emulation multi-slot, Crypto1 attacks | Chameleon payloads | [AliExpress](https://s.click.aliexpress.com/e/_c3iQ8vrt) |
| **ACR122U** | USB NFC reader, ISO14443 | NFC read/write | |
| **PN532 Module** | NFC reader/writer I2C/SPI/UART | NFC payloads | [AliExpress](https://s.click.aliexpress.com/e/_c4M9rMUn) |

---

## WiFi Dongles

| Device | Chipset | Monitor Mode | Tested Payloads | Link |
|--------|---------|-------------|-----------------|------|
| **Alfa AWUS036ACH** | RTL8812AU | Yes | Wardriving, Deauth, Evil Twin | |
| **Alfa AWUS036ACHM** | MT7612U | Yes | Wardriving, Monitor | |
| **Alfa AWUS036ACM** | MT7612U | Yes | Wardriving, Deauth | |
| **TP-Link TL-WN722N v1** | AR9271 | Yes | Wardriving, Deauth | |

> **Important:** A monitor mode dongle is required for wardriving and WiFi attacks. The built-in CZ WiFi does not support monitor mode.

---

---

## GPS / GNSS

| Device | Chip | Features | Link |
|--------|------|----------|------|
| **Cap LoRa-1262+GPS** | ATGM336H | GPS/Galileo/GLONASS/BeiDou, 50ch, <1.5m | [M5Stack](https://shop.m5stack.com/products/cap-lora-1262-for-cardputer-adv-sx1262-atgm336h?ref=7h30th3r0n3) |

---

## Compatibility Matrix

| Payload | Required Hardware | Optional Hardware |
|---------|------------------|-------------------|
| Sub-GHz (Flipper-style) | Cap CC1101+NFC | - |
| NFC Read/Write/Clone/EMV | Cap CC1101+NFC | Proxmark3, Chameleon Ultra |
| ADS-B Radar | RTL-SDR (any) | 1090 MHz antenna |
| Radio Scanner | RTL-SDR (any) | Wideband antenna |
| Meteor Receiver | RTL-SDR (any) | 137 MHz V-dipole |
| APRS Monitor | RTL-SDR (any) | VHF antenna |
| GNSS Tracker | Cap LoRa+GPS or USB GPS | - |
| Wardriving | WiFi dongle (monitor mode) | GPS |
| Kismet Scanner | WiFi dongle | - |
| BirdNet AI | - (built-in mic) | - |
| Honeypot SIEM | - (network) | - |
| Torrent Client | - (network) | - |

---

> **Disclaimer:** Affiliate links support RaspyJack development at no extra cost to you. Only tested and validated hardware is listed here.
