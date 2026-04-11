<div align="center">

# 📶 WiFi Manager

</div>

---

## Overview
RaspyJack includes a WiFi management system for scanning, connecting, and switching interfaces. It supports **dual-interface** setups (eth0 + wlanX) and lets you control which interface tools use.

---

## Tools Used
- **nmcli / NetworkManager** (WiFi scanning and connection)
- RaspyJack WiFi modules (`wifi/` folder)

---

## How It Works
1. Detects WiFi interfaces (wlan0/wlan1/wlan2).
2. Scans for networks using **nmcli** (ensures scan cache consistency with connect).
3. Connects using the user-selected interface via **Interface Config** menu.
4. Supports **dual-interface** operation: wlan0 on one AP, wlan1 on another (or monitor mode).
5. Status bar shows active interface + connected SSID at all times.

---

## Setup / Requirements
- USB WiFi dongle with monitor mode for attacks.
- WiFi profiles stored in `wifi/profiles/`.

---

## Profiles
Example profile:
```json
{
  "ssid": "HomeNetwork",
  "password": "your_password_here",
  "interface": "auto",
  "priority": 3,
  "auto_connect": true,
  "created": "2024-01-01T12:00:00",
  "last_used": null,
  "notes": "Home WiFi network - highest priority"
}
```

---

## Menu Actions (Full WiFi Manager)
<ul>
  <li><strong>Scan Networks</strong>: scan available WiFi via nmcli on the active interface</li>
  <li><strong>Saved Profiles</strong>: connect or delete saved WiFi profiles (JSON)</li>
  <li><strong>Quick Connect</strong>: auto-connect to best saved network in range</li>
  <li><strong>Disconnect</strong>: disconnect the active interface from WiFi</li>
  <li><strong>Interface Config</strong>: select active interface (wlan0/wlan1/eth0), shows connection status per interface with <code>*</code> marker on active</li>
  <li><strong>Status & Info</strong>: SSID, IP, interface, dongle count</li>
</ul>

## Fast WiFi Connect (standalone payload)
Auto-connect to strongest saved WiFi with interface selection. Reads passwords from both **nmcli saved connections** and **WiFi Manager JSON profiles** (`wifi/profiles/`). Includes host discovery after connection.

---

## ❓ FAQ

<ul>
  <li><strong>Q: WiFi manager says “WiFi not available”.</strong><br/>A: The WiFi system or dongle is not detected. Install dependencies and check `/sys/class/net` for wlan interfaces.</li>
  <li><strong>Q: How do I force tools to use wlan1?</strong><br/>A: Use **Switch Interface** or the **Route Control** menu to set wlan1 as default.</li>
  <li><strong>Q: “No wireless interface found”.</strong><br/>A: Check <code>/sys/class/net</code> and ensure the dongle is detected (lsusb).</li>
  <li><strong>Q: Scan returns empty list.</strong><br/>A: Make sure the interface is up and not blocked by rfkill.</li>
  <li><strong>Q: “Device or resource busy”.</strong><br/>A: Another tool is using the interface (monitor mode, airodump, etc.).</li>
</ul>
