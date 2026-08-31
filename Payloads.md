<div align="center">

# 🧩 Payloads

**233 payloads across 13 categories**

</div>

---

## 💡 What Are Payloads?
Payloads are **standalone Python scripts** stored in `payloads/<category>/`. RaspyJack scans this folder at runtime and builds the **Payload** menu automatically.

**Anyone can add a payload**:
1. Create a new `.py` file in any `payloads/<category>/` subfolder.
2. Use the LCD + buttons like the examples (see `examples/example_show_buttons.py`).
3. It will appear automatically in the Payload menu.

---

## 🧪 How to Create Your Own

<ol>
  <li>Copy <code>payloads/examples/_payload_template.py</code> and rename it.</li>
  <li>Place it in the appropriate category folder (e.g. <code>payloads/wifi/</code>).</li>
  <li>Keep the <code>KEY3</code> exit behavior (clean return to RaspyJack).</li>
  <li>Use <code>ScaledDraw</code> and <code>scaled_font()</code> from <code>payloads/_display_helper</code> so your payload works on <b>both 128x128 and 240x240 screens</b>.</li>
  <li>Test manually: <code>python3 payloads/&lt;category&gt;/your_payload.py</code>.</li>
  <li>Restart RaspyJack to refresh the Payload menu.</li>
</ol>

---

## 🖥️ Dual-Display Support

RaspyJack supports two LCD screens from the same codebase:

| Display | Chip | Resolution |
|---------|------|------------|
| 1.44" (original) | ST7735S | 128x128 |
| 1.3" | ST7789 | 240x240 |

The active screen is set in `gui_conf.json` under `DISPLAY.type`. To make your payload work on both screens, follow these rules:

### For UI/tool payloads (status screens, info panels, menus)

Use **`ScaledDraw`** instead of `ImageDraw.Draw`. Write all coordinates as if the screen is 128x128 — they will be automatically scaled to the actual resolution.

```python
from payloads._display_helper import ScaledDraw, scaled_font

img = Image.new("RGB", (WIDTH, HEIGHT), "black")  # use actual LCD size
d = ScaledDraw(img)           # drop-in replacement for ImageDraw.Draw
font = scaled_font()          # readable font at any resolution

d.text((4, 2), "Header", font=font, fill="white")        # 128-base coords
d.rectangle((0, 0, 127, 13), fill="#111")                 # use 127, NOT WIDTH-1
d.text((2, 117), "Footer text", font=font, fill="#888")   # use 117, NOT HEIGHT-11
```

> **Important:** In draw calls, always use **128-base values** (0-127). Never use `WIDTH` or `HEIGHT` in `d.text()`, `d.rectangle()`, etc. — `ScaledDraw` handles the scaling. Only use `WIDTH`/`HEIGHT` for `Image.new()` and `LCD.LCD_ShowImage()`.

### For game payloads (pixel-precise logic, collision detection)

Games mix drawing and logic coordinates. Use **regular `ImageDraw.Draw`**, render at 128x128 internally, then resize:

```python
_GAME_W, _GAME_H = 128, 128  # internal render resolution

img = Image.new("RGB", (_GAME_W, _GAME_H), "black")
d = ImageDraw.Draw(img)       # regular Draw, no scaling
d.rectangle((0, 0, 127, 10), fill="green")

# Resize to LCD before showing
if _GAME_W != WIDTH or _GAME_H != HEIGHT:
    img = img.resize((WIDTH, HEIGHT), Image.NEAREST)
LCD.LCD_ShowImage(img, 0, 0)
```

### For mixed payloads (e.g. camera grid + overlays)

When some coordinates are dynamic (calculated from `WIDTH`/`HEIGHT`) and others are 128-base:
- Use `ImageDraw.Draw` (not `ScaledDraw`) for the dynamic parts
- Use `ScaledDraw` for the 128-base overlay parts

---

## 🧰 Minimal Template
```python
#!/usr/bin/env python3
import os, sys, time
sys.path.append(os.path.abspath(os.path.join(__file__, '..', '..', '..')))

import RPi.GPIO as GPIO
import LCD_1in44, LCD_Config
from PIL import Image, ImageDraw, ImageFont
from payloads._display_helper import ScaledDraw, scaled_font
from payloads._input_helper import get_button

PINS = {"UP": 6, "DOWN": 19, "LEFT": 5, "RIGHT": 26,
        "OK": 13, "KEY1": 21, "KEY2": 20, "KEY3": 16}
GPIO.setmode(GPIO.BCM)
for pin in PINS.values():
    GPIO.setup(pin, GPIO.IN, pull_up_down=GPIO.PUD_UP)

LCD = LCD_1in44.LCD()
LCD.LCD_Init(LCD_1in44.SCAN_DIR_DFT)
WIDTH, HEIGHT = LCD.width, LCD.height
font = scaled_font()

try:
    while True:
        btn = get_button(PINS, GPIO)
        if btn == "KEY3":
            break
        img = Image.new("RGB", (WIDTH, HEIGHT), "black")
        d = ScaledDraw(img)
        d.text((6, 6), "Hello Payload", font=font, fill="#00FF00")
        LCD.LCD_ShowImage(img, 0, 0)
        time.sleep(0.05)
finally:
    LCD.LCD_Clear()
    GPIO.cleanup()
```

---

## 🎨 Adding Icons to Payloads

Each payload and category can have a FontAwesome icon displayed in the menu. Icons are defined in `menu_icons.json` at the root of the project.

### How to add an icon

Edit `menu_icons.json` and add your payload name (with a leading space) in the `payloads` section:

```json
{
    "payloads": {
        " my_new_payload": "\uf002"
    }
}
```

### Finding icon codes

