# Hardware

## Supported Platforms

| Platform | Display | Status |
|----------|---------|--------|
| **M5Stack CardputerZero v5** | 320x170 SPI LCD + TCA8418 keyboard | Primary target |
| **Raspberry Pi 3B+** | ST7735 128x128 SPI LCD | Supported |
| **Raspberry Pi 4** | ST7735 128x128 SPI LCD | Supported |
| **Raspberry Pi 5** | ST7735 128x128 SPI LCD | Supported |

## CardputerZero v5 Specs

- **SoC:** Raspberry Pi Compute Module 0 (BCM2710, quad-core ARM Cortex-A53)
- **RAM:** 512MB (462MB usable with `gpu_mem=16`)
- **Display:** 320x170 IPS LCD (SPI)
- **Keyboard:** TCA8418 matrix keyboard (I2C)
- **Audio:** ES8389 codec (I2S) with built-in microphone and speaker
- **Battery:** Fuel gauge BQ27220
- **IMU:** BMI270 + BMM150
- **Connectivity:** WiFi (onboard), Bluetooth (onboard), USB-C hub
- **GPIO:** IR TX/RX, SPI (for HAT caps), I2C, UART

## Hardware Expansion (Caps & HATs)

### Cap CC1101+NFC

- **CC1101** Sub-GHz transceiver (300-928 MHz) on SPI
- **ST25R3916** NFC reader/writer (13.56 MHz) on SPI
- Provides: Sub-GHz TX/RX (112 protocols), NFC MIFARE/EMV/NDEF/emulation
- Driver: `payloads/_cc1101_driver.py`, `payloads/_st25r_driver.py`

### Cap LoRa-1262+GPS

- **SX1262** LoRa transceiver (868-923 MHz)
- **ATGM336H** GNSS receiver (GPS/Galileo/GLONASS/BeiDou)
- GNSS on UART (`/dev/ttyAMA0` at 115200 bps)
- Requires `ext_5v_out` enabled (auto-configured via udev rule)
- Requires `dtoverlay=miniuart-bt` in config.txt (moves BT to mini-UART, frees ttyAMA0)
- Driver: `payloads/_gps_helper.py`

### RTL-SDR

- **RTL-SDR Blog V4/V4L** — Requires Osmocom librtlsdr driver (auto-installed)
- **Generic RTL2832U clones** — Work with standard librtlsdr
- Auto-detection and gain adjustment per model via `payloads/sdr/_sdr_core.py`
- ADS-B uses `dump1090` (compiled from source during install)

### External NFC Tools

- **Proxmark3 Easy/RDV4** — USB, drivers in `payloads/nfc_rfid/pm3_*.py`
- **Chameleon Ultra** — USB, drivers in `payloads/nfc_rfid/cu_*.py`
- **ACR122U / PN532** — USB/I2C, via `payloads/nfc_rfid/_nfc_driver.py`

### WiFi Dongles

Monitor mode required for wardriving and WiFi attacks. Tested chipsets:
- RTL8812AU (Alfa AWUS036ACH)
- MT7612U (Alfa AWUS036ACHM/ACM)
- AR9271 (TP-Link TL-WN722N v1)

## Memory Optimization

The CardputerZero v5 ships with a 256/256 MB ARM/GPU split. Add `gpu_mem=16` to `/boot/firmware/config.txt` to get 462MB usable RAM. Camera and HDMI payloads won't work at this setting.

| Setting | ARM RAM | GPU | Camera/HDMI |
|---------|---------|-----|-------------|
| Default | 227 MB | 256 MB | Yes |
| `gpu_mem=16` | 462 MB | 16 MB | No |
