# SDR Suite

RaspyJack supports RTL-SDR receivers (including Blog V4) for radio reception. Multiple SDR payloads cover different use cases.

## Hardware

- **RTL-SDR Blog V4/V4L** — Auto-detected, gain adjusted for built-in LNA
- **Generic RTL2832U clones** — Supported with standard gain
- **Nooelec NESDR** — Supported
- Detection and gain management via `payloads/sdr/_sdr_core.py`

## Payloads

### SDR Suite (`sdr_suite`)
Full-featured SDR receiver:
- Spectrum display with waterfall
- Manual frequency tuning
- AM/FM/USB/LSB demodulation
- Recording to file
- Bookmarks

### ADS-B Radar (`sdr_adsb`)
Aircraft tracking on 1090 MHz:
- Uses dump1090 for decoding (auto-fallback to rtl_adsb)
- Aircraft database with registration, type, operator lookup
- Airline and route lookup from callsign
- WebUI radar map with real-time positions
- Session recording

### Radio Scanner (`sdr_scanner`)
FM/AM radio scanner:
- Preconfigured bands (FM broadcast, Airband, Marine, PMR446, etc.)
- Audio output through ALSA
- Signal strength display

### Meteor/NOAA Receiver (`sdr_meteor`)
Weather satellite image reception:
- NOAA APT and Meteor M2 LRPT
- Pass prediction using TLE + sgp4
- Auto-capture scheduler
- Image processing via satdump
- WebUI with satellite map and gallery

### APRS Monitor (`sdr_aprs`)
Amateur radio packet monitoring:
- Direwolf as TNC
- Station map with distance/bearing
- Message decode
- WebUI live map

### POCSAG Decoder (`sdr_pocsag`)
Pager message decoder:
- rtl_fm + multimon-ng pipeline
- POCSAG and FLEX protocols
- Message history with timestamps

### Sub-GHz Analyzer (`sdr_subghz`)
433/868 MHz device decoder:
- rtl_433 backend
- ISM band sensor decoding
- Weather stations, tire pressure, door sensors

### SDR Replay (`sdr_replay`)
Capture and replay IQ files:
- Record raw IQ data
- Replay via rpitx (if available)

## WebUI Pages

| Page | URL | Description |
|------|-----|-------------|
| SDR Radio | `/sdr.html` | Waterfall, spectrum, tuning |
| ADS-B Radar | `/adsb.html` | Aircraft map with sessions |
| Meteor Receiver | `/noaa.html` | Satellite passes and gallery |
| APRS Monitor | `/aprs.html` | Station map |
| Radio Scanner | `/scanner.html` | Band scanning |

## Auto-install

Missing dependencies (direwolf, multimon-ng, sgp4, dump1090) are automatically installed on first use via `payloads/_dep_helper.py`.