Browse [FontAwesome 6 Solid](https://fontawesome.com/v6/search?o=r&s=solid) icons. Click an icon, copy the Unicode value (e.g. `f002` for the search icon), and use it as `\uXXXX` in the JSON.

> **Important:** Only use **FA Solid** icons (`fa-solid-900.ttf`). FA Brands icons (bluetooth, usb, discord, etc.) are in a separate font file and won't render.

### File structure

```json
{
    "main_menu":   { " Menu Item": "\uXXXX" },
    "categories":  { " Category Name": "\uf07b" },
    "payloads":    { " payload_name": "\uXXXX" }
}
```

- **Categories** use the folder icon (`\uf07b`) by default
- **Payloads** without an icon entry will display text only (no icon)

---

## 📊 Category Overview

<table align="center">
  <tr><th>Category</th><th>Count</th><th>Description</th></tr>
  <tr><td>📡 WiFi</td><td>18</td><td>WiFi attacks, captive portal, deauth, WPA capture, WPS, raspygotchi, ESP-NOW master, Unitree robot pentester</td></tr>
  <tr><td>🌐 Network</td><td>34</td><td>L2-L4 attacks, firewall switcher, antenna diagnostics, goodportal, printer prank</td></tr>
  <tr><td>🔑 Credentials</td><td>12</td><td>Credential harvesting, brute-force, cracking, Kerberoasting, PtH</td></tr>
  <tr><td>🔵 Bluetooth</td><td>7</td><td>BLE/BT scanning, spoofing, replay, spam, DoS</td></tr>
  <tr><td>🔌 USB</td><td>6</td><td>USB gadget attacks: HID injection, keylogger, MITM</td></tr>
  <tr><td>📤 Exfiltration</td><td>11</td><td>Data exfil: HTTP, DNS, BLE, Discord, SMB, FTP, USB, Dropbox, DuckyScript</td></tr>
  <tr><td>🥷 Evasion</td><td>6</td><td>Stealth: MAC spoof, log cleaning, fingerprint spoof</td></tr>
  <tr><td>🔗 Remote Access</td><td>9</td><td>Reverse shells, SSH tunnels, SOCKS proxy, Discord C2, HTTPS stealth shell</td></tr>
  <tr><td>🔍 Reconnaissance</td><td>46</td><td>Scanning, OSINT, Shodan, AP/client stats, flock detection, Norse recon suite</td></tr>
  <tr><td>🛠️ Utilities</td><td>49</td><td>Net tools, weather, IRC, morse, translator, hackstats, favorites, video player, interface manager, and more</td></tr>
  <tr><td>🔧 Hardware</td><td>7</td><td>GPIO, I2C, NFC, GPS, LED, LTE modem, mobile GPS</td></tr>
  <tr><td>🎮 Games</td><td>25</td><td>Pac-Man, Tetris, Snake, Tron, LLM adventure, labyrinth, puzzle, war, and more</td></tr>
  <tr><td>📝 Examples</td><td>1</td><td>Payload template and button demo</td></tr>
  <tr><td>📶 NFC / RFID</td><td>26</td><td>NFC read/write/clone/emulate, EMV reader, MIFARE Classic/Ultralight, NDEF, Chameleon Ultra, Proxmark3, key cracking</td></tr>
  <tr><td>📻 SDR</td><td>10</td><td>Sub-GHz CC1101 (112 protocols), ADS-B radar, APRS, Meteor satellite, POCSAG pager, radio scanner, SDR suite</td></tr>
  <tr><td>🤖 AI</td><td>5</td><td>BirdNET bird identification, speech-to-text, object detection, network anomaly, voice journal</td></tr>
</table>

---

## 📡 WiFi (18)

All WiFi attack payloads require a **USB WiFi dongle with monitor mode** (e.g. Alfa AWUS036ACH). The onboard wlan0 is reserved for the WebUI.

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>captive_portal</td><td>Advanced captive portal with template selection, lifecycle management, SSID editor, MAC whitelist, and portal selection</td><td>hostapd, dnsmasq-base</td></tr>
  <tr><td>deauth</td><td>Multi-target WiFi deauthentication attack</td><td>aircrack-ng</td></tr>
  <tr><td>espnow_evil_master</td><td>ESP-NOW receiver for ESP32-C5 slave: wardriving (Wigle CSV + GPS) and handshake capture (PCAP) via monitor mode. Multi-dashboard: Live Feed, Stats, 2.4GHz channels, 5GHz channels, Sniff channel map</td><td>scapy</td></tr>
  <tr><td>evil_twin</td><td>Clone a target AP with quick-clone mode (LEFT = 1-click clone)</td><td>hostapd, dnsmasq-base</td></tr>
  <tr><td>event_triggers</td><td>Event monitoring system: deauth flood detection, client connect alerts, MAC triggers, auth capture alerts</td><td>tcpdump</td></tr>
  <tr><td>handshake_hunter</td><td>WPA2 handshake capture with dedup, visual flash alert, optional Hashtopolis auto-upload</td><td>scapy, aircrack-ng</td></tr>
  <tr><td>karma_ap</td><td>Monitor probe requests, launch rogue AP using most-probed SSID</td><td>hostapd, dnsmasq-base, tcpdump</td></tr>
  <tr><td>pmkid_grab</td><td>Capture PMKID hashes from WPA2 APs (no client needed)</td><td>scapy, aircrack-ng</td></tr>
  <tr><td>ssid_pool</td><td>Broadcast fake SSIDs + chaos mode (mdk3/mdk4 beacon flood with 50 funny SSIDs)</td><td>scapy, mdk4 (optional)</td></tr>
  <tr><td>wifi_alert</td><td>Airspace monitor — alert when target MAC/SSID appears or disappears</td><td>scapy, requests</td></tr>
  <tr><td>wifi_handshake_auto</td><td>Automatic continuous handshake capture with optional deauth assist</td><td>scapy</td></tr>
  <tr><td>wifi_probe_dump</td><td>Passive probe logger + Top N SSIDs view + device detail drill-down</td><td>—</td></tr>
  <tr><td>wifi_survey</td><td>Live WiFi recon dashboard: APs, clients, channels, signal</td><td>scapy</td></tr>
  <tr><td>wpa_enterprise_evil</td><td>WPA-Enterprise evil twin with built-in fake RADIUS server</td><td>hostapd, dnsmasq-base</td></tr>
  <tr><td>wps_pixie</td><td>WPS Pixie Dust + online PIN brute-force</td><td>reaver</td></tr>
  <tr><td>raspygotchi</td><td>Automated WiFi handshake hunter with animated pixel art face, channel hopping, deauth, PMKID capture, stealth mode</td><td>scapy, aircrack-ng</td></tr>
  <tr><td>unitree_pwn</td><td>Unitree robot security tester (Go1/Go2/B2/H1/G1): WiFi scan, default cred brute-force (CVE-2025-2894), service discovery, UDP remote control</td><td>sshpass</td></tr>
</table>

---

## 🌐 Network (34)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>antenna_check</td><td>WiFi antenna diagnostics: driver, bands, channels, modes, signal test</td><td>—</td></tr>
  <tr><td>arp_dos</td><td>CAM table overflow — force switch into hub mode for passive sniffing</td><td>—</td></tr>
  <tr><td>arp_mitm</td><td>Dedicated ARP MITM with IP forwarding, DNS intercept, connection logging</td><td>—</td></tr>
  <tr><td>cdp_spoof</td><td>CDP/LLDP spoofing to impersonate a Cisco switch or VoIP phone</td><td>—</td></tr>
  <tr><td>dhcp_snoop</td><td>Passive DHCP snooping — discover clients, servers, leases</td><td>—</td></tr>
  <tr><td>dhcp_starve</td><td>DHCP starvation attack (exhaust address pool)</td><td>—</td></tr>
  <tr><td>dhcpv6_rogue</td><td>Rogue DHCPv6 server for IPv6 MITM (Windows prefers DHCPv6)</td><td>—</td></tr>
  <tr><td>dns_hijack</td><td>Active DNS hijacking with domain-to-IP spoofing rules</td><td>—</td></tr>
  <tr><td>hsrp_takeover</td><td>HSRP/VRRP active router takeover (priority 255)</td><td>—</td></tr>
  <tr><td>icmp_redirect</td><td>ICMP Redirect attack — reroute traffic without ARP spoofing</td><td>—</td></tr>
  <tr><td>igmp_snoop</td><td>IGMP snooping — discover active multicast groups (VoIP, streaming)</td><td>—</td></tr>
  <tr><td>ipv6_ra_attack</td><td>IPv6 Router Advertisement spoofing — become default IPv6 gateway</td><td>—</td></tr>
  <tr><td>lldp_recon</td><td>Passive LLDP/CDP listener — discover switches, models, firmware, VLANs</td><td>—</td></tr>
  <tr><td>llmnr_query_inject</td><td>Active LLMNR/NBT-NS query injection to trigger hash captures</td><td>—</td></tr>
  <tr><td>mdns_poison</td><td>mDNS/DNS-SD spoofing — impersonate printers, AirPlay, file shares</td><td>—</td></tr>
  <tr><td>nac_bypass</td><td>802.1X/NAC bypass via transparent bridge + MAC/IP clone</td><td>2 Ethernet interfaces, bridge-utils, ebtables</td></tr>
  <tr><td>nbns_spoof</td><td>NetBIOS Name Service spoofing (complements Responder)</td><td>—</td></tr>
  <tr><td>network_tap</td><td>Pure passive bridge tap with real-time protocol statistics</td><td>2 Ethernet interfaces, bridge-utils</td></tr>
  <tr><td>port_scanner</td><td>Fast SYN port scanner using scapy (lighter than nmap)</td><td>—</td></tr>
  <tr><td>proxy_arp</td><td>Subnet-wide proxy ARP — intercept all traffic for a subnet</td><td>—</td></tr>
  <tr><td>rogue_dhcp_wpad</td><td>Rogue DHCP server with WPAD option 252 poisoning</td><td>—</td></tr>
  <tr><td>rogue_gateway</td><td>Multi-vector gateway takeover: ARP + DHCP + IPv6 RA simultaneously</td><td>—</td></tr>
  <tr><td>silent_bridge</td><td>Stealth L2 bridge + tcpdump capture + tshark protocol counters</td><td>2 active interfaces</td></tr>
  <tr><td>ssdp_spoof</td><td>UPnP/SSDP spoofing with credential-harvesting login page</td><td>—</td></tr>
  <tr><td>stp_root_claim</td><td>STP root bridge takeover (BPDU priority 0)</td><td>—</td></tr>
  <tr><td>syn_flood</td><td>SYN flood for service resilience testing</td><td>—</td></tr>
  <tr><td>tcp_rst_inject</td><td>TCP RST injection to kill specific active connections</td><td>—</td></tr>
  <tr><td>traffic_analyzer</td><td>Real-time traffic dashboard: bandwidth, protocols, top connections, DNS</td><td>—</td></tr>
  <tr><td>trunk_dump</td><td>DTP trunk negotiation + multi-VLAN traffic dump</td><td>—</td></tr>
  <tr><td>vlan_hopper</td><td>VLAN hopping via 802.1Q double-tagging and DTP spoofing</td><td>—</td></tr>
  <tr><td>firewall_switcher</td><td>Quick iptables preset switcher: OPEN, STEALTH, BLOCK-ALL, CUSTOM</td><td>—</td></tr>
  <tr><td>goodportal</td><td>Whitelist portal: DNS redirect with MAC-based whitelist, whitelisted MACs get full internet</td><td>dnsmasq</td></tr>
  <tr><td>paper_pusher</td><td>Network printer prank: discover printers via nmap, send text via JetDirect port 9100</td><td>nmap</td></tr>
  <tr><td>wpad_proxy</td><td>WPAD proxy injection + transparent HTTP proxy logging URLs/credentials</td><td>dnsmasq-base</td></tr>
</table>

---

## 🔑 Credentials (12)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>cred_sniffer_multi</td><td>Passive multi-protocol credential sniffer (FTP, Telnet, SMTP, POP3, IMAP, HTTP, LDAP, Kerberos, SMB)</td><td>—</td></tr>
  <tr><td>ftp_bruteforce</td><td>FTP credential brute-force with built-in 50-pair wordlist</td><td>—</td></tr>
  <tr><td>http_cred_sniffer</td><td>Passive HTTP credential extraction (Basic Auth, POST forms, cookies) during MITM</td><td>—</td></tr>
  <tr><td>ntlm_cracker</td><td>Crack NTLM hashes from Responder logs using John the Ripper</td><td>john</td></tr>
  <tr><td>ntlm_relay</td><td>NTLM relay attack using vendored Responder</td><td>Responder</td></tr>
  <tr><td>snmp_walk</td><td>SNMP community string brute-force + MIB walk</td><td>—</td></tr>
  <tr><td>ssh_bruteforce</td><td>SSH credential spray with built-in wordlist</td><td>sshpass</td></tr>
  <tr><td>telnet_grabber</td><td>Telnet banner grab + default credential testing (IoT/routers)</td><td>—</td></tr>
  <tr><td>wpa_cracker</td><td>WPA/WPA2 cracker via aircrack-ng: single target, network selection (multi-network PCAPs), batch "Crack All" mode with dedup. Supports handshakes + PMKID. Scans loot/Handshakes, loot/Pwnagotchi, loot/ESPNow</td><td>aircrack-ng</td></tr>
  <tr><td>default_creds_scanner</td><td>Multi-protocol default credential scanner (SSH/FTP/Telnet/HTTP/SNMP/MySQL)</td><td>sshpass, scapy</td></tr>
  <tr><td>kerberoast</td><td>Kerberoasting + AS-REP Roasting via impacket</td><td>impacket</td></tr>
  <tr><td>pass_the_hash</td><td>Pass-the-Hash with captured NTLM hashes, remote enum + exec</td><td>smbclient, impacket</td></tr>
</table>

---

## 🔵 Bluetooth (7)

All Bluetooth payloads require a **Bluetooth adapter** (hci0, usually built-in on Raspberry Pi).

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>ble_beacon_flood</td><td>Flood fake iBeacon/Eddystone BLE advertisements</td><td>—</td></tr>
  <tr><td>ble_mitm</td><td>BLE GATT MITM proxy — intercept traffic between peripheral and app</td><td>bluez, gatttool</td></tr>
  <tr><td>ble_replay</td><td>Record and replay BLE GATT write sequences</td><td>gatttool</td></tr>
  <tr><td>ble_scanner</td><td>Continuous BLE scanner dashboard with RSSI tracking</td><td>—</td></tr>
  <tr><td>ble_spam</td><td>BLE popup spam: iOS (Proximity Pairing), Android (FastPair), Windows (Swift Pair)</td><td>—</td></tr>
  <tr><td>bt_audio_inject</td><td>Inject audio on unprotected Bluetooth A2DP speakers</td><td>pulseaudio-module-bluetooth</td></tr>
  <tr><td>bt_dos</td><td>Bluetooth L2CAP ping flood DoS</td><td>bluez (l2ping)</td></tr>
</table>

---

## 🔌 USB (6)

USB gadget payloads require a **Pi Zero USB OTG port** connected to the target.

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>badusb_detector</td><td>Detect suspicious USB HID/storage insertion events</td><td>python3-evdev, pyudev</td></tr>
  <tr><td>ducky_library</td><td>Browse and execute DuckyScript payloads from hid_scripts/</td><td>hid_injector gadget</td></tr>
  <tr><td>hid_injector</td><td>USB HID keyboard injection (BadUSB) with DuckyScript support</td><td>USB OTG, configfs</td></tr>
  <tr><td>usb_ethernet_mitm</td><td>USB Ethernet gadget MITM — target sees Pi as network adapter</td><td>USB OTG, dnsmasq</td></tr>
  <tr><td>usb_keylogger</td><td>Transparent USB HID keylogger proxy (keyboard to Pi to host)</td><td>2 USB ports, python3-evdev</td></tr>
  <tr><td>usb_mass_storage</td><td>Present Pi as USB flash drive with custom FAT32 image</td><td>USB OTG</td></tr>
</table>

---

## 📤 Exfiltration (11)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>auto_loot_exfil</td><td>Daemon watching loot/ — auto-exfil new files via Discord/HTTP/DNS</td><td>Channel config</td></tr>
  <tr><td>ble_exfil</td><td>Ultra-stealth BLE advertisement data exfiltration (no WiFi needed)</td><td>BT adapter</td></tr>
  <tr><td>dns_tunnel</td><td>DNS exfiltration via base32 subdomain encoding</td><td>External DNS domain</td></tr>
  <tr><td>exfil_ftp</td><td>Mini FTP server serving loot/ directory</td><td>pyftpdlib (optional)</td></tr>
  <tr><td>exfil_smb</td><td>SMB share for loot, or upload to remote share</td><td>impacket-smbserver or smbclient</td></tr>
  <tr><td>exfil_usb</td><td>Auto-copy loot to USB drive on insertion</td><td>pyudev</td></tr>
  <tr><td>exfiltrate_discord</td><td>Zip loot + Responder logs and upload to Discord webhook</td><td>Discord webhook URL</td></tr>
  <tr><td>http_exfil</td><td>HTTP/HTTPS chunked POST exfiltration to configurable server</td><td>Edit config/http_exfil/config.json</td></tr>
  <tr><td>dropbox_upload</td><td>Upload loot to Dropbox via API v2 (OAuth2 token, chunked upload for large files)</td><td>Dropbox API token</td></tr>
  <tr><td>icmp_tunnel</td><td>ICMP covert channel — encode data in echo request payloads</td><td>Target IP</td></tr>
  <tr><td>reverse_ducky</td><td>DuckyScript reverse shell generator for Windows/Linux/Mac targets</td><td>—</td></tr>
</table>

---

## 🥷 Evasion (6)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>fingerprint_spoof</td><td>TCP/IP stack fingerprint spoofing — presets: Linux, Windows, macOS, Cisco, Printer</td><td>—</td></tr>
  <tr><td>log_cleaner</td><td>Selective forensic artifact cleanup (history, journal, ARP cache, logs)</td><td>—</td></tr>
  <tr><td>mac_randomizer</td><td>Randomize, restore, or clone MAC addresses on any interface</td><td>—</td></tr>
  <tr><td>stealth_mode</td><td>One-click stealth: disable LEDs, reduce WiFi power, randomize MACs, flush logs</td><td>—</td></tr>
  <tr><td>timing_evasion</td><td>Network timing randomizer via tc qdisc jitter (bypass timing-based IDS)</td><td>—</td></tr>
  <tr><td>traffic_shaper</td><td>Traffic shaping during MITM to keep latency below suspicious thresholds</td><td>—</td></tr>
</table>

---

## 🔗 Remote Access (9)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>pagecord</td><td>Bi-directional Discord C2 bot: exec commands, upload/download files, send status, screenshots</td><td>Discord bot token</td></tr>
  <tr><td>pivot_proxy</td><td>SOCKS5 proxy for network pivoting (accessible via Tailscale)</td><td>—</td></tr>
  <tr><td>port_forwarder</td><td>TCP port forwarder with multiple forwarding rules</td><td>—</td></tr>
  <tr><td>reverse_shell_gen</td><td>Generate reverse shell one-liners (bash, Python, PS, PHP, Perl, nc) + HTTP server + listener</td><td>—</td></tr>
  <tr><td>reverse_ssh</td><td>Persistent reverse SSH tunnel with auto-reconnection</td><td>autossh</td></tr>
  <tr><td>persistence_planter</td><td>Post-exploitation persistence (schtask/regkey/service/startup) + cleanup</td><td>impacket, smbclient</td></tr>
  <tr><td>shell</td><td>Interactive bash terminal on LCD via USB keyboard</td><td>python3-evdev</td></tr>
  <tr><td>stealthlink</td><td>HTTPS stealth reverse shell with keepalive polling and exponential backoff</td><td>HTTPS server</td></tr>
  <tr><td>tailscale_control</td><td>Tailscale VPN control and monitoring from LCD</td><td>Tailscale installed</td></tr>
</table>

---

## 🔍 Reconnaissance (46)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>ad_recon</td><td>Active Directory LDAP enumeration (users, groups, computers, GPOs)</td><td>Network access to DC</td></tr>
  <tr><td>analyzer</td><td>Real-time RF spectrum analyzer with channel filters</td><td>—</td></tr>
  <tr><td>ap_hackstats</td><td>AP statistics dashboard: clients, data, power, channel (via airodump-ng)</td><td>aircrack-ng</td></tr>
  <tr><td>arp_scan_stealth</td><td>Stealthy ARP scanner + ARP table display with color-coded states</td><td>—</td></tr>
  <tr><td>autoNmapScan</td><td>On-demand or periodic Nmap scans with LCD display</td><td>nmap</td></tr>
  <tr><td>auto_recon</td><td>Plug-and-pwn: automatic ARP scan + nmap + Discord exfil (zero interaction)</td><td>Discord webhook (optional)</td></tr>
  <tr><td>bt_scan_classic</td><td>Bluetooth Classic device discovery + SDP service enumeration</td><td>BT adapter</td></tr>
  <tr><td>cam_finder</td><td>Security camera detection by OUI filtering during WiFi scan</td><td>—</td></tr>
  <tr><td>cctv_scanner</td><td>8-stage CCTV camera discovery: port scan, fingerprint, default creds, stream detect</td><td>requests</td></tr>
  <tr><td>cctv_viewer</td><td>Live MJPEG stream viewer on LCD — switch between cameras, grid 2x2, zoom</td><td>requests, cctv_live.txt</td></tr>
  <tr><td>rtsp_viewer</td><td>RTSP/MJPEG live stream viewer with grid 2x2, zoom, recording</td><td>requests</td></tr>
  <tr><td>cert_scanner</td><td>TLS certificate scanner — extract CN, SAN, issuer, detect internal hostname leaks</td><td>—</td></tr>
  <tr><td>device_scout</td><td>WiFi + BLE device scanner with anti-surveillance tracker detection</td><td>—</td></tr>
  <tr><td>dns_leaker</td><td>Passive DNS/NBNS traffic monitor for network service discovery</td><td>—</td></tr>
  <tr><td>gatt_enum</td><td>BLE GATT service and characteristic enumerator</td><td>BT adapter, gatttool</td></tr>
  <tr><td>client_hackstats</td><td>Client WiFi statistics: probes, associations, packets, OUI vendor lookup</td><td>aircrack-ng</td></tr>
  <tr><td>curly</td><td>Interactive HTTP probe: GET/POST/HEAD/OPTIONS, color-coded status, scrollable response</td><td>curl</td></tr>
  <tr><td>ethernet_recon</td><td>Ethernet interface recon: host discovery, nmap scan on found hosts</td><td>arp-scan, nmap</td></tr>
  <tr><td>examine_ap</td><td>Detailed AP examination: band, clients, encryption, cipher, signal, beacons</td><td>aircrack-ng</td></tr>
  <tr><td>flock_detect</td><td>Device flock detector: find groups of devices moving together via probe correlation</td><td>tcpdump</td></tr>
  <tr><td>handshake_quality</td><td>WPA handshake quality checker: GOOD/PARTIAL/BAD rating for .cap files</td><td>aircrack-ng, tcpdump</td></tr>
  <tr><td>honeypot</td><td>Multi-port TCP honeypot + rogue AP detection (evil twin and corporate suspects)</td><td>—</td></tr>
  <tr><td>mac_lookup</td><td>MAC address OUI vendor lookup (auto-downloads IEEE database)</td><td>Internet (first run)</td></tr>
  <tr><td>navarro</td><td>Username OSINT checker across 25+ platforms</td><td>—</td></tr>
  <tr><td>network_mapper</td><td>Visual network topology map rendered on LCD</td><td>—</td></tr>
  <tr><td>passive_os_detect</td><td>p0f-style passive OS fingerprinting from TCP SYN characteristics</td><td>—</td></tr>
  <tr><td>service_banner</td><td>Fast service banner grabber on common ports (21, 22, 80, 443, etc.)</td><td>—</td></tr>
  <tr><td>smb_probe</td><td>Scan subnet for SMB (TCP 445) hosts</td><td>—</td></tr>
  <tr><td>sniff_creds_live</td><td>Dashboard aggregating ALL captured credentials from every payload</td><td>—</td></tr>
  <tr><td>spycam_detector</td><td>Hidden camera detection via WiFi SSID patterns and manufacturer OUIs</td><td>USB WiFi dongle</td></tr>
  <tr><td>subnet_mapper</td><td>Complete subnet mapping: ARP + ports + OS + services in one pass</td><td>nmap</td></tr>
  <tr><td>wall_of_flippers</td><td>Flipper Zero BLE threat detection and tracking</td><td>BT adapter</td></tr>
  <tr><td>wardriving</td><td>WiFi network discovery with GPS logging (JSON/CSV/KML export)</td><td>scapy, gpsd (optional)</td></tr>
  <tr><td>whois_lookup</td><td>WHOIS + reverse DNS for external IPs observed in traffic</td><td>—</td></tr>
  <tr><td>smb_share_crawler</td><td>Enumerate SMB shares, crawl files, detect sensitive configs/passwords</td><td>smbclient</td></tr>
  <tr><td>eternalblue_checker</td><td>MS17-010 (EternalBlue) vulnerability detection (no exploit)</td><td>—</td></tr>
  <tr><td>vlan_map</td><td>VLAN discovery via CDP/LLDP/DTP sniffing + active VLAN hopping</td><td>scapy</td></tr>
  <tr><td>ldap_dumper</td><td>Full AD LDAP dump: users, groups, computers, GPOs, trusts, SPNs</td><td>ldapsearch</td></tr>
  <tr><td>bloodhound_collector</td><td>BloodHound data collector (bloodhound-python or ldapsearch fallback)</td><td>bloodhound-python (optional)</td></tr>
  <tr><td>jelly_sentinel</td><td>Passive traffic sentinel: packet stats, top talkers, protocol distribution</td><td>tcpdump</td></tr>
  <tr><td>norse_recon</td><td>Multi-tab recon suite: WiFi + BLE + Network in unified dashboard</td><td>—</td></tr>
  <tr><td>osint_username</td><td>Username OSINT checker across 30+ sites (GitHub, X, Instagram, Reddit...)</td><td>—</td></tr>
  <tr><td>shodan_query</td><td>Shodan InternetDB query (free, no API key): ports, vulns, CPEs, hostnames</td><td>—</td></tr>
  <tr><td>trig_mac</td><td>MAC address trigger: alert when specific MAC appears on network</td><td>—</td></tr>
  <tr><td>wifi_client_map</td><td>Passive WiFi client-to-AP mapper + OUI vendor lookup + event logging</td><td>USB WiFi dongle</td></tr>
</table>

---

## 🛠️ Utilities (49)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>alarm_clock</td><td>Programmable alarm clock with 12h/24h display and visual alert</td><td>—</td></tr>
  <tr><td>auto_update</td><td>Backup configs, git pull updates, auto-detect display type (128/240) for install script, restore configs, reboot. Rollback support</td><td>Internet</td></tr>
  <tr><td>button_combo</td><td>Configurable button combo to action mapping (e.g. KEY1+KEY2 = screenshot)</td><td>—</td></tr>
  <tr><td>client_access_mgr</td><td>MAC whitelist/blacklist for captive portal access control via iptables</td><td>—</td></tr>
  <tr><td>bt_keyboard_picker</td><td>Scan, pair, trust and connect Bluetooth keyboards</td><td>BT adapter</td></tr>
  <tr><td>c2_dashboard</td><td>C2 dashboard: running payloads, loot stats, network status, services</td><td>—</td></tr>
  <tr><td>display_image</td><td>LCD image viewer: browse filesystem, display images with fit/fill/stretch modes</td><td>—</td></tr>
  <tr><td>display_selector</td><td>Switch LCD screen type (ST7735 128x128 / ST7789 240x240) from device menu</td><td>—</td></tr>
  <tr><td>engagement_timer</td><td>Operation timer with phase tracking (Recon/Exploit/Persist/Exfil/Cleanup)</td><td>—</td></tr>
  <tr><td>favorites_manager</td><td>Payload favorites: browse, toggle, launch. Auto-detects orphaned favorites (renamed/deleted payloads) shown in red for cleanup</td><td>—</td></tr>
  <tr><td>fast_wifi_connect</td><td>Auto-connect to strongest saved WiFi + host discovery. Interface selection (wlan0/wlan1), reads passwords from both nmcli and WiFi Manager JSON profiles</td><td>nmcli</td></tr>
  <tr><td>fast_wifi_switcher</td><td>Quick wlan0/wlan1 interface switching</td><td>—</td></tr>
  <tr><td>gv_alerts</td><td>Webhook notification alerts: monitor loot dir, send via Discord/Slack/generic webhook</td><td>Webhook URL</td></tr>
  <tr><td>hackstats_dashboard</td><td>Attack statistics dashboard: handshakes, creds, scans, hosts, timeline</td><td>—</td></tr>
  <tr><td>handshake_sanitiser</td><td>Clean .cap/.pcap files: strip non-EAPOL frames via tshark</td><td>tshark</td></tr>
  <tr><td>hashtopolis_upload</td><td>Upload hashes to Hashtopolis server via REST API</td><td>Hashtopolis server</td></tr>
  <tr><td>hccapx_converter</td><td>Convert .cap to .hc22000 for Hashcat (hcxpcapngtool or cap2hccapx)</td><td>hcxpcapngtool</td></tr>
  <tr><td>icmp_alert</td><td>Alert on incoming ICMP ping requests with source IP tracking</td><td>tcpdump</td></tr>
  <tr><td>irc_chat</td><td>Minimal IRC client with channel switching and message input</td><td>—</td></tr>
  <tr><td>interface_status</td><td>Live eth0/eth1 link and traffic status display</td><td>—</td></tr>
  <tr><td>keyboard_tester</td><td>Display USB keyboard key presses on LCD</td><td>python3-evdev</td></tr>
  <tr><td>LanTest</td><td>LAN throughput measurement via iperf3</td><td>iperf3</td></tr>
  <tr><td>latency</td><td>TCP RTT and jitter monitor with rolling graph</td><td>—</td></tr>
  <tr><td>loot_browser</td><td>Browse loot/ on LCD with file preview + log viewer with keyword filtering</td><td>—</td></tr>
  <tr><td>morse_code</td><td>Morse encoder/decoder with visual dots/dashes and interactive decode mode</td><td>—</td></tr>
  <tr><td>net_tools</td><td>7-in-1 network tools: ping, traceroute, mtr, nslookup, netstat, route, arp table</td><td>—</td></tr>
  <tr><td>news_reader</td><td>RSS feed reader: TheHackersNews, BleepingComputer, KrebsOnSecurity</td><td>Internet</td></tr>
  <tr><td>notification_center</td><td>Multi-channel push notifications: Discord, Slack, HTTP POST webhooks</td><td>—</td></tr>
  <tr><td>package_installer</td><td>Interactive apt/pip package installer from LCD menu</td><td>—</td></tr>
  <tr><td>packet_replay</td><td>Replay .pcap files from loot with timing control</td><td>scapy</td></tr>
  <tr><td>password_generator</td><td>Crypto-safe password generator: configurable length, character sets, save to loot</td><td>—</td></tr>
  <tr><td>payload_scheduler</td><td>Cron-like payload scheduler (run at time or repeat interval)</td><td>—</td></tr>
  <tr><td>payload_search</td><td>Search installed payloads by keyword, view docstrings</td><td>—</td></tr>
  <tr><td>port_alert</td><td>Monitor subnet for new open ports vs baseline, alert on changes</td><td>nmap</td></tr>
  <tr><td>process_killer</td><td>List processes by memory, kill with SIGTERM/SIGKILL</td><td>—</td></tr>
  <tr><td>qr_generator</td><td>QR code generator on LCD (IP, WebUI URL, WiFi connect, custom text)</td><td>python3-qrcode</td></tr>
  <tr><td>skimmer_scanner</td><td>BLE skimmer detector: scan for known skimmer modules (HC-05, HC-06, JDY-31)</td><td>BT adapter</td></tr>
  <tr><td>strip_clients</td><td>Filter connected clients by signal + filter open APs (no encryption)</td><td>—</td></tr>
  <tr><td>system_monitor</td><td>System dashboard + Net Info view: CPU, RAM, temp, disk free, interfaces, WiFi signal</td><td>—</td></tr>
  <tr><td>translator</td><td>Text translator via MyMemory API (10 languages)</td><td>Internet</td></tr>
  <tr><td>usb_unmount</td><td>Safe USB unmount: list USB devices, unmount + power off</td><td>—</td></tr>
  <tr><td>WanTest</td><td>WAN speed test (download/upload via Speedtest)</td><td>speedtest-cli</td></tr>
  <tr><td>weather</td><td>Weather display via wttr.in with city selection</td><td>curl, Internet</td></tr>
  <tr><td>webui</td><td>Display WebUI URL on LCD</td><td>—</td></tr>
  <tr><td>wifi_dongle_installer</td><td>USB WiFi dongle driver installer (RTL8812AU, etc.)</td><td>Internet, USB dongle</td></tr>
  <tr><td>wifi_manager_payload</td><td>Launch full WiFi management LCD interface</td><td>—</td></tr>
  <tr><td>WigleStats</td><td>Wardriving stats + WiGLE API upload toolkit</td><td>Internet, WiGLE account</td></tr>
  <tr><td>video_player</td><td>Play MP4/AVI/MKV videos on LCD with file browser, pause/resume, seek</td><td>ffmpeg (python-ffmpeg)</td></tr>
  <tr><td>iface_manager</td><td>Centralized network interface management: rfkill, monitor mode toggle, up/down for all WiFi/ETH/BT interfaces</td><td>—</td></tr>
</table>

---

## 🔧 Hardware (7)

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>gpio_tripwire</td><td>Physical intrusion detection via GPIO sensor pins + Discord alerts</td><td>Sensors wired to GPIO</td></tr>
  <tr><td>gps_tracker</td><td>GPS tracking and logging via serial GPS module (NMEA parsing)</td><td>Serial GPS module (e.g. NEO-6M)</td></tr>
  <tr><td>i2c_scanner</td><td>I2C bus scanner — identify connected devices by address</td><td>I2C enabled in config.txt</td></tr>
  <tr><td>led_control</td><td>Pi LED controller with patterns: idle, scanning, attacking, alert, stealth</td><td>—</td></tr>
  <tr><td>lte_configure</td><td>LTE/4G modem configuration: APN, connect/disconnect, signal strength</td><td>ModemManager, LTE modem</td></tr>
  <tr><td>mobile_gps</td><td>Smartphone as GPS: HTTP server receives geolocation from phone browser</td><td>—</td></tr>
  <tr><td>nfc_reader</td><td>NFC/RFID reader via PN532 — read UIDs, dump MIFARE sectors</td><td>PN532 module (I2C)</td></tr>
</table>

---

## 🎮 Games (25)

All games use the D-pad for movement, OK to start/action, KEY1 to restart, KEY3 to exit.

<table align="center">
  <tr><th>Payload</th><th>Description</th></tr>
  <tr><td>2048</td><td>2048 puzzle game</td></tr>
  <tr><td>asteroids</td><td>Asteroids — rotating ship, thrust, shoot, splitting asteroids</td></tr>
  <tr><td>Breakout</td><td>Classic Breakout / brick breaker</td></tr>
  <tr><td>connect4</td><td>Connect 4 vs AI (minimax alpha-beta, 3 difficulty levels)</td></tr>
  <tr><td>flappy</td><td>Flappy Bird clone with pipe obstacles</td></tr>
  <tr><td>frogger</td><td>Frogger — cross roads and rivers, ride logs</td></tr>
  <tr><td>glitch_runner</td><td>Cyberpunk endless runner: jump/duck obstacles, increasing speed, glitch death effect</td></tr>
  <tr><td>labyrinth</td><td>Random maze (DFS generation): navigate to exit, timer, solution reveal</td></tr>
  <tr><td>minesweeper</td><td>Minesweeper (8x8 grid, 10 mines)</td></tr>
  <tr><td>neon_bikes</td><td>Tron Light Cycles: leave trails, avoid walls and AI opponent</td></tr>
  <tr><td>pacman</td><td>Pac-Man with 4 ghosts (Blinky, Pinky, Inky, Clyde AI)</td></tr>
  <tr><td>puzzle</td><td>15-puzzle sliding tiles: 4x4 grid, move counter, solvable scramble</td></tr>
  <tr><td>pong</td><td>Pong vs AI opponent</td></tr>
  <tr><td>simon</td><td>Simon Says — memory sequence game with 4 colors</td></tr>
  <tr><td>snake</td><td>Classic Snake game</td></tr>
  <tr><td>sokoban</td><td>Sokoban puzzle (10 levels, undo support)</td></tr>
  <tr><td>space_invaders</td><td>Space Invaders with shields, 4 rows of aliens</td></tr>
  <tr><td>tetris</td><td>Tetris with rotate, move, hard drop</td></tr>
  <tr><td>text_adventure</td><td>AI text adventure powered by Claude API (offline fallback with 8 scenes)</td></tr>
  <tr><td>tictactoe</td><td>Tic-Tac-Toe vs unbeatable minimax AI</td></tr>
  <tr><td>war</td><td>Network war strategy: attack/defend/scan/patch nodes vs AI opponent</td></tr>
  <tr><td>1988</td><td>Retro 1988 arcade shooter: enemies descend, 3 lives, increasing difficulty</td></tr>
  <tr><td>firewall_defense</td><td>Tower defense: protect your server from malicious packets (virus, worm, trojan, DDoS, rootkit)</td></tr>
  <tr><td>conways_game_of_life</td><td>Conway's Game of Life cellular automaton</td></tr>
  <tr><td>game_boy_emulator</td><td>Game Boy ROM emulator on LCD</td></tr>
</table>

---


---

## 📶 NFC / RFID (26)

NFC payloads require the **Cap CC1101+NFC HAT** (ST25R3916) or external readers (Proxmark3, Chameleon Ultra, ACR122U, PN532).

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>cap_flipper_nfc</td><td>Flipper Zero-style NFC — Read, Saved, Emulate, EMV, Write NDEF. MIFARE Classic 1K/4K, Ultralight, NTAG, EMV contactless. Flipper .nfc format save/load</td><td>Cap CC1101+NFC HAT</td></tr>
  <tr><td>nfc_emv</td><td>EMV contactless reader — PAN, expiry, name, AID, country, currency, PIN tries, ATC, transaction logs. 47 AIDs (Visa, MC, CB, Amex, JCB)</td><td>NFC reader</td></tr>
  <tr><td>nfc_cloner</td><td>Clone MIFARE Classic, Ultralight, Magic cards</td><td>NFC reader</td></tr>
  <tr><td>nfc_bruteforce</td><td>MIFARE Classic key brute-force with default + extended dictionaries</td><td>NFC reader</td></tr>
  <tr><td>nfc_crack</td><td>MIFARE Classic key recovery using Crypto1 vulnerabilities</td><td>NFC reader</td></tr>
  <tr><td>nfc_scanner</td><td>Continuous NFC scan — detect all cards in range</td><td>NFC reader</td></tr>
  <tr><td>nfc_reader</td><td>Basic NFC reader — UID, ATQA, SAK, card type</td><td>NFC reader</td></tr>
  <tr><td>nfc_saved</td><td>Browse, view, delete saved NFC card dumps</td><td>—</td></tr>
  <tr><td>nfc_ndef_writer</td><td>Write NDEF records: URL, Text, WiFi config</td><td>NFC reader</td></tr>
  <tr><td>nfc_amiibo</td><td>Read and clone Nintendo Amiibo NFC figures</td><td>NFC reader</td></tr>
  <tr><td>nfc_hotel</td><td>Hotel key card reader — room, dates, access zones</td><td>NFC reader</td></tr>
  <tr><td>nfc_transport</td><td>Transport card reader — Navigo, Oyster, transit</td><td>NFC reader</td></tr>
  <tr><td>nfc_magic</td><td>Detect and configure Magic/Gen1a/Gen2 UID-writable cards</td><td>NFC reader</td></tr>
  <tr><td>nfc_format</td><td>Format NFC cards (wipe, reset to factory)</td><td>NFC reader</td></tr>
  <tr><td>nfc_fuzzer</td><td>NFC APDU fuzzer — custom APDU commands</td><td>NFC reader</td></tr>
  <tr><td>cu_autopwn</td><td>Chameleon Ultra auto attack — detect, crack, clone</td><td>Chameleon Ultra</td></tr>
  <tr><td>cu_clone</td><td>Quick clone to Chameleon Ultra slot</td><td>Chameleon Ultra</td></tr>
  <tr><td>cu_slot_manager</td><td>Manage emulation slots</td><td>Chameleon Ultra</td></tr>
  <tr><td>cu_lf_reader</td><td>125kHz LF reader (EM4100, T5577)</td><td>Chameleon Ultra</td></tr>
  <tr><td>cu_battery</td><td>Dashboard — battery, firmware, status</td><td>Chameleon Ultra</td></tr>
  <tr><td>pm3_autopwn</td><td>Proxmark3 auto attack — detect and crack</td><td>Proxmark3</td></tr>
  <tr><td>pm3_sniff</td><td>NFC/RFID sniffer — capture reader-card comms</td><td>Proxmark3</td></tr>
  <tr><td>pm3_lf_reader</td><td>125kHz LF reader (EM4100, HID, Indala)</td><td>Proxmark3</td></tr>
  <tr><td>pm3_lf_clone</td><td>Clone LF cards via T5577</td><td>Proxmark3</td></tr>
  <tr><td>pm3_lf_brute</td><td>LF brute-force attack</td><td>Proxmark3</td></tr>
  <tr><td>pm3_iclass</td><td>HID iCLASS reader and attack</td><td>Proxmark3</td></tr>
</table>

---

## 📻 SDR (10)

SDR payloads require a **USB RTL-SDR dongle** (V4, V4L, or clone). Driver auto-installed. Dependencies auto-installed on first launch.

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>cap_flipper_subghz</td><td>Flipper-style Sub-GHz — Read, Read RAW, Saved, Decode .sub, Freq Analyzer, Add Manually, Bruteforce. 112 protocols, TX via C native + FIFO + gpiod</td><td>Cap CC1101+NFC HAT</td></tr>
  <tr><td>cc1101_chat</td><td>Sub-GHz P2P chat on 433/868 MHz</td><td>Cap CC1101+NFC HAT</td></tr>
  <tr><td>sdr_adsb</td><td>ADS-B aircraft tracker — 1090 MHz, dump1090, aircraft DB + route lookup. WebUI radar map</td><td>RTL-SDR, dump1090</td></tr>
  <tr><td>sdr_aprs</td><td>APRS station tracker — 144.8 MHz, direwolf, station map with distances</td><td>RTL-SDR, direwolf</td></tr>
  <tr><td>sdr_meteor</td><td>Meteor M2/NOAA satellite receiver — pass prediction (SGP4), LRPT capture via satdump</td><td>RTL-SDR, satdump, sgp4</td></tr>
  <tr><td>sdr_pocsag</td><td>POCSAG/FLEX pager decoder — 466 MHz, rtl_fm + multimon-ng</td><td>RTL-SDR, multimon-ng</td></tr>
  <tr><td>sdr_scanner</td><td>Radio scanner — FM/AM/Air bands, real-time audio + waterfall</td><td>RTL-SDR</td></tr>
  <tr><td>sdr_subghz</td><td>Sub-GHz analyzer — rtl_433, decode 433/868 MHz ISM sensors and remotes</td><td>RTL-SDR, rtl_433</td></tr>
  <tr><td>sdr_suite</td><td>Full SDR radio — waterfall, spectrum, tuning, zoom, bookmarks, recording. FM/AM/SSB/CW</td><td>RTL-SDR</td></tr>
  <tr><td>sdr_replay</td><td>SDR capture and replay via rpitx</td><td>RTL-SDR, rpitx</td></tr>
</table>

---

## 🤖 AI (5)

AI payloads use on-device inference (TFLite, Whisper). No cloud required.

<table align="center">
  <tr><th>Payload</th><th>Description</th><th>Extra Requirements</th></tr>
  <tr><td>birdnet</td><td>BirdNET Live — real-time bird species ID from mic audio, TFLite model (6K species), confidence scores</td><td>~120MB free RAM, mic</td></tr>
  <tr><td>speech_to_text</td><td>Real-time speech transcription using Whisper</td><td>mic</td></tr>
  <tr><td>voice_journal</td><td>Record and transcribe voice notes</td><td>mic</td></tr>
  <tr><td>network_anomaly</td><td>AI-based network anomaly detection</td><td>—</td></tr>
  <tr><td>object_detector</td><td>Real-time object detection from camera (TFLite)</td><td>Camera (IMX219)</td></tr>
</table>

## 📝 Examples (1)

<table align="center">
  <tr><th>Payload</th><th>Description</th></tr>
  <tr><td>example_show_buttons</td><td>Demonstrates joystick/button input on LCD — best template for new payloads</td></tr>
</table>

---

## 📦 Dependencies

All dependencies are installed automatically by `install_raspyjack.sh`. Key packages:

<table align="center">
  <tr><th>Package</th><th>Used by</th></tr>
  <tr><td>aircrack-ng</td><td>WiFi attacks (deauth, handshake, monitor mode)</td></tr>
  <tr><td>hostapd + dnsmasq-base</td><td>Evil twin, karma AP, captive portal</td></tr>
  <tr><td>reaver</td><td>WPS Pixie Dust attacks</td></tr>
  <tr><td>john</td><td>NTLM + WPA hash cracking</td></tr>
  <tr><td>sshpass</td><td>SSH brute-force</td></tr>
  <tr><td>autossh</td><td>Persistent reverse SSH tunnel</td></tr>
  <tr><td>bridge-utils + ebtables</td><td>NAC bypass, network tap, silent bridge</td></tr>
  <tr><td>tshark</td><td>Protocol analysis, traffic stats</td></tr>
  <tr><td>bluez</td><td>All Bluetooth payloads</td></tr>
  <tr><td>python3-evdev</td><td>USB keyboard input (shell, keylogger, keyboard tester)</td></tr>
  <tr><td>python3-scapy</td><td>Packet crafting (WiFi, network attacks, sniffing)</td></tr>
  <tr><td>python3-qrcode</td><td>QR code generator</td></tr>
  <tr><td>smbus2</td><td>I2C scanner, NFC reader</td></tr>
</table>

---

## ❓ FAQ

<ul>
  <li><strong>Q: My payload doesn't appear in the menu.</strong><br/>A: It must be a <code>.py</code> file inside <code>payloads/&lt;category&gt;/</code>. Restart the UI after adding it.</li>
  <li><strong>Q: How do I exit a payload safely?</strong><br/>A: Press KEY3. All payloads handle KEY3 as the exit button.</li>
  <li><strong>Q: Where is loot saved?</strong><br/>A: All results are saved under <code>/root/Raspyjack/loot/&lt;PayloadName&gt;/</code>.</li>
  <li><strong>Q: Where are payload configs?</strong><br/>A: Configuration files are in <code>/root/Raspyjack/config/&lt;payload_name&gt;/</code>.</li>
  <li><strong>Q: Can I add non-Python payloads?</strong><br/>A: The menu executes Python scripts; use Python wrappers to launch other tools.</li>
  <li><strong>Q: "No module named LCD_1in44 / RPi.GPIO".</strong><br/>A: You are not on a Pi or the dependencies are missing. Run <code>install_raspyjack.sh</code>.</li>
  <li><strong>Q: How do I add a dependency?</strong><br/>A: Add it to the PACKAGES array in <code>install_raspyjack.sh</code> and document it in the payload docstring.</li>
</ul>

---

## 📖 Detailed Payload Reference

> Each payload card shows: what it does, why you need it, when to deploy it, and how it works under the hood.

---

### 📡 WiFi Payloads

<details align="center">
<summary><b>captive_portal</b> — Rogue AP with phishing portal + lifecycle management</summary>

| | |
|---|---|
| **Usage** | Launch a rogue open WiFi AP serving a customizable phishing login page. Includes full lifecycle management: start/stop/restart, SSID editor, MAC whitelist, and portal template selection |
| **Why** | Harvest credentials from users who connect and "log in" to access WiFi. Centralized control panel for all portal operations |
| **When** | Social engineering engagements; employee security awareness testing; extended captive portal campaigns |
| **How** | hostapd (open AP) + dnsmasq (DHCP/DNS redirect) + HTTP server serving templates from `DNSSpoof/sites/`. Whitelist via iptables ACCEPT rules per MAC. State persisted in `/dev/shm/rj_portal_state.json`. Credentials logged to loot |
| **Config** | `apt install hostapd dnsmasq-base` — Portal pages in `DNSSpoof/sites/`. |
</details>

<details align="center">
<summary><b>deauth</b> — WiFi deauthentication attack</summary>

| | |
|---|---|
| **Usage** | Disconnect WiFi clients from their access point via deauth frames |
| **Why** | Force reconnection (for handshake capture), disrupt cameras, deny WiFi service |
| **When** | Pre-handshake capture, or WiFi resilience testing |
| **How** | Monitor mode on USB dongle, scapy Dot11Deauth frames targeting specific or all clients |
</details>

<details align="center">
<summary><b>evil_twin</b> — Clone AP with credential harvesting</summary>

| | |
|---|---|
| **Usage** | Clone a target AP's SSID and serve a "re-enter password" captive portal |
| **Why** | Steal WPA passwords or web credentials from users connecting to the fake AP |
| **When** | WiFi credential capture; MITM on wireless users |
| **How** | hostapd clones SSID, dnsmasq for DHCP, iptables NAT/DNS redirect, captive portal for credential harvest |
| **Config** | `apt install hostapd dnsmasq-base` — USB WiFi dongle auto-detected on wlan1+. |
</details>

<details align="center">
<summary><b>handshake_hunter</b> — WPA2 4-way handshake capture</summary>

| | |
|---|---|
| **Usage** | Capture WPA2 handshakes from target networks for offline cracking |
| **Why** | Obtain the hash needed to crack WPA2 passwords with aircrack-ng or hashcat |
| **When** | WiFi security assessments; WPA2 password strength testing |
| **How** | Scan APs, select target, discover clients, targeted deauth, capture EAPOL 4-way exchange, save .cap |
</details>

<details align="center">
<summary><b>karma_ap</b> — Auto-impersonate probed networks</summary>

| | |
|---|---|
| **Usage** | Monitor probe requests and launch AP using the most-probed SSID |
| **Why** | Devices probe for remembered networks; KARMA tricks them into connecting |
| **When** | Public spaces with many devices probing for known networks |
| **How** | tcpdump monitors probes, ranks SSIDs by frequency, hostapd clones the top SSID, captive portal captures creds |
| **Config** | `apt install hostapd dnsmasq-base tcpdump` — USB WiFi dongle auto-detected on wlan1+. |
</details>

<details align="center">
<summary><b>pmkid_grab</b> — PMKID hash capture (clientless)</summary>

| | |
|---|---|
| **Usage** | Capture PMKID hashes from WPA2 APs without needing any connected client |
| **Why** | Faster and stealthier than waiting for a client handshake |
| **When** | No clients connected to target AP; quick WPA2 hash collection |
| **How** | scapy sends association requests, extracts PMKID from EAPOL RSN PMKID-List, saves in hashcat format |
</details>

<details align="center">
<summary><b>ssid_pool</b> — Multi-SSID beacon flood</summary>

| | |
|---|---|
| **Usage** | Broadcast multiple fake SSIDs simultaneously via beacon injection |
| **Why** | Increase chances of devices auto-connecting; WiFi DoS by SSID pollution |
| **When** | Lure phase before evil_twin/karma_ap; WiFi disruption testing |
| **How** | scapy injects 802.11 Beacon frames with different SSIDs at high rate, each with a persistent random BSSID |
</details>

<details align="center">
<summary><b>wifi_alert</b> — Airspace monitoring with alerts</summary>

| | |
|---|---|
| **Usage** | Alert when a target MAC/SSID appears or disappears from the airspace |
| **Why** | Track when a target person enters/leaves an area; detect rogue APs |
| **When** | Physical surveillance; rogue AP detection during security audits |
| **How** | Monitor mode sniffs beacons + probe requests, compares against watchlist config, flashes LCD + Discord webhook on status change |
| **Config** | Edit watchlist at `/root/Raspyjack/config/wifi_alert/watchlist.json` with target MACs and SSIDs. |
</details>

<details align="center">
<summary><b>wifi_handshake_auto</b> — Automatic continuous handshake capture</summary>

| | |
|---|---|
| **Usage** | Set-and-forget: automatically captures handshakes from all nearby networks |
| **Why** | No manual target selection; passive collection over hours/days |
| **When** | Deploy implant and let it collect; long-term WiFi assessment |
| **How** | Monitors all channels, detects client associations, captures EAPOL frames, optional single deauth to trigger re-auth, auto-saves .cap files |
</details>

<details align="center">
<summary><b>wifi_probe_dump</b> — Probe request logger</summary>

| | |
|---|---|
| **Usage** | Log all WiFi probe requests to profile nearby devices and their network history |
| **Why** | Reveals which networks devices previously connected to (home, work, hotels) |
| **When** | Passive recon in public spaces; device tracking; building target profiles |
| **How** | Sniffs Dot11ProbeReq in monitor mode with channel hopping, builds {MAC: set(SSIDs)} map, exports JSON |
</details>

<details align="center">
<summary><b>wifi_survey</b> — Live WiFi recon dashboard</summary>

| | |
|---|---|
| **Usage** | Real-time dashboard of all APs, clients, channels, signal strength |
| **Why** | Complete picture of the WiFi environment before launching attacks |
| **When** | First step of any WiFi engagement; site survey |
| **How** | Channel-hopping sniffer builds live database of APs and clients with signal, encryption, client count |
</details>

<details align="center">
<summary><b>wpa_enterprise_evil</b> — WPA-Enterprise evil twin + fake RADIUS</summary>

| | |
|---|---|
| **Usage** | Evil twin targeting WPA-Enterprise to capture EAP/MSCHAPv2 credentials |
| **Why** | Capture domain credentials from enterprise WiFi users |
| **When** | Targeting corporate 802.1X networks |
| **How** | hostapd with WPA-EAP config, built-in Python RADIUS server that accepts all auth and logs credentials, returns Access-Accept |
| **Config** | `apt install hostapd dnsmasq-base` — Built-in RADIUS server, no external setup needed. |
</details>

<details align="center">
<summary><b>wps_pixie</b> — WPS Pixie Dust + PIN brute-force</summary>

| | |
|---|---|
| **Usage** | Attack WPS-enabled APs to recover WPA password via PIN cracking |
| **Why** | Many routers have WPS enabled by default; Pixie Dust cracks it in seconds |
| **When** | Target AP has WPS enabled (detected by `wash` scan) |
| **How** | `wash` scans for WPS APs, `reaver -K 1` tries Pixie Dust offline attack, falls back to online PIN brute-force |
| **Config** | `apt install reaver` (provides both `reaver` and `wash`). |
</details>

<details align="center">
<summary><b>event_triggers</b> — WiFi event monitoring system</summary>

| | |
|---|---|
| **Usage** | Background event monitoring: detect deauth floods, new client connections, specific MAC appearances, and WiFi auth captures |
| **Why** | Automated situational awareness without manual monitoring; get alerted when something happens |
| **When** | Long-running surveillance; waiting for specific targets; detecting attacks against your own network |
| **How** | 4 daemon threads: deauth flood via tcpdump frame counting, client connect via ip neigh polling with OUI lookup, MAC trigger via arp-scan, auth capture via Responder log monitoring |
| **Config** | Config at `/root/Raspyjack/loot/Triggers/config.json`. Alerts logged to `alerts.log`. |
</details>

<details align="center">
<summary><b>raspygotchi</b> — Automated WiFi handshake hunter</summary>

| | |
|---|---|
| **Usage** | Automated WiFi handshake capture with animated pixel art face that reacts to activity |
| **Why** | Set-and-forget handshake collection with visual feedback; combines channel hopping, deauth, and PMKID capture in one tool |
| **When** | Long-term passive WiFi assessment; warwalking; unattended handshake harvesting |
| **How** | Channel hopping with targeted deauth bursts and PMKID association requests. Animated pixel art face shows mood based on capture rate. Stealth mode reduces TX power and disables deauth. Captured handshakes saved as .cap files in loot |
</details>

---

### 🌐 Network Payloads

<details align="center">
<summary><b>arp_dos</b> — CAM table overflow (hub mode)</summary>

| | |
|---|---|
| **Usage** | Flood switch CAM table with random MACs to force hub mode |
| **Why** | In hub mode all traffic is broadcast — enables passive sniffing without ARP poisoning |
| **When** | ARP MITM is detected/blocked; need truly passive capture |
| **How** | scapy sends massive ARP replies with randomized source MACs, overflowing the switch's MAC address table |
</details>

<details align="center">
<summary><b>arp_mitm</b> — ARP cache poisoning MITM</summary>

| | |
|---|---|
| **Usage** | Intercept traffic between a target and the gateway via ARP poisoning |
| **Why** | Classic MITM — see all traffic, inject/modify packets |
| **When** | Intercept, log, or modify a specific host's traffic |
| **How** | Poisons target + gateway ARP caches, enables IP forwarding, optional DNS intercept, logs all connections |
</details>

<details align="center">
<summary><b>cdp_spoof</b> — CDP/LLDP impersonation</summary>

| | |
|---|---|
| **Usage** | Impersonate a Cisco switch or VoIP phone via CDP/LLDP frames |
| **Why** | Access voice VLAN (less secured); learn switch model/firmware/VLAN config |
| **When** | Cisco networks; bypass VLAN segmentation; infrastructure recon |
| **How** | Sniffs existing CDP/LLDP, then injects spoofed frames advertising as switch or VoIP phone |
</details>

<details align="center">
<summary><b>dhcp_snoop</b> — Passive DHCP reconnaissance</summary>

| | |
|---|---|
| **Usage** | Monitor DHCP traffic to map clients, servers, and network config |
| **Why** | Zero-footprint recon — learn network layout without sending a packet |
| **When** | First step on a new network |
| **How** | Sniffs DHCP Discover/Offer/Request/ACK, extracts client MAC, IP, hostname, DHCP server, gateway, DNS |
</details>

<details align="center">
<summary><b>dhcp_starve</b> — DHCP pool exhaustion</summary>

| | |
|---|---|
| **Usage** | Exhaust the DHCP address pool with random MAC requests |
| **Why** | Deny IPs to new devices; force clients to accept your rogue DHCP server |
| **When** | Before rogue DHCP/WPAD attack; DoS testing |
| **How** | Sends hundreds of DHCPDISCOVER with random MACs via scapy |
</details>

<details align="center">
<summary><b>dhcpv6_rogue</b> — Rogue DHCPv6 (IPv6 MITM)</summary>

| | |
|---|---|
| **Usage** | Run a rogue DHCPv6 server to hijack IPv6 DNS |
| **Why** | Windows prefers DHCPv6 — even on IPv4-only networks, hijack DNS via IPv6 |
| **When** | Dual-stack networks with unprotected IPv6 (very common) |
| **How** | Responds to DHCPv6 Solicit with Pi as DNS server; all DNS queries now flow through Pi |
</details>

<details align="center">
<summary><b>dns_hijack</b> — Active DNS spoofing</summary>

| | |
|---|---|
| **Usage** | Intercept DNS queries and spoof responses for configured domains |
| **Why** | Redirect targets to phishing pages; block sites; intercept API calls |
| **When** | During active MITM for selective DNS manipulation |
| **How** | iptables redirects DNS to Pi, scapy spoofs responses for configured domain-to-IP rules, forwards the rest |
</details>

<details align="center">
<summary><b>hsrp_takeover</b> — Router redundancy hijack</summary>

| | |
|---|---|
| **Usage** | Claim HSRP/VRRP active router status to intercept all subnet traffic |
| **Why** | Become default gateway without ARP poisoning |
| **When** | Networks using Cisco HSRP or VRRP redundancy |
| **How** | Sniffs HSRP Hello (UDP 1985), sends Hello with priority 255 to become active router |
</details>

<details align="center">
<summary><b>icmp_redirect</b> — ICMP-based traffic rerouting</summary>

| | |
|---|---|
| **Usage** | Reroute target's traffic through Pi using ICMP Redirect messages |
| **Why** | MITM without ARP spoofing — less likely detected by ARP-monitoring IDS |
| **When** | ARP spoofing is blocked; hosts accept ICMP redirects |
| **How** | scapy sends ICMP Type 5 Redirect telling target to route through Pi |
</details>

<details align="center">
<summary><b>igmp_snoop</b> — Multicast group discovery</summary>

| | |
|---|---|
| **Usage** | Discover active multicast groups (VoIP, streaming, cameras) |
| **Why** | Identify VoIP systems, IPTV streams, camera feeds passively |
| **When** | Network recon; locating VoIP or camera infrastructure |
| **How** | Sniffs IGMP Membership Reports, matches against known multicast address database |
</details>

<details align="center">
<summary><b>ipv6_ra_attack</b> — IPv6 Router Advertisement spoofing</summary>

| | |
|---|---|
| **Usage** | Send rogue IPv6 RAs to become the default IPv6 gateway |
| **Why** | Most hosts accept RAs by default; become IPv6 gateway for MITM |
| **When** | Networks with IPv6 enabled (often by default) but unmonitored |
| **How** | scapy sends ICMPv6 Router Advertisement with Pi as source and fake prefix |
</details>

<details align="center">
<summary><b>lldp_recon</b> — Switch infrastructure reconnaissance</summary>

| | |
|---|---|
| **Usage** | Passively discover switches, models, firmware, VLANs, management IPs |
| **Why** | Map the entire switching infrastructure without any active probing |
| **When** | Infrastructure reconnaissance; switch vulnerability identification |
| **How** | Listens for LLDP (0x88cc) and CDP frames, parses TLVs for device info |
</details>

<details align="center">
<summary><b>llmnr_query_inject</b> — LLMNR/NBT-NS hash trigger</summary>

| | |
|---|---|
| **Usage** | Inject queries to force Windows hosts to reveal NTLMv2 hashes |
| **Why** | Actively trigger hash captures instead of waiting for organic traffic |
| **When** | Accelerate Responder collection on Windows networks |
| **How** | Sends LLMNR multicast queries (224.0.0.252) for WPAD, FILESRV, etc. Responder captures responding hashes |
</details>

<details align="center">
<summary><b>mdns_poison</b> — mDNS/DNS-SD service spoofing</summary>

| | |
|---|---|
| **Usage** | Impersonate printers, AirPlay, file shares via mDNS spoofing |
| **Why** | Redirect service discovery; capture credentials from clients connecting to fake services |
| **When** | Networks with macOS/Linux/iOS devices using mDNS |
| **How** | Listens on 224.0.0.251:5353, responds with spoofed answers pointing _http, _ipp, _airplay, _smb to Pi's IP |
</details>

<details align="center">
<summary><b>nac_bypass</b> — 802.1X/NAC bypass</summary>

| | |
|---|---|
| **Usage** | Bypass port-based 802.1X authentication via transparent bridge + identity clone |
| **Why** | Gain network access on 802.1X-secured ports without valid credentials |
| **When** | Target network uses port-based 802.1X/NAC |
| **How** | Sniffs authenticated device's MAC/IP, clones identity, creates transparent bridge (br0), injects traffic using cloned identity |
| **Config** | Requires 2 Ethernet interfaces (eth0 + eth1). `apt install bridge-utils ebtables`. |
</details>

<details align="center">
<summary><b>nbns_spoof</b> — NetBIOS Name Service spoofing</summary>

| | |
|---|---|
| **Usage** | Spoof NBNS responses to capture Windows NTLM hashes |
| **Why** | Complement Responder's LLMNR with dedicated NBNS poisoning |
| **When** | Windows networks; lighter alternative to full Responder |
| **How** | Listens for NBNS queries (UDP 137 broadcast), responds with Pi's IP to trigger NTLM auth |
</details>

<details align="center">
<summary><b>network_tap</b> — Invisible passive tap</summary>

| | |
|---|---|
| **Usage** | Zero-footprint network tap with real-time protocol statistics |
| **Why** | Capture all traffic with absolutely no detectable presence (no IP, no ARP) |
| **When** | Long-term covert monitoring; stealth-critical deployments |
| **How** | Transparent bridge (br0) with no IP, tcpdump captures, tshark shows protocol breakdown |
</details>

<details align="center">
<summary><b>port_scanner</b> — Fast SYN scanner</summary>

| | |
|---|---|
| **Usage** | Quick port scan using scapy — lighter than nmap |
| **Why** | Rapid port discovery with minimal footprint |
| **When** | Quick check of specific host; nmap too slow/noisy |
| **How** | scapy TCP SYN to target ports, SYN-ACK=open, RST=closed, no response=filtered |
</details>

<details align="center">
<summary><b>proxy_arp</b> — Subnet-wide ARP proxy</summary>

| | |
|---|---|
| **Usage** | Respond to all ARP requests for a subnet — intercept all local traffic |
| **Why** | Broad-spectrum MITM covering the entire subnet at once |
| **When** | Need to capture traffic from all hosts, not just one target |
| **How** | Responds to every ARP who-has with Pi's MAC, all hosts route through Pi, IP forwarding relays transparently |
</details>

<details align="center">
<summary><b>rogue_dhcp_wpad</b> — Rogue DHCP with WPAD injection</summary>

| | |
|---|---|
| **Usage** | Run rogue DHCP injecting WPAD proxy auto-configuration |
| **Why** | Force clients to use a Pi-controlled HTTP proxy |
| **When** | Networks without explicit WPAD configuration (most networks) |
| **How** | dnsmasq with DHCP Option 252 pointing to Pi's wpad.dat |
</details>

<details align="center">
<summary><b>rogue_gateway</b> — Multi-vector gateway takeover</summary>

| | |
|---|---|
| **Usage** | Become gateway using ARP + DHCP + IPv6 RA simultaneously |
| **Why** | Maximum reliability — if one vector is blocked, others still work |
| **When** | Robust persistent MITM; when individual vectors might be countered |
| **How** | Three parallel threads: ARP poisoning, rogue DHCP, IPv6 RA. Each independently redirects traffic |
</details>

<details align="center">
<summary><b>silent_bridge</b> — Stealth L2 bridge MITM</summary>

| | |
|---|---|
| **Usage** | Invisible bridge for transparent MITM with protocol logging |
| **Why** | No IP, no ARP — completely invisible on the network |
| **When** | Physical implant deployment; long-term covert monitoring |
| **How** | Bridge br0 between two interfaces, no IP assigned, tcpdump + tshark for capture and protocol stats |
</details>

<details align="center">
<summary><b>ssdp_spoof</b> — UPnP device impersonation</summary>

| | |
|---|---|
| **Usage** | Impersonate UPnP devices to lure users to a credential-harvesting page |
| **Why** | Users trust "network devices" (printers, media servers) and enter credentials |
| **When** | Social engineering on the LAN |
| **How** | Responds to SSDP M-SEARCH with fake device description, serves login page that captures credentials |
</details>

<details align="center">
<summary><b>stp_root_claim</b> — STP root bridge takeover</summary>

| | |
|---|---|
| **Usage** | Claim STP root bridge to redirect all switch traffic through Pi |
| **Why** | Root bridge sees all inter-switch traffic — total network visibility |
| **When** | Managed switch networks using STP |
| **How** | scapy sends BPDUs with priority 0, switches elect Pi as root and reroute traffic |
</details>

<details align="center">
<summary><b>syn_flood</b> — Service resilience testing</summary>

| | |
|---|---|
| **Usage** | SYN flood against a target service |
| **Why** | Test service resilience; verify IDS/firewall rules |
| **When** | Authorized resilience testing only |
| **How** | scapy sends TCP SYN with random source IPs/ports at configurable speed |
</details>

<details align="center">
<summary><b>tcp_rst_inject</b> — Connection killer</summary>

| | |
|---|---|
| **Usage** | Inject TCP RST to kill specific active connections |
| **Why** | Disrupt VPN tunnels, SSH sessions, force re-authentication |
| **When** | During MITM; selective connection disruption |
| **How** | Sniffs TCP to build connection table, injects RST with correct seq numbers in both directions |
</details>

<details align="center">
<summary><b>traffic_analyzer</b> — Real-time traffic dashboard</summary>

| | |
|---|---|
| **Usage** | Live dashboard: bandwidth, protocols, top connections, DNS queries |
| **Why** | Understand traffic patterns; identify high-value targets; spot anomalies |
| **When** | During recon or MITM |
| **How** | scapy sniffs on active interface, tracks per-protocol stats, top connections by bandwidth, recent DNS |
</details>

<details align="center">
<summary><b>trunk_dump</b> — VLAN trunk traffic dump</summary>

| | |
|---|---|
| **Usage** | Negotiate 802.1Q trunk and dump traffic from all VLANs |
| **Why** | See traffic from VLANs you shouldn't have access to |
| **When** | Cisco switches with DTP enabled (default on many ports) |
| **How** | DTP frames negotiate trunk mode, then sniffs all traffic parsing 802.1Q tags per VLAN |
</details>

<details align="center">
<summary><b>vlan_hopper</b> — VLAN escape</summary>

| | |
|---|---|
| **Usage** | Escape your VLAN via double-tagging or DTP spoofing |
| **Why** | Bypass VLAN segmentation; reach servers on other VLANs |
| **When** | Target hosts on different VLAN; weak VLAN security |
| **How** | Double-tagging (outer=native, inner=target VLAN) or DTP trunk negotiation |
</details>

<details align="center">
<summary><b>wpad_proxy</b> — WPAD + transparent proxy</summary>

| | |
|---|---|
| **Usage** | Inject WPAD + run HTTP proxy logging all URLs and credentials |
| **Why** | See every URL and extract HTTP credentials transparently |
| **When** | During MITM for full HTTP visibility |
| **How** | Rogue DHCP Option 252, PAC file, HTTP proxy on port 8888 logging URLs/credentials/cookies |
| **Config** | `apt install dnsmasq-base`. |
</details>

<details align="center">
<summary><b>antenna_check</b> — WiFi antenna diagnostics</summary>

| | |
|---|---|
| **Usage** | Diagnose WiFi antenna capabilities: driver, chipset, supported bands, channels, TX power, modes |
| **Why** | Verify USB dongle supports monitor mode and needed bands before launching attacks |
| **When** | Setting up a new WiFi dongle; troubleshooting monitor mode failures |
| **How** | Parses `iw dev` and `iw phy` info output. Signal quality test scans nearby APs and shows average dBm |
</details>

<details align="center">
<summary><b>firewall_switcher</b> — iptables preset switcher</summary>

| | |
|---|---|
| **Usage** | Quickly switch between iptables firewall presets: OPEN, STEALTH, BLOCK-ALL, CUSTOM |
| **Why** | Fast security posture changes during engagements without memorizing iptables commands |
| **When** | Switching between reconnaissance (open) and stealth mode; locking down after implant deployment |
| **How** | Flushes iptables then applies preset rules. STEALTH drops ICMP + rejects unsolicited. Custom rules saved to `/root/Raspyjack/loot/Firewall/presets.json` |
</details>

<details align="center">
<summary><b>goodportal</b> — Whitelist captive portal</summary>

| | |
|---|---|
| **Usage** | DNS redirect portal where whitelisted MACs get full internet access, others see the portal page |
| **Why** | Selective access control during engagements; authorize specific devices while capturing others |
| **When** | Legitimate hotspot with selective interception; authorized testing with whitelist exemptions |
| **How** | dnsmasq DNS redirect + iptables MAC-based rules. Whitelist persisted in JSON. Add/remove MACs from LCD menu |
</details>

<details align="center">
<summary><b>paper_pusher</b> — Network printer prank</summary>

| | |
|---|---|
| **Usage** | Discover network printers and send text messages via JetDirect (port 9100) |
| **Why** | Demonstrate printer security risks during authorized pentests |
| **When** | Authorized network security assessments; demonstrating unsecured printer risks |
| **How** | nmap scans ports 9100,631 for printers. Sends raw text via TCP to JetDirect port. Character picker for custom message |
| **Config** | For authorized pentesting only. |
</details>

---

### 🔑 Credentials Payloads

<details align="center">
<summary><b>cred_sniffer_multi</b> — 9-protocol credential sniffer</summary>

| | |
|---|---|
| **Usage** | Passively capture credentials from FTP, Telnet, SMTP, POP3, IMAP, HTTP, LDAP, Kerberos, SMB |
| **Why** | One payload to catch them all — any cleartext or weak auth protocol |
| **When** | During MITM or bridge tap; long-term passive collection |
| **How** | scapy parses protocol-specific credential fields in real-time |
</details>

<details align="center">
<summary><b>ftp_bruteforce</b> — FTP credential brute-force</summary>

| | |
|---|---|
| **Usage** | Brute-force FTP logins with 50 common credential pairs |
| **Why** | FTP often uses weak/default passwords on NAS, embedded devices |
| **When** | After discovering FTP servers (port 21) |
| **How** | Auto-discovers FTP hosts from nmap loot, ftplib with 0.5s rate limiting |
</details>

<details align="center">
<summary><b>http_cred_sniffer</b> — HTTP credential extraction</summary>

| | |
|---|---|
| **Usage** | Extract Basic Auth, POST form credentials, and cookies from HTTP traffic |
| **Why** | Many internal services still use unencrypted HTTP |
| **When** | During MITM when targets use HTTP services |
| **How** | scapy on port 80, decodes Basic Auth base64, extracts POST username/password fields |
</details>

<details align="center">
<summary><b>ntlm_cracker</b> — NTLM hash cracker</summary>

| | |
|---|---|
| **Usage** | Crack NTLM hashes from Responder logs using John the Ripper |
| **Why** | Convert captured NTLMv2/v1 hashes to plaintext passwords |
| **When** | After Responder or ntlm_relay captures hashes |
| **How** | Scans Responder/logs/ for hashes, auto-detects format, runs John with wordlist/rules/incremental mode |
| **Config** | `apt install john` — Reads hashes from `Responder/logs/` and `loot/NTLMRelay/`. |
</details>

<details align="center">
<summary><b>ntlm_relay</b> — NTLM authentication relay</summary>

| | |
|---|---|
| **Usage** | Relay captured NTLM auth to a target service for instant access |
| **Why** | Access SMB/HTTP/LDAP without cracking — relay the hash in real-time |
| **When** | During MITM on Windows networks with NTLM authentication |
| **How** | Responder captures NTLM auth, relay module forwards to target service |
| **Config** | Responder must be installed at `/root/Raspyjack/Responder/`. Best after ARP MITM or silent bridge. |
</details>

<details align="center">
<summary><b>snmp_walk</b> — SNMP brute-force + enumeration</summary>

| | |
|---|---|
| **Usage** | Brute-force community strings, then enumerate device info via SNMP |
| **Why** | SNMP reveals system info, interfaces, routes, sometimes credentials |
| **When** | After discovering SNMP devices (port 161); common on network gear |
| **How** | Tries common community strings via raw SNMP packets, walks standard MIBs on success |
</details>

<details align="center">
<summary><b>ssh_bruteforce</b> — SSH credential spray</summary>

| | |
|---|---|
| **Usage** | Spray 50 common SSH credentials against discovered hosts |
| **Why** | Weak SSH passwords on IoT, dev servers, default configs |
| **When** | After discovering SSH servers (port 22) |
| **How** | sshpass for non-interactive login attempts, 1s rate limit |
| **Config** | `apt install sshpass`. |
</details>

<details align="center">
<summary><b>telnet_grabber</b> — Telnet banner + default creds</summary>

| | |
|---|---|
| **Usage** | Grab banners and test 30 IoT/router default credentials on Telnet services |
| **Why** | Telnet is unencrypted with frequent default passwords on legacy/IoT devices |
| **When** | After discovering Telnet services (port 23) |
| **How** | Socket connect, banner capture, heuristic login detection with common credential pairs |
</details>

<details align="center">
<summary><b>wpa_cracker</b> — WPA/WPA2 offline cracker (aircrack-ng)</summary>

| | |
|---|---|
| **Usage** | Crack WPA handshakes and PMKID from .cap/.pcap files |
| **Why** | Recover WPA passwords from captured material |
| **When** | After handshake capture via deauth, raspygotchi, or ESP-NOW Evil Master |
| **How** | All cracking via aircrack-ng (handles both handshakes and PMKID natively). Single target, network selection for multi-network PCAPs, or batch "Crack All" with BSSID deduplication |
| **Loot dirs** | `loot/Handshakes/`, `loot/Pwnagotchi/handshakes/`, `loot/ESPNow/handshakes/` |
| **Wordlists** | `loot/wordlists/` — includes `00_mini8_wifi.txt` (3827 WiFi passwords, 8+ chars) |
| **Config** | `apt install aircrack-ng` |
</details>

<details align="center">
<summary><b>espnow_evil_master</b> — ESP-NOW receiver for ESP32-C5</summary>

| | |
|---|---|
| **Usage** | Receive wardriving AP data and handshake fragments from ESP32-C5 slave over the air |
| **Why** | Use the Pi as a wardriving/handshake master station instead of a Cardputer |
| **When** | C5 slave is running in WARD or SNIFF+DEAUTH mode, broadcasting on ESP-NOW channel 1 |
| **How** | WiFi adapter in monitor mode on ch1, scapy captures vendor-specific action frames (OUI 18:FE:34), parses struct_message (wardriving) or fragments (handshakes) |
| **Dashboards** | WARD: Live Feed, Stats, 2.4GHz channels, 5GHz channels. SNIFF: Channel Map, Live Fragments, Per-channel Stats |
| **Output** | Wigle-compatible CSV (`loot/ESPNow/ward_*.csv`), PCAP handshakes (`loot/ESPNow/handshakes/hs_*.pcap`) |
| **GPS** | Optional via gpsd — coordinates added to CSV when available |
| **Config** | `pip3 install scapy` — USB WiFi dongle with monitor mode |
</details>

<details align="center">
<summary><b>unitree_pwn</b> — Unitree robot security tester</summary>

| | |
|---|---|
| **Usage** | Security testing for Unitree robots (Go1, Go2, B2, H1, G1) |
| **Why** | Test known vulnerabilities from published research (CVE-2025-2894, UniPwn) |
| **When** | Authorized penetration testing of Unitree robots |
| **Dashboards** | SCAN (detect Unitree WiFi APs), RECON (service discovery on 192.168.12.1 + 192.168.123.*), CTRL (UDP remote control via port 8082), CREDS (SSH brute-force with known defaults) |
| **Known defaults** | WiFi: `00000000`, SSH: `unitree/123`, `pi/123`, `root/123` |
| **Loot** | `loot/Unitree/recon_*.json`, `loot/Unitree/creds_*.json` |
| **Config** | `apt install sshpass` |
</details>

---

### 🔵 Bluetooth Payloads

<details align="center">
<summary><b>ble_beacon_flood</b> — Fake BLE beacon flood</summary>

| | |
|---|---|
| **Usage** | Flood area with fake iBeacon/Eddystone advertisements |
| **Why** | Overwhelm BLE scanners; disrupt positioning systems |
| **When** | BLE infrastructure disruption testing |
| **How** | hcitool broadcasts randomized iBeacon (UUID/major/minor) and Eddystone-URL advertisements |
</details>

<details align="center">
<summary><b>ble_mitm</b> — BLE GATT MITM proxy</summary>

| | |
|---|---|
| **Usage** | Intercept BLE GATT traffic between a peripheral and its controlling app |
| **Why** | Log and potentially modify all BLE communication |
| **When** | IoT security testing; BLE device reverse engineering |
| **How** | Connects to target via gatttool, enumerates GATT, advertises as peripheral, proxies all operations |
</details>

<details align="center">
<summary><b>ble_replay</b> — BLE GATT replay attack</summary>

| | |
|---|---|
| **Usage** | Record BLE GATT writes and replay them to reproduce actions |
| **Why** | Replay unlock commands, control sequences without the original controller |
| **When** | Attacking BLE smart locks, IoT devices with replay-vulnerable commands |
| **How** | Records all GATT characteristic values, replays the sequence on demand |
</details>

<details align="center">
<summary><b>ble_scanner</b> — BLE device dashboard</summary>

| | |
|---|---|
| **Usage** | Continuous BLE scanner with RSSI tracking and service enumeration |
| **Why** | Full BLE device inventory with tracking over time |
| **When** | BLE reconnaissance; identifying targets for further attacks |
| **How** | hcitool lescan with duplicate tracking, RSSI, first/last seen, GATT drill-down |
</details>

<details align="center">
<summary><b>ble_spam</b> — BLE popup spam (Flipper-style)</summary>

| | |
|---|---|
| **Usage** | Trigger popup notifications on nearby iOS, Android, and Windows devices |
| **Why** | Demonstrate BLE attack surface; create distractions during red team ops |
| **When** | Social engineering; BLE attack demonstration |
| **How** | Crafted BLE ads: Apple Proximity Pairing (iOS), Google FastPair (Android), Microsoft Swift Pair (Windows) |
</details>

<details align="center">
<summary><b>bt_audio_inject</b> — Bluetooth speaker hijack</summary>

| | |
|---|---|
| **Usage** | Connect to unprotected BT speakers and play audio remotely |
| **Why** | Demonstrate physical security risk of open Bluetooth audio devices |
| **When** | Discovering A2DP speakers/headphones in range |
| **How** | sdptool filters A2DP, bluetoothctl pairs, paplay/aplay plays audio |
| **Config** | `apt install pulseaudio-module-bluetooth` — Place audio file at `/root/Raspyjack/config/bt_audio/payload.wav`. |
</details>

<details align="center">
<summary><b>bt_dos</b> — Bluetooth L2CAP flood</summary>

| | |
|---|---|
| **Usage** | DoS a Bluetooth device with L2CAP ping flood |
| **Why** | Disrupt BT headsets, keyboards, IoT, tracking devices |
| **When** | Testing BT resilience; disrupting surveillance devices |
| **How** | `l2ping -f` with large packets to overwhelm the target's BT stack |
</details>

---

### 🔌 USB Payloads

<details align="center">
<summary><b>badusb_detector</b> — Malicious USB detection</summary>

| | |
|---|---|
| **Usage** | Alert on suspicious USB HID/storage insertion events |
| **Why** | Detect rubber duckies, BadUSB devices, unauthorized USB storage |
| **When** | Defensive; leave running as an early warning system |
| **How** | pyudev watches USB events, detects rapid HID keystroke activity post-insertion |
</details>

<details align="center">
<summary><b>ducky_library</b> — DuckyScript payload launcher</summary>

| | |
|---|---|
| **Usage** | Browse and execute pre-made DuckyScript attack payloads |
| **Why** | Quick access to common HID attacks without writing scripts |
| **When** | Pi connected to target via USB OTG |
| **How** | Browses hid_scripts/, shows preview, launches via hid_injector. Includes reverse shell, WiFi exfil, disable defender scripts |
| **Config** | Edit `ATTACKER_IP` placeholder in scripts before use. Requires `hid_injector` gadget setup. |
</details>

<details align="center">
<summary><b>hid_injector</b> — USB BadUSB keyboard injection</summary>

| | |
|---|---|
| **Usage** | Type pre-programmed keystrokes on target computer as a USB keyboard |
| **Why** | Execute commands bypassing software restrictions — the computer trusts keyboards |
| **When** | Physical access to target's USB port |
| **How** | configfs USB HID gadget, DuckyScript parser (STRING, ENTER, DELAY, GUI, etc.), writes HID keycodes to /dev/hidg0 |
| **Config** | Pi Zero USB OTG port connected to target. DuckyScript files in `payloads/hid_scripts/`. |
</details>

<details align="center">
<summary><b>usb_ethernet_mitm</b> — USB Ethernet MITM</summary>

| | |
|---|---|
| **Usage** | Present Pi as a USB Ethernet adapter for host-side MITM |
| **Why** | Target routes all traffic through Pi — undetectable from the network side |
| **When** | Physical access to target; MITM without touching the network |
| **How** | RNDIS + ECM USB gadget, dnsmasq DHCP, Pi becomes default gateway for the target host |
| **Config** | Pi Zero USB OTG port to target. `apt install dnsmasq`. |
</details>

<details align="center">
<summary><b>usb_keylogger</b> — Transparent inline keylogger</summary>

| | |
|---|---|
| **Usage** | Log all keystrokes between a USB keyboard and target computer — invisibly |
| **Why** | Capture passwords, emails, chat — completely transparent to the user |
| **When** | Physical access; Pi placed inline between keyboard and computer |
| **How** | evdev reads keyboard on USB host port, forwards HID reports to /dev/hidg0 on OTG port, logs every keystroke with timestamps |
| **Config** | 2 USB ports required: Port 1 = keyboard (host), Port 2 = USB OTG to target (gadget). `apt install python3-evdev`. |
</details>

<details align="center">
<summary><b>usb_mass_storage</b> — USB drive emulation</summary>

| | |
|---|---|
| **Usage** | Present Pi as a USB flash drive with custom payload files |
| **Why** | Drop malicious files (autorun, LNK, documents) onto target |
| **When** | Physical access; USB social engineering |
| **How** | Creates FAT32 disk image, configfs mass_storage gadget, target sees a USB drive |
</details>

---

### 📤 Exfiltration Payloads

<details align="center">
<summary><b>auto_loot_exfil</b> — Automatic loot exfiltration daemon</summary>

| | |
|---|---|
| **Usage** | Set-and-forget: automatically sends new loot files as they appear |
| **Why** | Every payload's results are exfiltrated in real-time without intervention |
| **When** | Deploy with any attack payloads; results arrive automatically |
| **How** | Polls loot/ every 10s, sends via Discord/HTTP/DNS channel, manifest prevents re-sending |
| **Config** | Set channel: Discord (webhook in `/root/Raspyjack/discord_webhook.txt`), HTTP (URL in config), or DNS (domain in config). |
</details>

<details align="center">
<summary><b>ble_exfil</b> — BLE stealth exfiltration</summary>

| | |
|---|---|
| **Usage** | Exfiltrate data over BLE advertisements — no WiFi needed |
| **Why** | Ultra-stealth; works in air-gapped or WiFi-monitored environments |
| **When** | Network exfil is too risky; BLE receiver within ~10m range |
| **How** | Files fragmented into 20-byte BLE advertisement chunks with sequence headers, receiver reassembles |
| **Config** | Receiver must scan for BLE manufacturer ID `0xFFFF` to reassemble fragments. |
</details>

<details align="center">
<summary><b>dns_tunnel</b> — DNS exfiltration</summary>

| | |
|---|---|
| **Usage** | Exfiltrate data encoded in DNS subdomain queries |
| **Why** | DNS is rarely blocked — works through most firewalls |
| **When** | HTTP/HTTPS blocked but DNS queries allowed |
| **How** | Base32-encodes data as DNS subdomain labels, sends TXT queries to your domain, DNS server captures data |
| **Config** | Edit `/root/Raspyjack/config/dns_tunnel/config.json` — set `domain` to a domain you control with an authoritative DNS server. |
</details>

<details align="center">
<summary><b>exfil_ftp</b> — FTP loot server</summary>

| | |
|---|---|
| **Usage** | Run FTP server serving the loot directory for easy download |
| **Why** | Standard protocol; any FTP client can bulk-download loot |
| **When** | Network access to Pi; bulk loot retrieval |
| **How** | pyftpdlib or socket-based FTP serving loot/ read-only |
</details>

<details align="center">
<summary><b>exfil_smb</b> — SMB loot sharing</summary>

| | |
|---|---|
| **Usage** | Serve loot via SMB or upload to remote share |
| **Why** | Windows-native; browse from file explorer |
| **When** | Windows networks; easy loot access |
| **How** | impacket-smbserver serves loot/ or smbclient uploads to remote share |
</details>

<details align="center">
<summary><b>exfil_usb</b> — USB drive auto-copy</summary>

| | |
|---|---|
| **Usage** | Auto-copy all loot to a USB drive when inserted |
| **Why** | Physical exfiltration — plug in, wait, unplug |
| **When** | Retrieving loot via physical access |
| **How** | pyudev detects USB insertion, mounts, copies loot/ to timestamped folder, unmounts |
</details>

<details align="center">
<summary><b>exfiltrate_discord</b> — Discord webhook exfil</summary>

| | |
|---|---|
| **Usage** | Zip all loot and upload to Discord webhook |
| **Why** | Quick one-shot exfiltration; easy to set up, hard to block |
| **When** | Internet access + Discord webhook configured |
| **How** | In-memory ZIP of all loot directories, uploaded as file attachment |
| **Config** | Edit Discord webhook URL in source or set in `/root/Raspyjack/discord_webhook.txt`. |
</details>

<details align="center">
<summary><b>http_exfil</b> — HTTP chunked exfiltration</summary>

| | |
|---|---|
| **Usage** | Send loot files as base64 chunks via HTTPS POST |
| **Why** | Works through proxies/firewalls; configurable and stealthy |
| **When** | Exfil server set up to receive HTTP POST |
| **How** | Base64-encodes files, sends as JSON chunks, custom headers and auth support |
| **Config** | Edit `/root/Raspyjack/config/http_exfil/config.json` — set `target_url` to your exfil server endpoint. |
</details>

<details align="center">
<summary><b>icmp_tunnel</b> — ICMP covert channel</summary>

| | |
|---|---|
| **Usage** | Hide data in ICMP echo request payloads |
| **Why** | ICMP ping rarely blocked; payloads hard to detect |
| **When** | HTTP and DNS blocked but ping allowed |
| **How** | scapy encodes file data in ICMP payload, optional XOR encryption |
| **Config** | Set target IP of the receiving machine. Optional: XOR encryption key. |
</details>

<details align="center">
<summary><b>dropbox_upload</b> — Dropbox loot uploader</summary>

| | |
|---|---|
| **Usage** | Upload loot files to Dropbox via API v2 with file browser and progress tracking |
| **Why** | Cloud exfiltration when direct network transfer is blocked; persistent remote access to loot |
| **When** | Post-exploitation loot retrieval; backup captured data to cloud |
| **How** | OAuth2 bearer token auth. File browser on LCD, single or bulk upload. Chunked upload for files >150MB. urllib.request, no external deps |
| **Config** | Token from `DROPBOX_TOKEN` env var or `/root/Raspyjack/loot/Dropbox/config.json` |
</details>

<details align="center">
<summary><b>reverse_ducky</b> — DuckyScript reverse shell generator</summary>

| | |
|---|---|
| **Usage** | Generate DuckyScript payloads that establish reverse shells on Windows/Linux/Mac targets |
| **Why** | Quick payload generation for USB HID injection attacks without manual scripting |
| **When** | Physical access to target machine; USB drop attacks |
| **How** | Generates OS-specific DuckyScript: Windows uses PowerShell encoded command, Linux uses bash -i, Mac uses Python. Character picker for callback IP/port. Saves to loot, optionally copies to USB |
| **Config** | Auto-detects local IP for callback. Default port 4444 |
</details>

---

### 🥷 Evasion Payloads

<details align="center">
<summary><b>fingerprint_spoof</b> — OS fingerprint spoofing</summary>

| | |
|---|---|
| **Usage** | Make the Pi appear as Windows, macOS, Cisco, or a printer to OS detection tools |
| **Why** | Fool nmap/p0f; avoid Pi-specific detection rules |
| **When** | Before any active operation |
| **How** | sysctl changes TTL (64 to 128 for Windows), TCP window size, DF bit. 5 presets |
</details>

<details align="center">
<summary><b>log_cleaner</b> — Forensic artifact cleanup</summary>

| | |
|---|---|
| **Usage** | Selectively clean operational traces while keeping loot |
| **Why** | Remove evidence before implant retrieval |
| **When** | End of engagement; before physical pickup |
| **How** | Shreds bash history, vacuums journal, flushes ARP/DNS cache, cleans auth logs. Never touches loot/ |
</details>

<details align="center">
<summary><b>mac_randomizer</b> — MAC address management</summary>

| | |
|---|---|
| **Usage** | Randomize, restore, or clone MAC addresses on any interface |
| **Why** | Bypass MAC-based NAC; avoid tracking; impersonate devices |
| **When** | Before network operations to avoid identification |
| **How** | `ip link set` to change MAC; supports random, restore, and clone from ARP-discovered devices |
</details>

<details align="center">
<summary><b>stealth_mode</b> — One-click invisibility</summary>

| | |
|---|---|
| **Usage** | Toggle all stealth measures: LEDs off, low WiFi power, random MACs, flush logs |
| **Why** | Minimize physical and electronic detectability in one action |
| **When** | After physical deployment; covert operations |
| **How** | Disables LEDs, reduces WiFi TX power, randomizes MACs, changes hostname, flushes logs. Fully reversible |
</details>

<details align="center">
<summary><b>timing_evasion</b> — Network timing randomizer</summary>

| | |
|---|---|
| **Usage** | Add random jitter to outgoing packets to evade timing-based IDS |
| **Why** | Many IDS detect scans by packet timing regularity |
| **When** | Before active scans or attacks |
| **How** | tc netem qdisc adds random delay: Light (1-10ms), Medium (10-50ms), Heavy (50-200ms) |
</details>

<details align="center">
<summary><b>traffic_shaper</b> — MITM stealth traffic control</summary>

| | |
|---|---|
| **Usage** | Shape traffic during MITM to keep latency unnoticeable |
| **Why** | MITM adds latency; suspicious slowness triggers investigation |
| **When** | During long-duration MITM operations |
| **How** | tc qdisc limits/prioritizes traffic to maintain baseline latency |
</details>

---

### 🔗 Remote Access Payloads

<details align="center">
<summary><b>pivot_proxy</b> — SOCKS5 pivot proxy</summary>

| | |
|---|---|
| **Usage** | SOCKS5 proxy for routing tools through the Pi into the internal network |
| **Why** | Pivot any external tool into the target network |
| **When** | After remote access established (Tailscale/SSH) |
| **How** | SOCKS5 CONNECT proxy on configurable port |
</details>

<details align="center">
<summary><b>port_forwarder</b> — TCP port forwarder</summary>

| | |
|---|---|
| **Usage** | Forward local ports to remote hosts through the Pi |
| **Why** | Expose internal services (RDP, SSH, web apps) externally |
| **When** | Need remote access to specific internal services |
| **How** | Bi-directional TCP relay, multiple rules supported |
</details>

<details align="center">
<summary><b>reverse_shell_gen</b> — Reverse shell generator</summary>

| | |
|---|---|
| **Usage** | Generate reverse shell one-liners + HTTP server + nc listener |
| **Why** | Quick payload generation for post-exploitation |
| **When** | After compromising a host; need shell callback |
| **How** | Generates bash/Python/PS/PHP/Perl/nc one-liners, serves via HTTP, starts listener |
</details>

<details align="center">
<summary><b>reverse_ssh</b> — Persistent reverse SSH tunnel</summary>

| | |
|---|---|
| **Usage** | Maintain persistent reverse SSH to external server |
| **Why** | Remote access through NAT/firewall with auto-reconnection |
| **When** | Long-term implant deployment |
| **How** | autossh with ServerAliveInterval, forwards port back to Pi's SSH |
| **Config** | `apt install autossh` — Edit `/root/Raspyjack/config/reverse_ssh/config.json` (remote_host, remote_user, ssh_key_path). Generate keypair with KEY2, add pubkey to remote server. |
</details>

<details align="center">
<summary><b>shell</b> — LCD terminal</summary>

| | |
|---|---|
| **Usage** | Interactive bash on the 128x128 LCD via USB keyboard |
| **Why** | Full command-line without network; troubleshooting on-device |
| **When** | WiFi/WebUI unavailable; direct physical access |
| **How** | PTY-based bash, evdev keyboard input, LCD terminal rendering with zoom |
</details>

<details align="center">
<summary><b>tailscale_control</b> — Tailscale VPN manager</summary>

| | |
|---|---|
| **Usage** | Control Tailscale VPN from the LCD |
| **Why** | Manage remote access tunnel without SSH |
| **When** | Enable/disable Tailscale, check status |
| **How** | Wraps tailscale CLI with LCD UI |
</details>

<details align="center">
<summary><b>pagecord</b> — Discord C2 bot</summary>

| | |
|---|---|
| **Usage** | Bi-directional command and control via Discord bot: execute commands, upload/download files, send status |
| **Why** | Persistent remote access through Discord infrastructure which is rarely blocked |
| **When** | Long-term implant management; when direct SSH/reverse shell is blocked by firewall |
| **How** | Polls Discord channel via HTTP API every 3s. Commands: !exec, !upload, !download, !status, !screenshot, !loot. Thread-safe state with immutable snapshots |
| **Config** | Bot token from `DISCORD_BOT_TOKEN` env var or `/root/Raspyjack/loot/Pagecord/config.json`. Never hardcoded |
</details>

<details align="center">
<summary><b>stealthlink</b> — HTTPS stealth reverse shell</summary>

| | |
|---|---|
| **Usage** | Reverse shell over HTTPS with keepalive polling and exponential backoff |
| **Why** | HTTPS blends with normal traffic; survives network interruptions with auto-reconnect |
| **When** | Implant in hostile networks with deep packet inspection; long-term persistence |
| **How** | Polls HTTPS server via GET for commands, sends output via POST with Bearer auth. Exponential backoff on failures (10s to 5min max). Shows connection stats on LCD |
| **Config** | Server URL, auth token, poll interval in `/root/Raspyjack/loot/StealthLink/config.json` |
</details>

---

### 🔍 Reconnaissance Payloads

<details align="center">
<summary><b>ad_recon</b> — Active Directory enumeration</summary>

| | |
|---|---|
| **Usage** | Enumerate AD users, groups, computers, GPOs via LDAP |
| **Why** | Map the AD for attack paths, admin accounts, high-value targets |
| **When** | Network access to domain controller (port 389/636) |
| **How** | ldapsearch or raw LDAP socket for anonymous/null-session enumeration |
| **Config** | Network access to a domain controller (port 389/636). Optional: `apt install ldap-utils`. |
</details>

<details align="center">
<summary><b>analyzer</b> — RF spectrum analyzer</summary>

| | |
|---|---|
| **Usage** | Real-time WiFi and BLE spectrum analysis |
| **Why** | Identify congested channels, hidden networks, BLE devices |
| **When** | Pre-engagement site survey |
| **How** | Scans 2.4/5 GHz WiFi + BLE, displays channel usage with peak detection |
</details>

<details align="center">
<summary><b>arp_scan_stealth</b> — Stealthy ARP scanner</summary>

| | |
|---|---|
| **Usage** | Slow ARP scan with randomized timing to evade IDS |
| **Why** | Fly under ARP scan detection thresholds |
| **When** | Networks with ARP scan monitoring |
| **How** | Randomized host order, 1-3s jitter, optional MAC spoofing |
</details>

<details align="center">
<summary><b>autoNmapScan</b> — Periodic Nmap scanner</summary>

| | |
|---|---|
| **Usage** | Automated Nmap scans on a schedule |
| **Why** | Recurring recon; detect new hosts over time |
| **When** | Long-term monitoring |
| **How** | Nmap at configurable intervals, saves to loot |
</details>

<details align="center">
<summary><b>auto_recon</b> — Plug-and-pwn auto recon</summary>

| | |
|---|---|
| **Usage** | Zero-interaction: ARP scan + nmap + Discord exfil automatically |
| **Why** | Drop and walk away; results arrive on Discord |
| **When** | Quick physical deployment (Shark Jack style) |
| **How** | Detects interface, ARP scans, nmap top-100, saves JSON, sends to Discord webhook |
| **Config** | Optional: set Discord webhook in `/root/Raspyjack/discord_webhook.txt` for auto-exfil. |
</details>

<details align="center">
<summary><b>bt_scan_classic</b> — Bluetooth Classic scanner</summary>

| | |
|---|---|
| **Usage** | Discover BT devices and enumerate their services (SDP) |
| **Why** | Find keyboards, mice, speakers, phones and their exposed services |
| **When** | Bluetooth recon |
| **How** | hcitool scan + sdptool browse for service enumeration |
</details>

<details align="center">
<summary><b>cam_finder</b> — Security camera detector</summary>

| | |
|---|---|
| **Usage** | Detect cameras by filtering WiFi for camera manufacturer OUIs |
| **Why** | Quickly identify surveillance cameras on network/WiFi |
| **When** | Physical security assessment |
| **How** | WiFi scan filtered for camera OUIs (Ring, Nest, Wyze, Hikvision, Dahua, etc.) |
</details>

<details align="center">
<summary><b>cctv_scanner</b> — CCTV camera discovery pipeline</summary>

| | |
|---|---|
| **Usage** | 8-stage camera discovery: scan, fingerprint, default creds, find streams |
| **Why** | Many IP cameras use default credentials — find and access them |
| **When** | Network access; camera security audit |
| **How** | Port scan (554, 8080, ONVIF), brand fingerprint (Hikvision/Dahua/Axis), test default creds, probe RTSP/MJPEG streams |
</details>

<details align="center">
<summary><b>cctv_viewer</b> — Live camera viewer on LCD</summary>

| | |
|---|---|
| **Usage** | Stream MJPEG camera feeds on the 128x128 LCD |
| **Why** | View cameras directly on device without a computer |
| **When** | After cctv_scanner discovers streams |
| **How** | HTTP streaming of multipart MJPEG, JPEG decode with PIL, 128x128 resize, LEFT/RIGHT switches cameras |
| **Config** | Populate `loot/CCTV/cctv_live.txt` from CCTV Scanner first (or add URLs manually: `Name | http://url`). |
</details>

<details align="center">
<summary><b>cert_scanner</b> — TLS certificate analyzer</summary>

| | |
|---|---|
| **Usage** | Extract hostnames, issuers, and misconfigurations from TLS certificates |
| **Why** | Internal hostnames leak in SAN fields; expired/self-signed certs reveal weak security |
| **When** | After discovering HTTPS services |
| **How** | ssl stdlib connects to TLS ports, extracts CN, SAN, issuer, validity, key size |
</details>

<details align="center">
<summary><b>device_scout</b> — WiFi + BLE device tracker</summary>

| | |
|---|---|
| **Usage** | Scan for WiFi and BLE devices with tracker detection (AirTag, Tile, etc.) |
| **Why** | Counter-surveillance; detect hidden trackers |
| **When** | Physical security sweeps |
| **How** | Simultaneous WiFi + BLE scan, identifies known tracker manufacturers, persistence scoring |
</details>

<details align="center">
<summary><b>dns_leaker</b> — Passive DNS/NBNS monitor</summary>

| | |
|---|---|
| **Usage** | Monitor DNS and NBNS queries to discover services passively |
| **Why** | Learn internal naming, find servers — all without sending a packet |
| **When** | Early recon; passive intelligence during MITM |
| **How** | Sniffs DNS (UDP 53) and NBNS (UDP 137), logs queried hostnames and clients |
</details>

<details align="center">
<summary><b>gatt_enum</b> — BLE GATT enumerator</summary>

| | |
|---|---|
| **Usage** | Map the full BLE service/characteristic API of a target device |
| **Why** | Find read/write/notify characteristics for exploitation |
| **When** | After ble_scanner identifies a target |
| **How** | gatttool connects and walks the GATT table listing services, characteristics, properties |
</details>

<details align="center">
<summary><b>honeypot</b> — Multi-port TCP honeypot</summary>

| | |
|---|---|
| **Usage** | Listen on multiple ports to detect and log unauthorized access attempts |
| **Why** | Early warning; detect attackers and malware scanning the network |
| **When** | Defensive; network monitoring |
| **How** | Listens on HTTP/SSH/Telnet/FTP/SMTP ports, JSONL logging, optional Discord alerts |
</details>

<details align="center">
<summary><b>mac_lookup</b> — MAC vendor lookup</summary>

| | |
|---|---|
| **Usage** | Identify device manufacturers from MAC addresses |
| **Why** | Reveals device types — Cisco routers, HP printers, Apple phones |
| **When** | After ARP/WiFi scans; enriching host data |
| **How** | IEEE OUI database (auto-downloaded), falls back to built-in 200 vendors |
</details>

<details align="center">
<summary><b>navarro</b> — Username OSINT</summary>

| | |
|---|---|
| **Usage** | Check if a username exists on 25+ online platforms |
| **Why** | Build target profiles from a single username |
| **When** | After obtaining a username from credential sniffing |
| **How** | Queries GitHub, Twitter, Instagram, LinkedIn, and 20+ more platforms |
</details>

<details align="center">
<summary><b>network_mapper</b> — Visual topology map</summary>

| | |
|---|---|
| **Usage** | Render network topology on the LCD screen |
| **Why** | Quick visual understanding of network layout |
| **When** | After scanning; situational awareness |
| **How** | Combines ARP + nmap data, renders nodes as colored boxes with connections |
</details>

<details align="center">
<summary><b>passive_os_detect</b> — Passive OS fingerprinting</summary>

| | |
|---|---|
| **Usage** | Identify OSes from TCP/IP fingerprints without sending probes |
| **Why** | Know Windows/Linux/macOS hosts passively |
| **When** | During MITM or passive capture |
| **How** | Analyzes TCP SYN: TTL, window size, MSS, DF bit against p0f-style signatures |
</details>

<details align="center">
<summary><b>service_banner</b> — Service version grabber</summary>

| | |
|---|---|
| **Usage** | Grab banners from open ports to identify software versions |
| **Why** | Software versions reveal specific vulnerabilities |
| **When** | After port scanning |
| **How** | Connects to common ports, sends protocol probes, captures response banners |
</details>

<details align="center">
<summary><b>smb_probe</b> — SMB host scanner</summary>

| | |
|---|---|
| **Usage** | Find hosts with SMB (port 445) open |
| **Why** | SMB hosts = file servers, DCs, print servers — high-value targets |
| **When** | Windows network recon |
| **How** | TCP 445 connect scan across local subnet |
</details>

<details align="center">
<summary><b>sniff_creds_live</b> — Credential aggregator dashboard</summary>

| | |
|---|---|
| **Usage** | Unified view of ALL credentials captured by every payload |
| **Why** | One screen to see everything — no checking each payload's loot |
| **When** | During or after engagement; unified credential overview |
| **How** | Scans 9 loot directories, parses each format, unified scrollable list with protocol filter |
</details>

<details align="center">
<summary><b>spycam_detector</b> — Hidden camera finder</summary>

| | |
|---|---|
| **Usage** | Detect hidden WiFi cameras by SSID patterns and manufacturer OUIs |
| **Why** | Find surveillance in hotel rooms, meeting rooms, Airbnbs |
| **When** | Physical security sweeps; counter-surveillance |
| **How** | Scans for IPCAM*/CAM-*/PV-* SSIDs, camera manufacturer OUIs, RSSI proximity estimation |
</details>

<details align="center">
<summary><b>subnet_mapper</b> — Full subnet mapping</summary>

| | |
|---|---|
| **Usage** | ARP scan + ports + OS detection in one pass |
| **Why** | Complete network picture with one command |
| **When** | Initial reconnaissance |
| **How** | ARP discovers hosts, SYN scans top 20 ports, OS guess from TTL |
</details>

<details align="center">
<summary><b>wall_of_flippers</b> — Flipper Zero detector</summary>

| | |
|---|---|
| **Usage** | Detect and track Flipper Zero devices via BLE |
| **Why** | Identify devices that might be attacking your network |
| **When** | Defensive; conference security |
| **How** | BLE scanner filtering for Flipper Zero characteristics |
</details>

<details align="center">
<summary><b>wardriving</b> — WiFi network mapper with GPS</summary>

| | |
|---|---|
| **Usage** | Map WiFi networks with optional GPS coordinates |
| **Why** | Geographic WiFi intelligence; find target networks |
| **When** | Pre-engagement recon; infrastructure mapping |
| **How** | Passive WiFi scan + GPS logging, exports JSON/CSV/KML |
</details>

<details align="center">
<summary><b>whois_lookup</b> — WHOIS + reverse DNS</summary>

| | |
|---|---|
| **Usage** | Look up organizations behind external IPs in captured traffic |
| **Why** | Identify communication targets and partners |
| **When** | After MITM; analyzing external communications |
| **How** | WHOIS queries + socket.getfqdn reverse DNS |
</details>

<details align="center">
<summary><b>wifi_client_map</b> — WiFi client-to-AP mapper</summary>

| | |
|---|---|
| **Usage** | Map which clients are connected to which access points |
| **Why** | Understand WiFi topology; find high-value targets |
| **When** | WiFi recon; before targeted attacks |
| **How** | Passive 802.11 FromDS/ToDS bit analysis |
</details>


<details align="center">
<summary><b>ap_hackstats</b> — AP statistics dashboard</summary>

| | |
|---|---|
| **Usage** | Live dashboard showing AP statistics: client count, data volume, power, channel, encryption |
| **Why** | Quickly identify high-value targets (most clients, most data) before attacking |
| **When** | Initial WiFi reconnaissance phase; selecting targets for evil twin or deauth |
| **How** | Runs airodump-ng in background, parses CSV output every 3s. Sortable by clients/power/channel. Export to JSON |
</details>

<details align="center">
<summary><b>client_hackstats</b> — Client WiFi statistics</summary>

| | |
|---|---|
| **Usage** | Aggregate statistics per WiFi client: probe requests, associations, packet count, vendor |
| **Why** | Profile individual devices; identify high-value targets by activity level |
| **When** | Client-focused recon; building target device profiles |
| **How** | Parses airodump-ng client section. Built-in OUI vendor lookup (~30 vendors). Sort by packets/probes |
</details>

<details align="center">
<summary><b>examine_ap</b> — Detailed AP examination</summary>

| | |
|---|---|
| **Usage** | Deep examination of a single AP: band, encryption details, cipher, auth type, signal, beacons, clients |
| **Why** | Full picture of target AP security before choosing attack vector |
| **When** | Pre-attack analysis; determining if WPA2/WPA3/OPN; checking client count |
| **How** | airodump-ng CSV parsing with three views: AP list, detail panel, connected clients list |
</details>

<details align="center">
<summary><b>osint_username</b> — Username OSINT checker</summary>

| | |
|---|---|
| **Usage** | Check if a username exists on 30+ social platforms (GitHub, X, Instagram, Reddit, LinkedIn, etc.) |
| **Why** | Build target profile from a single username; social engineering preparation |
| **When** | OSINT phase; identifying target's online presence from a known username |
| **How** | HTTP HEAD/GET to each site URL pattern. 200=found, 404=not found. Background thread with progress bar |
</details>

<details align="center">
<summary><b>trig_mac</b> — MAC address trigger</summary>

| | |
|---|---|
| **Usage** | Monitor network for a specific MAC address and alert when it appears |
| **Why** | Know exactly when a target device connects to the network |
| **When** | Waiting for a specific target; physical surveillance; conference tracking |
| **How** | Polls ip neigh + arp-scan every 3s. Flash screen on detection. Logs all detections with timestamps |
</details>

<details align="center">
<summary><b>flock_detect</b> — Device flock detector</summary>

| | |
|---|---|
| **Usage** | Detect groups of WiFi devices that consistently appear and disappear together |
| **Why** | Identify groups of people traveling together (e.g. security team) by their device correlation |
| **When** | Conference surveillance; identifying groups; counter-surveillance |
| **How** | Monitors probe requests via tcpdump. Tracks MAC timestamps. Jaccard similarity to correlate devices within 30s correlation window |
</details>

<details align="center">
<summary><b>shodan_query</b> — Shodan InternetDB query</summary>

| | |
|---|---|
| **Usage** | Query Shodan InternetDB for IP intelligence: open ports, hostnames, CVEs, CPEs |
| **Why** | Free, no API key needed; instant reconnaissance on any public IP |
| **When** | Identifying exposed services on target IPs; vulnerability discovery |
| **How** | Queries https://internetdb.shodan.io/{ip}. Auto-detects public IP. Character picker for manual input. Load IPs from loot |
</details>

<details align="center">
<summary><b>handshake_quality</b> — WPA handshake quality checker</summary>

| | |
|---|---|
| **Usage** | Analyze captured .cap files to determine if handshakes are complete and crackable |
| **Why** | Avoid wasting time cracking incomplete captures; prioritize quality handshakes |
| **When** | After handshake capture; before sending to hashcat/hashcat |
| **How** | Runs aircrack-ng and tcpdump to count EAPOL messages. Rates GOOD (4 EAPOL) / PARTIAL (2-3) / BAD (<2) |
</details>

<details align="center">
<summary><b>curly</b> — Interactive HTTP probe</summary>

| | |
|---|---|
| **Usage** | Send HTTP requests (GET/POST/HEAD/OPTIONS) to any URL and view response on LCD |
| **Why** | Quick web service probing without needing a full browser or terminal |
| **When** | Testing web services; checking if a target URL is alive; inspecting HTTP headers |
| **How** | Runs curl via subprocess. Shows color-coded status (2xx green, 4xx red), response time, size. Toggle headers/body view |
</details>

<details align="center">
<summary><b>jelly_sentinel</b> — Passive traffic sentinel</summary>

| | |
|---|---|
| **Usage** | Monitor network traffic passively: packet counts, top talkers, protocol distribution |
| **Why** | Situational awareness of network activity without active scanning |
| **When** | Initial network assessment; monitoring during long engagements; detecting anomalies |
| **How** | tcpdump on selected interface. Parses output for IP/protocol stats. Live dashboard with protocol bar chart |
</details>

<details align="center">
<summary><b>ethernet_recon</b> — Ethernet interface recon</summary>

| | |
|---|---|
| **Usage** | Discover hosts on Ethernet interfaces with detailed scanning |
| **Why** | Reconnaissance on wired networks (plugged into a switch/router) |
| **When** | Physical access to wired network; Ethernet-connected implant |
| **How** | Detects eth/usb/enp interfaces. arp-scan for host discovery. nmap quick scan on selected hosts |
</details>

<details align="center">
<summary><b>norse_recon</b> — Multi-tab recon suite</summary>

| | |
|---|---|
| **Usage** | Unified dashboard combining WiFi + BLE + Network reconnaissance in 3 tabs |
| **Why** | Complete environmental awareness in one payload instead of running 3 separate tools |
| **When** | Initial site survey; ongoing situational awareness |
| **How** | Tab 1: iw scan for WiFi APs. Tab 2: hcitool lescan for BLE. Tab 3: ip neigh + ss for network. Auto-refresh every 5s |
</details>

---

### 🛠️ Utilities Payloads

<details align="center">
<summary><b>auto_update</b> — System updater</summary>

| | |
|---|---|
| **Usage** | Backup + git pull + restart services |
| **Why** | Keep RaspyJack up to date |
| **When** | Internet connected |
| **How** | Backs up, git pulls, restarts systemd services |
</details>

<details align="center">
<summary><b>bt_keyboard_picker</b> — BT keyboard pairing</summary>

| | |
|---|---|
| **Usage** | Scan, pair, and connect Bluetooth keyboards via LCD |
| **Why** | Set up keyboard for shell payload |
| **When** | Keyboard setup |
| **How** | bluetoothctl scan/pair/trust/connect |
</details>

<details align="center">
<summary><b>c2_dashboard</b> — C2 overview dashboard</summary>

| | |
|---|---|
| **Usage** | Running payloads, loot stats, network, services — all on one screen |
| **Why** | Single-screen operational status |
| **When** | Check implant status during engagement |
| **How** | Reads /proc, loot dirs, interface IPs, systemctl. Auto-refreshes 5s |
</details>

<details align="center">
<summary><b>engagement_timer</b> — Operation countdown</summary>

| | |
|---|---|
| **Usage** | Timer with phase tracking for timed engagements |
| **Why** | Stay on schedule; track operational phases |
| **When** | Start of any timed engagement |
| **How** | Set duration, track phases (Recon/Exploit/Persist/Exfil/Cleanup), Discord alert on expiry |
</details>

<details align="center">
<summary><b>fast_wifi_connect</b> — Quick WiFi connect</summary>

| | |
|---|---|
| **Usage** | Auto-connect to strongest saved network |
| **Why** | Instant internet without menu navigation |
| **When** | Deployment; quick setup |
| **How** | Scans, matches saved profiles, connects to strongest |
</details>

<details align="center">
<summary><b>fast_wifi_switcher</b> — Interface toggle</summary>

| | |
|---|---|
| **Usage** | Switch between wlan0 and wlan1 quickly |
| **Why** | Toggle management vs attack interface |
| **When** | Switching operational modes |
| **How** | nmcli/ip interface selection |
</details>

<details align="center">
<summary><b>interface_status</b> — Network interface monitor</summary>

| | |
|---|---|
| **Usage** | Live eth0/eth1 status and traffic stats |
| **Why** | Quick connectivity check |
| **When** | Troubleshooting |
| **How** | Reads /sys/class/net for state and RX/TX bytes |
</details>

<details align="center">
<summary><b>keyboard_tester</b> — USB keyboard test</summary>

| | |
|---|---|
| **Usage** | Display key presses on LCD |
| **Why** | Verify keyboard works before using shell |
| **When** | After keyboard connection |
| **How** | evdev key events displayed on LCD |
</details>

<details align="center">
<summary><b>LanTest</b> — LAN speed test</summary>

| | |
|---|---|
| **Usage** | Measure LAN throughput via iperf3 |
| **Why** | Network performance baseline |
| **When** | Diagnostics |
| **How** | iperf3 against target server |
</details>

<details align="center">
<summary><b>latency</b> — RTT and jitter monitor</summary>

| | |
|---|---|
| **Usage** | TCP latency monitor with rolling graph |
| **Why** | Detect issues; measure MITM overhead |
| **When** | During MITM or diagnostics |
| **How** | TCP connect RTT to targets, rolling graph display |
</details>

<details align="center">
<summary><b>loot_browser</b> — File browser for loot</summary>

| | |
|---|---|
| **Usage** | Browse loot/ on LCD with file preview |
| **Why** | Review captured data in the field |
| **When** | Quick loot review |
| **How** | File browser with navigation, text preview, size display |
</details>

<details align="center">
<summary><b>notification_center</b> — Alert aggregator</summary>

| | |
|---|---|
| **Usage** | Central notification feed from all payloads |
| **Why** | Know when any payload captures something |
| **When** | Leave running during operations |
| **How** | Watches .notifications.jsonl + new loot, color-coded severity, Discord push |
</details>

<details align="center">
<summary><b>packet_replay</b> — PCAP replayer</summary>

| | |
|---|---|
| **Usage** | Replay .pcap files from loot |
| **Why** | Reproduce network conditions; test IDS |
| **When** | Testing; analysis |
| **How** | scapy PcapReader (streaming, memory-safe), sendp replay |
</details>

<details align="center">
<summary><b>payload_scheduler</b> — Cron-like scheduler</summary>

| | |
|---|---|
| **Usage** | Schedule payloads at specific times or on repeat |
| **Why** | Automate operations — recon every 4 hours, exfil at midnight |
| **When** | Long-term deployment |
| **How** | Config in /root/Raspyjack/config/scheduler/, checks every 30s, launches subprocesses |
| **Config** | Schedules stored in `/root/Raspyjack/config/scheduler/schedule.json`. |
</details>

<details align="center">
<summary><b>qr_generator</b> — QR code display</summary>

| | |
|---|---|
| **Usage** | Generate QR on LCD: IP, WebUI URL, WiFi, custom text |
| **Why** | Share access info instantly by phone scan |
| **When** | Setup; team coordination |
| **How** | python3-qrcode, 120x120 centered on LCD |
</details>

<details align="center">
<summary><b>system_monitor</b> — Resource dashboard</summary>

| | |
|---|---|
| **Usage** | CPU, RAM, temp, disk, uptime, network — real-time |
| **Why** | Monitor Pi health; detect overheating or memory pressure |
| **When** | During intensive operations |
| **How** | Reads /proc/stat, /proc/meminfo, thermal_zone, os.statvfs, /proc/net/dev |
</details>

<details align="center">
<summary><b>WanTest</b> — Internet speed test</summary>

| | |
|---|---|
| **Usage** | Download/upload speed measurement |
| **Why** | Verify bandwidth for exfiltration |
| **When** | After internet connection |
| **How** | speedtest-cli |
</details>

<details align="center">
<summary><b>webui</b> — WebUI URL display</summary>

| | |
|---|---|
| **Usage** | Show WebUI URL on LCD |
| **Why** | Find the URL to access from browser |
| **When** | Setup |
| **How** | Detects IPs, displays https://IP/ |
</details>

<details align="center">
<summary><b>wifi_manager_payload</b> — WiFi management UI</summary>

| | |
|---|---|
| **Usage** | Full WiFi management on LCD |
| **Why** | Manage profiles, scan, connect without SSH |
| **When** | WiFi setup |
| **How** | Launches WiFi LCD management interface |
</details>

<details align="center">
<summary><b>alarm_clock</b> — Programmable alarm</summary>

| | |
|---|---|
| **Usage** | Large time display with configurable alarm; UP/DOWN set hour, LEFT/RIGHT set minute |
| **Why** | Timed operations without an external clock or phone |
| **When** | Scheduled engagement start, timed drops, or field naps |
| **How** | KEY1 arms/disarms, KEY2 toggles 12h/24h. Visual full-screen flash on alarm trigger |
</details>

<details align="center">
<summary><b>button_combo</b> — Button combo actions</summary>

| | |
|---|---|
| **Usage** | Map simultaneous button combos to arbitrary shell commands |
| **Why** | Create hidden shortcuts for emergency actions (wipe, screenshot, kill) |
| **When** | Operational deployment where quick secret actions are needed |
| **How** | JSON config maps combos (e.g. KEY1+KEY2) to commands; continuous monitoring for simultaneous presses |
</details>

<details align="center">
<summary><b>client_access_mgr</b> — Client access manager</summary>

| | |
|---|---|
| **Usage** | MAC-based whitelist/blacklist for portal access via iptables rules |
| **Why** | Control which clients can reach captive portal or network services |
| **When** | Evil portal or rogue AP engagements requiring selective access |
| **How** | Shows connected clients, OK adds to whitelist, KEY1 adds to blacklist; applies iptables rules |
</details>

<details align="center">
<summary><b>display_image</b> — LCD image viewer</summary>

| | |
|---|---|
| **Usage** | Browse and display PNG/JPG/GIF/BMP images on the LCD |
| **Why** | Preview captured screenshots or set a custom screensaver image |
| **When** | Reviewing visual loot or customizing the device appearance |
| **How** | File browser with fit/fill/stretch resize modes; option to set selected image as screensaver |
</details>

<details align="center">
<summary><b>favorites_manager</b> — Payload favorites</summary>

| | |
|---|---|
| **Usage** | Browse all payloads, mark favorites, and launch them from a filtered list |
| **Why** | Quick access to frequently used payloads without scrolling through all |
| **When** | Day-to-day use when you have go-to payloads |
| **How** | KEY1 toggles favorite, KEY2 switches to favorites view, OK launches. Stored in JSON |
</details>

<details align="center">
<summary><b>gv_alerts</b> — Webhook notification alerts</summary>

| | |
|---|---|
| **Usage** | Monitor loot directory and send webhook alerts on new file detection |
| **Why** | Get real-time push notifications when any payload captures data |
| **When** | Unattended deployments where you need remote alerts |
| **How** | Polls loot directory at configurable interval; sends Discord/Slack/generic webhook on new files |
</details>

<details align="center">
<summary><b>hackstats_dashboard</b> — Attack statistics</summary>

| | |
|---|---|
| **Usage** | Aggregated stats from loot directory: handshakes, credentials, scans, hosts |
| **Why** | At-a-glance engagement progress and productivity metrics |
| **When** | Mid-engagement review or post-operation debrief |
| **How** | Scans loot subdirectories, counts files by extension, shows timeline by hour |
</details>

<details align="center">
<summary><b>handshake_sanitiser</b> — Handshake cleaner</summary>

| | |
|---|---|
| **Usage** | Strip non-EAPOL frames from .cap/.pcap files for cleaner cracking input |
| **Why** | Smaller files crack faster; removes noise from captures |
| **When** | After capturing WPA handshakes, before uploading to hashcat/hashtopolis |
| **How** | Uses tshark to filter EAPOL only. Single or batch mode. Output to Handshakes_Clean/ |
</details>

<details align="center">
<summary><b>hashtopolis_upload</b> — Hashtopolis uploader</summary>

| | |
|---|---|
| **Usage** | Upload .hc22000/.hccapx hash files to a Hashtopolis server via REST API |
| **Why** | Offload cracking to distributed Hashtopolis infrastructure from the field |
| **When** | After converting handshakes; when local cracking is too slow |
| **How** | Character picker for server URL and API key config; uploads via REST API |
</details>

<details align="center">
<summary><b>hccapx_converter</b> — Hashcat converter</summary>

| | |
|---|---|
| **Usage** | Convert .cap files to .hc22000 format for hashcat cracking |
| **Why** | Hashcat requires .hc22000; raw captures are not directly usable |
| **When** | After capturing WPA handshakes, before cracking |
| **How** | Uses hcxpcapngtool (or cap2hccapx fallback). Single or batch conversion with hash counting |
</details>

<details align="center">
<summary><b>icmp_alert</b> — ICMP ping alert</summary>

| | |
|---|---|
| **Usage** | Monitor incoming ICMP ping requests and alert on each one received |
| **Why** | Detect network scanning or liveness checks targeting the device |
| **When** | Defensive monitoring; detecting reconnaissance against the implant |
| **How** | Captures ICMP via tcpdump; shows source IP, timestamp, and running counter |
</details>

<details align="center">
<summary><b>irc_chat</b> — IRC client</summary>

| | |
|---|---|
| **Usage** | Connect to IRC servers, join channels, send and receive messages from the LCD |
| **Why** | Out-of-band communication channel that bypasses common monitoring |
| **When** | Team coordination during engagements; covert comms |
| **How** | Connects to configurable server (default: irc.libera.chat), character picker for input, auto-generated nick |
</details>

<details align="center">
<summary><b>morse_code</b> — Morse encoder/decoder</summary>

| | |
|---|---|
| **Usage** | Encode text to visual dots/dashes or decode manual input back to text |
| **Why** | Covert communication or educational tool |
| **When** | Encoding messages for non-digital transmission; learning Morse |
| **How** | Standard ITU table. Decode mode: KEY1 for dot, OK for dash. Visual output on LCD |
</details>

<details align="center">
<summary><b>net_tools</b> — 7-in-1 network tools</summary>

| | |
|---|---|
| **Usage** | Ping, traceroute, mtr, nslookup, netstat, route, and ARP table in one menu |
| **Why** | Essential network diagnostics without SSH access |
| **When** | Troubleshooting connectivity, verifying routes, checking DNS |
| **How** | Interactive menu with character picker for IP/hostname input; scrollable results |
</details>

<details align="center">
<summary><b>news_reader</b> — RSS feed reader</summary>

| | |
|---|---|
| **Usage** | Read security news from TheHackersNews, BleepingComputer, KrebsOnSecurity |
| **Why** | Stay informed on latest vulnerabilities and exploits during downtime |
| **When** | Idle time between operations; checking for relevant zero-days |
| **How** | Parses RSS feeds, scrollable article list with summary view. Configurable feed URLs |
</details>

<details align="center">
<summary><b>package_installer</b> — Package installer</summary>

| | |
|---|---|
| **Usage** | Install apt or pip packages interactively from the LCD |
| **Why** | Add missing tools in the field without SSH access |
| **When** | Missing a dependency or tool during an engagement |
| **How** | Character picker for package name, scrollable install output, shows installed package count |
</details>

<details align="center">
<summary><b>password_generator</b> — Password generator</summary>

| | |
|---|---|
| **Usage** | Generate cryptographically secure passwords with configurable options |
| **Why** | Create strong passwords for rogue APs, portals, or test accounts |
| **When** | Setting up infrastructure that needs random credentials |
| **How** | Uses Python secrets module. Length 8-64, toggle lower/upper/digits/symbols. Save to loot |
</details>

<details align="center">
<summary><b>payload_search</b> — Payload search</summary>

| | |
|---|---|
| **Usage** | Search installed payloads by keyword with docstring preview |
| **Why** | Quickly find the right payload without browsing all categories |
| **When** | You know what you need but not which payload does it |
| **How** | Keyword matching against payload names and docstrings extracted via ast.parse |
</details>

<details align="center">
<summary><b>port_alert</b> — Port alert monitor</summary>

| | |
|---|---|
| **Usage** | Periodic nmap scan that alerts on newly opened ports in local subnet |
| **Why** | Detect new services or backdoors appearing on the network |
| **When** | Continuous defensive monitoring during engagement |
| **How** | Scans subnet every 120s, compares against baseline, alerts on new open ports |
</details>

<details align="center">
<summary><b>process_killer</b> — Process manager</summary>

| | |
|---|---|
| **Usage** | List processes sorted by memory with kill capability |
| **Why** | Kill hung payloads or reclaim memory without SSH |
| **When** | Device running slow; rogue process consuming resources |
| **How** | UP/DOWN to navigate, KEY1 sends SIGTERM, KEY2 sends SIGKILL, OK refreshes list |
</details>

<details align="center">
<summary><b>skimmer_scanner</b> — BLE skimmer scanner</summary>

| | |
|---|---|
| **Usage** | Detect known Bluetooth skimmer modules (HC-05, HC-06, JDY-31) via BLE scan |
| **Why** | Find credit card skimmers at ATMs, gas pumps, or payment terminals |
| **When** | Physical security sweeps; counter-fraud checks |
| **How** | BLE scan filtering for known skimmer device names; red flash alert on suspicious devices |
</details>

<details align="center">
<summary><b>strip_clients</b> — Client and AP filter</summary>

| | |
|---|---|
| **Usage** | Filter connected clients by signal strength or APs by encryption type |
| **Why** | Focus on nearby targets or find unencrypted access points |
| **When** | WiFi recon refinement; identifying weak targets |
| **How** | Two modes: client filter by RSSI threshold, AP filter showing only open/unencrypted. Export results |
</details>

<details align="center">
<summary><b>translator</b> — Text translator</summary>

| | |
|---|---|
| **Usage** | Translate text between 10 languages using MyMemory free API |
| **Why** | Translate captured foreign-language data or SSIDs in the field |
| **When** | International engagements; decoding non-English content |
| **How** | Character picker for input, select target language (EN/FR/ES/DE/IT/PT/JA/ZH/RU/AR), scrollable result |
</details>

<details align="center">
<summary><b>usb_unmount</b> — USB safe unmount</summary>

| | |
|---|---|
| **Usage** | List USB storage devices and safely unmount/eject them |
| **Why** | Prevent data corruption when removing USB drives with loot |
| **When** | Before physically unplugging any USB storage device |
| **How** | Lists USB devices from lsblk, unmount + power off with udisksctl. Confirmation before ejecting |
</details>

<details align="center">
<summary><b>weather</b> — Weather display</summary>

| | |
|---|---|
| **Usage** | Fetch and display current weather conditions on the LCD |
| **Why** | Plan outdoor wardriving or physical recon around weather |
| **When** | Before outdoor operations; quick weather check |
| **How** | Fetches from wttr.in via curl. City selector with persistence. Shows temperature, wind, humidity, precipitation |
</details>

<details align="center">
<summary><b>WigleStats</b> — Wardriving stats + WiGLE upload</summary>

| | |
|---|---|
| **Usage** | View wardriving statistics and upload .csv data to WiGLE API |
| **Why** | Contribute to WiGLE database and track personal wardriving progress |
| **When** | After wardriving sessions; uploading collected WiFi survey data |
| **How** | Uploads .csv to api.wigle.net with Basic auth. Shows upload progress and stats |
</details>

<details align="center">
<summary><b>video_player</b> — LCD video player</summary>

| | |
|---|---|
| **Usage** | Play MP4, AVI, and MKV video files on the LCD screen with a built-in file browser |
| **Why** | Review recorded footage, play media, or display video content directly on the device |
| **When** | Reviewing captured surveillance footage; displaying instructional videos; downtime entertainment |
| **How** | File browser navigates filesystem for video files. ffmpeg decodes frames and renders to LCD at native resolution. Controls: OK = pause/resume, LEFT/RIGHT = seek, KEY3 = exit |
</details>

<details align="center">
<summary><b>iface_manager</b> — Network interface manager</summary>

| | |
|---|---|
| **Usage** | Centralized management of all network interfaces: WiFi, Ethernet, and Bluetooth |
| **Why** | Quick toggle of interface states, monitor mode, and rfkill without memorizing CLI commands |
| **When** | Setting up interfaces before an engagement; toggling monitor mode; troubleshooting connectivity; enabling/disabling radios |
| **How** | Lists all WiFi, ETH, and BT interfaces with live status. Actions: UP/DOWN toggle, rfkill block/unblock, monitor mode on/off via airmon-ng. Color-coded interface states on LCD |
</details>


---

### 🔧 Hardware Payloads

<details align="center">
<summary><b>gpio_tripwire</b> — Physical intrusion detector</summary>

| | |
|---|---|
| **Usage** | Monitor GPIO pins for door sensors, PIR motion, etc. |
| **Why** | Alert when someone approaches the implant or enters a room |
| **When** | Physical security; implant protection |
| **How** | GPIO interrupt on state change, LCD alert + Discord webhook + optional buzzer |
| **Config** | Wire sensors to GPIO pins. Optional: Discord webhook for remote alerts. |
</details>

<details align="center">
<summary><b>gps_tracker</b> — GPS logging</summary>

| | |
|---|---|
| **Usage** | Continuous GPS tracking with NMEA parsing |
| **Why** | Geo-tag data; wardriving integration; movement tracking |
| **When** | GPS module connected (NEO-6M via serial) |
| **How** | Parses $GPGGA/$GPRMC for lat/lon/speed/altitude, CSV + GPX export |
| **Config** | Serial GPS module (e.g. NEO-6M) on `/dev/ttyUSB0` or `/dev/serial0` at 9600 baud. |
</details>

<details align="center">
<summary><b>i2c_scanner</b> — I2C bus scanner</summary>

| | |
|---|---|
| **Usage** | Discover I2C devices connected to the Pi |
| **Why** | Identify sensors, displays, modules |
| **When** | Hardware setup; device identification |
| **How** | smbus probes 127 addresses, matches against known device database |
</details>

<details align="center">
<summary><b>led_control</b> — LED status patterns</summary>

| | |
|---|---|
| **Usage** | Visual status feedback via Pi LEDs |
| **Why** | At-a-glance operational state |
| **When** | During operations; stealth (all off) |
| **How** | sysfs LED control: idle/scanning/attacking/alert/stealth patterns |
</details>

<details align="center">
<summary><b>nfc_reader</b> — NFC/RFID card reader</summary>

| | |
|---|---|
| **Usage** | Read NFC cards — UIDs, NDEF, MIFARE sector dumps |
| **Why** | Clone access cards; test NFC security |
| **When** | PN532 module connected via I2C |
| **How** | I2C communication with PN532, card polling, MIFARE Classic dumps with default keys |
| **Config** | PN532 NFC module connected via I2C (addr 0x24). `dtparam=i2c_arm=on` in config.txt. |
</details>

<details align="center">
<summary><b>lte_configure</b> — LTE/4G modem configuration</summary>

| | |
|---|---|
| **Usage** | Configure and manage LTE/4G modems: set APN, connect/disconnect, view signal strength |
| **Why** | Mobile data connectivity when WiFi is unavailable or for independent C2 channel |
| **When** | Field deployments without WiFi; setting up cellular backhaul |
| **How** | Uses mmcli (ModemManager) to detect modem, set APN, manage connections. Shows signal bars and registration status on LCD |
</details>

<details align="center">
<summary><b>mobile_gps</b> — Smartphone GPS receiver</summary>

| | |
|---|---|
| **Usage** | Turn a smartphone into a GPS source by serving a web page with geolocation API |
| **Why** | GPS without dedicated hardware; use any smartphone as position source |
| **When** | Wardriving without GPS module; location tracking during engagements |
| **How** | HTTP server on port 8888 serves HTML with JavaScript navigator.geolocation. Phone sends coords to RPi. Logs track to CSV |
</details>

---

### 🎮 Games (25)

> All games: **D-pad** = move, **OK** = action, **KEY1** = restart, **KEY3** = exit

<details align="center">
<summary>View all 24 games</summary>

| Game | Description |
|------|-------------|
| **2048** | Sliding number puzzle — merge tiles to reach 2048 |
| **asteroids** | Rotating ship, thrust, shoot splitting asteroids |
| **Breakout** | Classic brick breaker with paddle and ball |
| **connect4** | Connect 4 vs minimax AI (3 difficulty levels) |
| **flappy** | Flappy Bird — tap to flap, dodge pipes |
| **frogger** | Cross roads and rivers, ride logs, fill 5 home slots |
| **minesweeper** | 8x8 grid, 10 mines, flag and reveal |
| **pacman** | Pac-Man with 4 AI ghosts (Blinky, Pinky, Inky, Clyde) |
| **pong** | Pong vs AI with increasing ball speed |
| **simon** | Simon Says memory sequence with 4 colors |
| **snake** | Classic Snake — eat, grow, don't crash |
| **sokoban** | Box-pushing puzzle, 10 levels, undo support |
| **space_invaders** | 4 rows of aliens, shields, 3 lives |
| **tetris** | Rotate, move, drop, clear lines |
| **tictactoe** | Tic-Tac-Toe vs unbeatable minimax AI |
| **conways_game_of_life** | Cellular automaton simulation |
</details>

<details align="center">
<summary><b>text_adventure</b> — LLM text adventure</summary>

| | |
|---|---|
| **Usage** | AI-powered cyberpunk text adventure using Claude API with offline fallback |
| **Why** | Interactive entertainment; showcase AI integration on embedded device |
| **When** | Downtime during engagements; demo of API capabilities |
| **How** | Calls Anthropic Messages API (claude-haiku-4-5-20251001). System prompt generates scenes with [A]/[B] choices. 8-scene offline fallback when no API key |
| **Config** | ANTHROPIC_API_KEY env var or /root/Raspyjack/loot/Games/llm_config.json |
</details>

<details align="center">
<summary><b>neon_bikes</b> — Tron Light Cycles</summary>

| | |
|---|---|
| **Usage** | 2-player Tron game vs AI on 64x64 grid: leave trails, avoid walls |
| **Why** | Classic arcade game adapted for tiny screen |
| **When** | Downtime; arcade fun |
| **How** | AI uses flood-fill reachability heuristic. Player green, AI red. Score = survival ticks |
</details>

<details align="center">
<summary><b>glitch_runner</b> — Cyberpunk endless runner</summary>

| | |
|---|---|
| **Usage** | Side-scrolling runner: jump tall obstacles, duck low ones, increasing speed |
| **Why** | Addictive arcade gameplay with cyberpunk aesthetic |
| **When** | Quick gaming sessions |
| **How** | Green/magenta/cyan colors. Glitch death effect (random pixel noise). Persistent high score |
</details>

<details align="center">
<summary><b>labyrinth</b> — Random maze</summary>

| | |
|---|---|
| **Usage** | Navigate randomly generated mazes from top-left to bottom-right exit |
| **Why** | Procedurally generated puzzles; endless replayability |
| **When** | Puzzle time |
| **How** | DFS recursive backtracking maze generation. 15x15 grid. Timer. KEY2 reveals BFS solution path |
</details>

<details align="center">
<summary><b>puzzle</b> — 15-puzzle sliding tiles</summary>

| | |
|---|---|
| **Usage** | Classic 4x4 sliding tile puzzle: arrange tiles 1-15 in order |
| **Why** | Classic brain teaser on tiny screen |
| **When** | Quick puzzle break |
| **How** | Scrambled via 150+ random valid moves (guaranteed solvable). Move counter. Color-coded tiles |
</details>

<details align="center">
<summary><b>war</b> — Network war strategy</summary>

| | |
|---|---|
| **Usage** | Turn-based strategy: attack, defend, scan, and patch network nodes vs AI |
| **Why** | Educational cybersecurity game teaching attack/defense concepts |
| **When** | Learning or downtime |
| **How** | 5 nodes per side (WEB/DB/DNS/FW/VPN). Actions: SCAN/ATTACK/DEFEND/PATCH. Combat: damage = attack - defense + random |
</details>

<details align="center">
<summary><b>1988</b> — Retro arcade shooter</summary>

| | |
|---|---|
| **Usage** | Top-down shooter: enemies descend, LEFT/RIGHT to move, OK to fire |
| **Why** | Classic 1980s arcade nostalgia on retro hardware |
| **When** | Arcade sessions |
| **How** | Grid formation enemies bounce side-to-side. 3 lives. Speed increases every level. Score +10 per kill |
</details>

<details align="center">
<summary><b>game_boy_emulator</b> — Game Boy emulator</summary>

| | |
|---|---|
| **Usage** | Run Game Boy ROMs on the LCD screen |
| **Why** | Retro gaming on tiny hardware |
| **When** | ROM files available; retro gaming sessions |
| **How** | Emulates Game Boy hardware. Load ROMs from filesystem |
</details>


---

---

### 📶 NFC / RFID Payloads

<details align="center">
<summary><b>cap_flipper_nfc</b> — Flipper Zero-style NFC interface (ST25R3916)</summary>

| | |
|---|---|
| **Usage** | Full NFC suite: Read, Saved, Emulate, EMV, Write NDEF. Supports MIFARE Classic 1K/4K, Ultralight, NTAG, EMV contactless cards |
| **Why** | All-in-one NFC tool matching Flipper Zero capabilities on the CardputerZero |
| **When** | NFC card analysis, cloning badges, reading bank cards, writing NDEF tags |
| **How** | ST25R3916 via SPI, ISO14443A, Crypto1 auth for MIFARE, ISO14443-4 for EMV. Save/load in Flipper .nfc format |
| **Config** | Requires Cap CC1101+NFC HAT |
</details>

<details align="center">
<summary><b>nfc_reader</b> — Universal NFC card reader</summary>

| | |
|---|---|
| **Usage** | Read and identify NFC cards — UID, ATQA, SAK, card type, NDEF content, hex dump |
| **Why** | First step in NFC analysis: identify what you're dealing with |
| **When** | Reconnaissance of unknown NFC cards |
| **How** | Auto-detects PN532 (UART/I2C), ACR122U (USB), or Cap HAT (SPI). Reads ISO14443A |
</details>

<details align="center">
<summary><b>nfc_emv</b> — Contactless bank card reader</summary>

| | |
|---|---|
| **Usage** | Read contactless EMV cards: PAN, expiry, cardholder name, country, currency, PIN tries, ATC, transaction logs |
| **Why** | EMV security testing and education — shows what data is exposed via contactless |
| **When** | Payment security assessments, demonstrating contactless data exposure |
| **How** | PPSE discovery → multi-AID scan (47 AIDs: Visa, MC, CB, Amex, JCB) → GPO → READ RECORD → log parsing. Fallback direct AID probing for cards that don't respond to PPSE |
</details>

<details align="center">
<summary><b>nfc_cloner</b> — Clone NFC cards to blank cards</summary>

| | |
|---|---|
| **Usage** | Load a saved dump and write it to a new MIFARE Classic or Ultralight card |
| **Why** | Duplicate access badges for testing or backup |
| **When** | Physical access control testing; badge duplication |
| **How** | Browse saved dumps, select target, write all sectors. Detects Magic Gen1a/Gen2 cards for UID cloning |
</details>

<details align="center">
<summary><b>nfc_crack</b> — MIFARE Classic key cracker</summary>

| | |
|---|---|
| **Usage** | Brute-force MIFARE Classic sector keys with extended dictionary (~100 common keys) |
| **Why** | Recover unknown keys to read/write protected sectors |
| **When** | Access badge analysis where default keys don't work |
| **How** | Dictionary attack with visual progress grid showing cracked/locked/active sectors |
</details>

<details align="center">
<summary><b>nfc_bruteforce</b> — Advanced NFC key brute-force</summary>

| | |
|---|---|
| **Usage** | Extended brute-force beyond dictionary: UID-derived keys, manufacturer patterns, incremental search |
| **Why** | Find keys when standard dictionaries fail |
| **When** | Stubborn MIFARE Classic cards with non-standard keys |
| **How** | Generates candidate keys from UID transforms, common vendor patterns, then incremental. Per-sector targeting |
</details>

<details align="center">
<summary><b>nfc_scanner</b> — Continuous NFC detection</summary>

| | |
|---|---|
| **Usage** | Non-stop NFC scanning — logs all cards entering the field with type, UID, and EMV masked PAN |
| **Why** | Passively monitor NFC activity, discover cards in the environment |
| **When** | Reconnaissance; monitoring a doorway or desk for badges |
| **How** | Continuous poll loop with history and CSV export |
</details>

<details align="center">
<summary><b>nfc_saved</b> — NFC card dump manager</summary>

| | |
|---|---|
| **Usage** | Browse, view, delete, and export saved NFC card dumps |
| **Why** | Manage your collection of cloned/dumped cards |
| **When** | After reading/cracking cards, before cloning |
| **How** | Reads loot directory, displays card info, supports Flipper .nfc export format |
</details>

<details align="center">
<summary><b>nfc_ndef_writer</b> — Write NDEF records to tags</summary>

| | |
|---|---|
| **Usage** | Write URL, text, or WiFi config NDEF records to Ultralight/NTAG tags |
| **Why** | Configure NFC tags for demos, rickrolls, WiFi sharing |
| **When** | Preparing NFC tags for social engineering or convenience |
| **How** | On-screen keyboard for input, NDEF TLV encoding, write to NTAG/Ultralight pages |
</details>

<details align="center">
<summary><b>nfc_amiibo</b> — Nintendo Amiibo reader/cloner</summary>

| | |
|---|---|
| **Usage** | Read and identify Nintendo Amiibo figures (NTAG215), clone to blank tags |
| **Why** | Backup or duplicate Amiibo figures |
| **When** | Gaming, Amiibo collection management |
| **How** | Reads NTAG215, identifies character from database (top 50), full page dump for cloning |
</details>

<details align="center">
<summary><b>nfc_hotel</b> — Hotel key card reader</summary>

| | |
|---|---|
| **Usage** | Read hotel key cards using hospitality-specific key dictionaries |
| **Why** | Analyze hotel access control systems (Assa Abloy, Dormakaba, Onity, Salto) |
| **When** | Physical security assessments of hotel systems |
| **How** | MIFARE Classic with vendor-specific key dictionaries targeting hospitality sectors |
</details>

<details align="center">
<summary><b>nfc_transport</b> — Transit card reader</summary>

| | |
|---|---|
| **Usage** | Read transit cards (Calypso/Navigo, DESFire-based transport) — contracts, counters, last events |
| **Why** | Analyze public transport card data |
| **When** | Transit system security research |
| **How** | Calypso protocol support, environment/contract/event extraction |
</details>

<details align="center">
<summary><b>nfc_magic</b> — Magic card detector</summary>

| | |
|---|---|
| **Usage** | Detect magic card type: Gen1a, Gen2 (CUID), Gen3 (UFUID), Gen4 (GDM), or genuine |
| **Why** | Know if a card can be UID-cloned before attempting |
| **When** | Before cloning operations — choose the right blank card |
| **How** | Sends backdoor commands specific to each generation to detect response |
</details>

<details align="center">
<summary><b>nfc_format</b> — NFC card formatter</summary>

| | |
|---|---|
| **Usage** | Erase/format NFC cards — wipe data, reset keys, clear NDEF |
| **Why** | Prepare cards for cloning or reset to factory state |
| **When** | Recycling cards, cleaning up after tests |
| **How** | Writes default keys and zeros to all sectors |
</details>

<details align="center">
<summary><b>nfc_fuzzer</b> — NFC APDU fuzzer</summary>

| | |
|---|---|
| **Usage** | Interactive APDU terminal — send custom commands, decode responses, scan SFI/records |
| **Why** | Explore unknown or proprietary NFC card applications |
| **When** | Reverse engineering NFC protocols, finding undocumented features |
| **How** | Manual hex APDU editor, template library, automatic SFI record scanner |
</details>

<details align="center">
<summary><b>cu_autopwn</b> — Chameleon Ultra automatic attack</summary>

| | |
|---|---|
| **Usage** | One-click MIFARE Classic attack: detect card, run darkside/nested/hardnested, full dump, load into slot |
| **Why** | Fastest path from unknown card to cloned emulation |
| **When** | Quick badge cloning in the field |
| **How** | Chameleon Ultra hardware-accelerated Crypto1 attacks via serial. Batch key check → darkside → nested → dump |
| **Config** | Requires Chameleon Ultra USB |
</details>

<details align="center">
<summary><b>cu_clone</b> — Chameleon Ultra quick clone</summary>

| | |
|---|---|
| **Usage** | Read a card and store it into a Chameleon slot for instant emulation |
| **Why** | Clone and emulate badges in seconds |
| **When** | Physical access testing; badge duplication |
| **How** | Supports MIFARE Classic, Ultralight/NTAG, EM4100. 8 emulation slots |
| **Config** | Requires Chameleon Ultra USB |
</details>

<details align="center">
<summary><b>cu_slot_manager</b> — Chameleon Ultra slot manager</summary>

| | |
|---|---|
| **Usage** | View and manage the 8 emulation slots — activate, enable/disable, switch reader/tag mode |
| **Why** | Organize multiple cloned badges on one device |
| **When** | Managing multiple access badges |
| **How** | Serial commands to Chameleon Ultra for slot configuration |
| **Config** | Requires Chameleon Ultra USB |
</details>

<details align="center">
<summary><b>cu_lf_reader</b> — Chameleon Ultra LF reader</summary>

| | |
|---|---|
| **Usage** | Read 125kHz badges (EM4100, HID Prox) using Chameleon Ultra |
| **Why** | Read low-frequency access badges without a Proxmark3 |
| **When** | Quick LF badge reconnaissance |
| **How** | Single scan or continuous mode via Chameleon Ultra serial |
| **Config** | Requires Chameleon Ultra USB |
</details>

<details align="center">
<summary><b>cu_battery</b> — Chameleon Ultra dashboard</summary>

| | |
|---|---|
| **Usage** | Device info: battery level, firmware version, slots overview |
| **Why** | Monitor Chameleon Ultra health and configuration |
| **When** | Before field operations — check battery and slot status |
| **How** | Serial queries for device status |
| **Config** | Requires Chameleon Ultra USB |
</details>

<details align="center">
<summary><b>pm3_autopwn</b> — Proxmark3 automatic attack</summary>

| | |
|---|---|
| **Usage** | Auto-crack MIFARE Classic keys using darkside/nested/hardnested on Proxmark3 |
| **Why** | Leverage PM3 hardware for fastest Crypto1 cracking |
| **When** | MIFARE Classic badge security assessments |
| **How** | `hf mf autopwn` via PM3 client over USB serial |
| **Config** | Requires Proxmark3 (Easy, RDV2, or RDV4) |
</details>

<details align="center">
<summary><b>pm3_sniff</b> — Proxmark3 NFC/RFID sniffer</summary>

| | |
|---|---|
| **Usage** | Passive sniffing of card-reader communications — capture auth sequences, extract keys |
| **Why** | Eavesdrop on reader-card exchanges to recover keys without touching the card |
| **When** | Covert key extraction near a reader |
| **How** | HF sniff (13.56 MHz ISO14443A/MIFARE) or LF sniff (125 kHz HID/EM4100) via PM3 |
| **Config** | Requires Proxmark3 |
</details>

<details align="center">
<summary><b>pm3_lf_reader</b> — Proxmark3 LF reader</summary>

| | |
|---|---|
| **Usage** | Read 125kHz badges: EM4100, HID, Indala, AWID |
| **Why** | Identify LF badge type and extract card number/facility code |
| **When** | LF access control reconnaissance |
| **How** | `lf search` + protocol-specific reads via PM3 client |
| **Config** | Requires Proxmark3 |
</details>

<details align="center">
<summary><b>pm3_lf_clone</b> — Proxmark3 LF clone</summary>

| | |
|---|---|
| **Usage** | Clone 125kHz badges (EM4100, HID, Indala) to T5577 writable cards |
| **Why** | Duplicate low-frequency access badges |
| **When** | Physical access testing with LF systems |
| **How** | Browse saved LF dumps, write to blank T5577 via PM3, verify clone |
| **Config** | Requires Proxmark3 + T5577 cards |
</details>

<details align="center">
<summary><b>pm3_lf_brute</b> — Proxmark3 LF brute-force</summary>

| | |
|---|---|
| **Usage** | Brute-force HID/EM4100 badge IDs by simulating each card number on the PM3 antenna |
| **Why** | Find valid badge numbers for a known facility code |
| **When** | Physical access testing when you know the FC but not the card number |
| **How** | Iterates card numbers, simulates via PM3 LF antenna. Configurable FC, start/end range, HID/EM4100 mode |
| **Config** | Requires Proxmark3 |
</details>

<details align="center">
<summary><b>pm3_iclass</b> — Proxmark3 iCLASS reader</summary>

| | |
|---|---|
| **Usage** | Read and dump HID iCLASS/PicoPass cards — CSN, config, credential blocks, Wiegand data |
| **Why** | Analyze high-security HID iCLASS access control systems |
| **When** | Assessments of iCLASS-based physical access control |
| **How** | `hf iclass` commands via PM3 with default key attempts for full dump |
| **Config** | Requires Proxmark3 (RDV4 recommended for iCLASS) |
</details>

---

### 📻 SDR Payloads

<details align="center">
<summary><b>cap_flipper_subghz</b> — Sub-GHz Flipper Zero-style (CC1101)</summary>

| | |
|---|---|
| **Usage** | Full Sub-GHz suite: Read, Read RAW, Saved, Decode .sub, Freq Analyzer, Add Manually, Bruteforce, Radio Settings. 112+ protocols |
| **Why** | Flipper Zero-level Sub-GHz capabilities on the CardputerZero |
| **When** | Garage doors, gates, remotes, weather sensors, car key analysis |
| **How** | CC1101 via SPI, hybrid TX engine (C native libgpiod + Python gpiod + FIFO streaming). Flipper .sub format save/load. Protocols: Princeton, CAME, Nice FLO, KeeLoq, Holtek, vehicle keys (Ford, Kia, Honda, PSA, VAG) |
| **Config** | Requires Cap CC1101+NFC HAT |
</details>

<details align="center">
<summary><b>cc1101_chat</b> — Sub-GHz text chat</summary>

| | |
|---|---|
| **Usage** | Walkie-talkie-style text messaging over CC1101 at 868 MHz (2-FSK) |
| **Why** | Off-grid communication without WiFi/cellular |
| **When** | Field comms, CTF challenges, mesh networking experiments |
| **How** | CC1101 packet mode with sync word + CRC. TCA8418 keyboard for typing |
| **Config** | Requires Cap CC1101+NFC HAT. Two devices needed |
</details>

<details align="center">
<summary><b>sdr_adsb</b> — ADS-B aircraft tracker</summary>

| | |
|---|---|
| **Usage** | Track aircraft on 1090 MHz: callsign, altitude, speed, position, airline, route |
| **Why** | Aviation monitoring, flight tracking, airspace awareness |
| **When** | Plane spotting, security awareness of overhead traffic |
| **How** | dump1090 for decoding (auto-built, V4 compatible), offline aircraft database for enrichment (registration, type, operator). WebUI radar map. AGC gain for both V4 and clone SDRs |
| **Config** | Requires RTL-SDR dongle. `dump1090` auto-compiled on first use |
</details>

<details align="center">
<summary><b>sdr_aprs</b> — APRS station tracker</summary>

| | |
|---|---|
| **Usage** | Receive APRS packets on 144.800 MHz — decode callsigns, positions, telemetry |
| **Why** | Monitor amateur radio APRS network, locate stations and repeaters |
| **When** | Ham radio monitoring, emergency comms awareness |
| **How** | RTL-SDR + direwolf (auto-installed) for packet decoding. LCD map with station positions and distance/bearing from observer |
| **Config** | Requires RTL-SDR. `direwolf` auto-installed |
</details>

<details align="center">
<summary><b>sdr_meteor</b> — Meteor M2 satellite receiver</summary>

| | |
|---|---|
| **Usage** | Receive weather satellite images from space — predict passes, capture LRPT, decode images |
| **Why** | Download real satellite imagery directly from orbiting weather satellites |
| **When** | Satellite pass windows (predicted via SGP4/TLE). Best with clear sky view |
| **How** | SGP4 pass prediction (auto-installs sgp4), RTL-SDR capture on 137.1/137.9 MHz, SatDump LRPT QPSK decoding. WebUI map with orbit tracks and capture footprint |
| **Config** | Requires RTL-SDR. `sgp4` pip auto-installed. `satdump` recommended |
</details>

<details align="center">
<summary><b>sdr_pocsag</b> — POCSAG/FLEX pager decoder</summary>

| | |
|---|---|
| **Usage** | Decode pager messages on 466 MHz in real-time — POCSAG and FLEX protocols |
| **Why** | Pager networks still carry hospital, emergency, and commercial messages in cleartext |
| **When** | Passive radio monitoring (legal passive reception) |
| **How** | rtl_fm piped to multimon-ng (both auto-installed). Frequency presets for common pager bands |
| **Config** | Requires RTL-SDR. `multimon-ng` auto-installed |
</details>

<details align="center">
<summary><b>sdr_scanner</b> — Multi-band radio scanner</summary>

| | |
|---|---|
| **Usage** | Scan Airband (AM), Marine VHF, PMR446, FM Broadcast, Emergency — pauses on active signals |
| **Why** | Listen to radio activity across multiple bands |
| **When** | Radio monitoring, finding active frequencies |
| **How** | rtl_fm with squelch-based signal detection. Band presets with AM/FM modes. Manual and scan modes |
| **Config** | Requires RTL-SDR |
</details>

<details align="center">
<summary><b>sdr_subghz</b> — Sub-GHz ISM analyzer (rtl_433)</summary>

| | |
|---|---|
| **Usage** | Decode 200+ ISM protocols on 433/868 MHz: remotes, weather stations, doorbells, TPMS, home automation |
| **Why** | Passive monitoring of all Sub-GHz activity in range using RTL-SDR |
| **When** | Reconnaissance of wireless devices in an area |
| **How** | rtl_433 protocol decoder (auto-installed). Live/Log/Raw/Stats views |
| **Config** | Requires RTL-SDR. `rtl_433` auto-installed |
</details>

<details align="center">
<summary><b>sdr_suite</b> — Full SDR radio suite</summary>

| | |
|---|---|
| **Usage** | Waterfall display, FM/AM/SSB/CW demodulation, frequency scanner, band presets, IQ recording, bookmarks |
| **Why** | General-purpose SDR receiver for exploration and analysis |
| **When** | Signal hunting, frequency monitoring, radio experimentation |
| **How** | RTL-SDR or SoapySDR backend. FFT waterfall on LCD. Configurable gain, bandwidth, demod mode |
| **Config** | Requires RTL-SDR. Optional: `python3-soapysdr` for HackRF |
</details>

<details align="center">
<summary><b>sdr_replay</b> — SDR capture and replay</summary>

| | |
|---|---|
| **Usage** | Record raw IQ signals and replay via rpitx — Flipper-style capture/replay for ISM bands |
| **Why** | Replay garage doors, gates, doorbells that use fixed codes |
| **When** | Testing replay attack resilience of wireless devices |
| **How** | RTL-SDR for capture (315/433/868/915 MHz), rpitx for TX replay via GPIO. Capture library browser |
| **Config** | Requires RTL-SDR. Optional: `rpitx` for replay |
</details>

---

### 🤖 AI Payloads

<details align="center">
<summary><b>birdnet</b> — BirdNET Live bird identification</summary>

| | |
|---|---|
| **Usage** | Real-time bird species identification from microphone audio — 6000+ species, confidence scores, detection history |
| **Why** | Identify birds by their songs and calls without expertise |
| **When** | Outdoor sessions, nature walks, wildlife monitoring |
| **How** | BirdNET TFLite FP16 model (auto-downloaded), ES8389 built-in mic, 3-second audio chunks at 48kHz. ~120MB RAM required |
</details>

<details align="center">
<summary><b>speech_to_text</b> — Offline speech recognition</summary>

| | |
|---|---|
| **Usage** | Real-time speech-to-text transcription from microphone using Vosk — supports multiple languages |
| **Why** | Transcribe speech offline without cloud services |
| **When** | Note-taking, accessibility, voice commands |
| **How** | Vosk offline ASR engine with language model selection. Scrollable transcript with save to file |
</details>

<details align="center">
<summary><b>voice_journal</b> — Voice-to-text journal</summary>

| | |
|---|---|
| **Usage** | Record voice entries and auto-transcribe — browse, play, and read saved entries |
| **Why** | Hands-free note taking and journaling |
| **When** | Field notes, voice memos, daily journaling |
| **How** | Records audio + runs Vosk transcription. Entries saved with timestamp, audio file, and text transcript |
</details>

<details align="center">
<summary><b>network_anomaly</b> — ML-based network anomaly detector</summary>

| | |
|---|---|
| **Usage** | Learn normal network traffic patterns, then alert on anomalies using Isolation Forest |
| **Why** | Detect intrusions, exfiltration, or unusual network behavior without signatures |
| **When** | Network security monitoring, IDS complement |
| **How** | Captures traffic features (packet sizes, rates, ports), trains Isolation Forest model, flags outliers. Live/Alerts/Stats views |
</details>

<details align="center">
<summary><b>object_detector</b> — Real-time object detection</summary>

| | |
|---|---|
| **Usage** | Detect 90 object classes (persons, cars, animals, etc.) from camera feed using MobileNet SSD |
| **Why** | Visual monitoring, security camera analysis, fun demos |
| **When** | Physical security assessments, surveillance testing |
| **How** | MobileNet SSD TFLite model, IMX219 camera, adjustable confidence threshold. Screenshot with bounding boxes |
| **Config** | Requires IMX219 camera module |
</details>

