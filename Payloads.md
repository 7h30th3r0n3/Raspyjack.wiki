# Payloads

RaspyJack includes 200+ payloads organized by category. All payloads work on the CardputerZero LCD and can be launched from the menu or WebUI.

## SDR (14 payloads)

| Payload | Description | Hardware |
|---------|-------------|----------|
| cap_flipper_subghz | Sub-GHz TX/RX — 116 protocols, .sub files, bruteforce | Cap CC1101 |
| cc1101_chat | Sub-GHz P2P messaging | Cap CC1101 |
| sdr_adsb | ADS-B aircraft tracker (dump1090) | RTL-SDR |
| sdr_aprs | APRS station tracker (direwolf) | RTL-SDR |
| sdr_meteor | NOAA/Meteor satellite image receiver | RTL-SDR |
| sdr_pocsag | POCSAG/FLEX pager decoder | RTL-SDR |
| sdr_replay | SDR capture & replay | RTL-SDR |
| sdr_scanner | FM/AM radio scanner | RTL-SDR |
| sdr_subghz | Sub-GHz analyzer (rtl_433) | RTL-SDR |
| sdr_suite | Full SDR: waterfall, spectrum, tuning, recording | RTL-SDR |

## NFC / RFID (29 payloads)

| Payload | Description | Hardware |
|---------|-------------|----------|
| cap_flipper_nfc | NFC Read/Write/Clone/Emulate/EMV/NDEF | Cap CC1101+NFC (ST25R3916) |
| nfc_reader | Basic NFC tag reader | PN532/ACR122U |
| nfc_cloner | Clone NFC tags | PN532/ACR122U |
| nfc_emv | EMV contactless card reader | PN532/ACR122U |
| nfc_bruteforce | MIFARE key bruteforce | PN532/ACR122U |
| nfc_crack | MIFARE Crypto1 attack | PN532/ACR122U |
| nfc_ndef_writer | Write NDEF records to tags | PN532/ACR122U |
| cu_autopwn | Chameleon Ultra auto-attack | Chameleon Ultra |
| cu_clone | Chameleon Ultra clone card | Chameleon Ultra |
| cu_slot_manager | Chameleon Ultra slot management | Chameleon Ultra |
| pm3_autopwn | Proxmark3 auto-attack | Proxmark3 |
| pm3_lf_reader | Proxmark3 LF reader | Proxmark3 |
| pm3_lf_clone | Proxmark3 LF clone | Proxmark3 |
| pm3_sniff | Proxmark3 sniff | Proxmark3 |

## WiFi (19 payloads)

| Payload | Description |
|---------|-------------|
| deauth | WiFi deauthentication |
| evil_twin | Evil Twin AP |
| captive_portal | Captive portal phishing |
| handshake_hunter | WPA handshake capture |
| pmkid_grab | PMKID capture |
| wps_pixie | WPS Pixie Dust attack |
| karma_ap | Karma access point |
| wardriving | GPS-mapped WiFi scanning |
| espnow_evil_master | ESP-NOW evil master |
| dead_drop | P2P file transfer |
| wifi_survey | Passive WiFi survey |
| ssid_pool | SSID beacon flood |

## Network (35 payloads)

| Payload | Description |
|---------|-------------|
| arp_mitm | ARP MITM attack |
| dns_hijack | DNS hijacking |
| dhcp_starve | DHCP starvation |
| vlan_hopper | VLAN hopping |
| net_doctor | Passive L2/L3 issue detector |
| port_scanner | TCP port scanner |
| traffic_analyzer | Live traffic analysis |
| rogue_dhcp_wpad | Rogue DHCP + WPAD proxy |
| syn_flood | SYN flood |
| *+ 26 more* | See `payloads/network/` |

## Bluetooth (9 payloads)

| Payload | Description |
|---------|-------------|
| ble_spam | BLE advertisement spam |
| ble_scanner | BLE device scanner |
| ble_beacon_flood | BLE beacon flood |
| bt_dos | Bluetooth DoS |
| whisperpair | Bluetooth WhisperPair |
| glasses_counter | Smart glasses detector |
| wall_of_flippers | Flipper Zero detector |

## Reconnaissance (54 payloads)

| Payload | Description |
|---------|-------------|
| wardriving | GPS WiFi scanner with WebUI map |
| kismet_scanner | Kismet WiFi/BT scanner |
| honeypot_siem | Honeypot SIEM (40+ patterns) |
| autoNmapScan | Automated Nmap scanning |
| cctv_scanner | IP camera discovery |
| gobuster_dir | Web directory bruteforce |
| shodan_query | Shodan search |
| *+ 47 more* | See `payloads/reconnaissance/` |

## Credentials (12 payloads)

ssh_bruteforce, ftp_bruteforce, wpa_cracker, ntlm_relay, kerberoast, pass_the_hash, cred_sniffer_multi, default_creds_scanner, http_cred_sniffer, ntlm_cracker, snmp_walk, telnet_grabber

## AI (5 payloads)

| Payload | Description |
|---------|-------------|
| birdnet | Bird species identification by sound |
| speech_to_text | Voice recognition |
| network_anomaly | Network anomaly detection |
| object_detector | Camera object detection |
| voice_journal | Voice notes |

## Games (33 payloads)

doom, tetris, snake, pacman, space_invaders, asteroids, 2048, pong, frogger, minesweeper, flappy, breakout, connect4, simon, sokoban, puzzle, tictactoe, war, text_adventure, lemmings, opentyrian, bomberman, caveexpress, doodle_jump, cyber_swarm, neon_bikes, glitch_runner, labyrinth, marble_maze, conways_game_of_life, firewall_defense, boy_emulator, 1988

## Utilities (77 payloads)

youtube, torrent_client, tv, video_player, winamp_player, camera, surveillance, qr_scanner, qr_generator, calculator, weather, alarm_clock, morse_code, system_monitor, hw_test, brightness, hdmi_mirror, GPS_Doctor, gps_check, iss_tracker, map_viewer, map_downloader, WigleStats, birdnet, tape_recorder, auto_update, m5burner, *+ 50 more*

## Hardware (13 payloads)

gnss_skyplot, gps_live, gps_tracker, gps_config, mobile_gps, battery_monitor, i2c_scanner, imu_monitor, gpio_tripwire, led_control, tagtinker_esl, nfc_reader, lte_configure

## Evasion (6), Exfiltration (12), Remote Access (9), USB (6)

See the respective directories under `payloads/`.
