# Sub-GHz CC1101

The Cap CC1101+NFC HAT provides a CC1101 Sub-GHz transceiver (300-928 MHz) for transmitting and receiving OOK/ASK/FSK signals. The `cap_flipper_subghz` payload emulates Flipper Zero's Sub-GHz functionality.

## Features

- **116 protocol decoders** — Princeton, CAME, Nice FLO, KeeLoq, Holtek, Ansonic, Legrand, GateTX, weather sensors, 27 vehicle protocols (Ford, Kia, Honda, PSA, VAG), and more
- **41 protocol encoders** — Generate signals for supported protocols
- **Flipper .sub file compatible** — Save/load/replay captures in Flipper Zero format
- **Read** — Decode incoming signals in real-time with protocol identification
- **Read RAW** — Capture raw pulse data without protocol decoding
- **Saved** — Replay saved .sub files with configurable repeat (x1-x20)
- **Decode .sub** — Load and decode Flipper .sub files
- **Frequency Analyzer** — Scan for active frequencies with peak hold
- **Add Manually** — Generate signals by selecting protocol + key + bit count
- **Bruteforce** — Sequential key bruteforce with configurable frequency/delay/repeat
- **Radio Settings** — TX power, default preset, default frequency

## TX Engine

Three-tier hybrid transmission for maximum compatibility:

1. **C native (libgpiod)** — Compiled binary with SCHED_FIFO + busy-wait for microsecond precision
2. **Python gpiod** — Fallback for non-integer TE ratios
3. **FIFO streaming** — SPI-based OOK modulation through CC1101's TX FIFO

Inter-frame gaps are automatically inserted when repeating to ensure decoder sync.

## Frequencies

Common presets: 300 MHz, 303.875 MHz, 310 MHz, 315 MHz, 390 MHz, 418 MHz, 433.075 MHz, 433.42 MHz, 433.92 MHz, 868.35 MHz, 915 MHz

## Controls

| Button | Action |
|--------|--------|
| UP/DOWN | Navigate menu / scroll |
| OK | Select / start action |
| LEFT/RIGHT | Change frequency / modulation |
| KEY1 | Switch mode |
| KEY2 | Settings / config |
| KEY3 | Back / Exit |

## Files

- `payloads/sdr/cap_flipper_subghz.py` — Main payload
- `payloads/_cc1101_driver.py` — CC1101 SPI driver
- `payloads/_cc1101_protocols.py` — Protocol encoders/decoders
- `scripts/cc1101_tx.c` — Native C TX binary
- Captures saved in `loot/CC1101/` as `.sub` files
