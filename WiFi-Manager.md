<div align="center">

# 📶 WiFi Manager

</div>

---

## Overview
RaspyJack includes a WiFi management system for scanning, connecting, and switching interfaces. It supports **dual-interface** setups (eth0 + wlanX) and lets you control which interface tools use.

---

## Tools Used
- **iwconfig / iwlist / wpa_supplicant** (WiFi control)
- **NetworkManager** (optional integration)
- RaspyJack WiFi modules (`wifi/` folder)

---

## How It Works
1. Detects WiFi interfaces (wlan0/wlan1/wlan2).
2. Scans for networks and saves profiles as JSON files.
3. Connects using the chosen interface.
4. Updates routing so tools use the selected interface.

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

## Menu Actions
<ul>
  <li><strong>FAST WiFi Switcher</strong>: quick wlan0/wlan1 switching UI</li>
  <li><strong>INSTANT Toggle 0↔1</strong>: toggles between wlan0 and wlan1</li>
  <li><strong>Switch Interface</strong>: choose the default interface for RaspyJack tools</li>
  <li><strong>Show Interface Info</strong>: detailed interface status</li>
  <li><strong>Route Control</strong>: manage system default route</li>
</ul>

---

## ❓ FAQ

<ul>
  <li><strong>Q: WiFi manager says “WiFi not available”.</strong><br/>A: The WiFi system or dongle is not detected. Install dependencies and check `/sys/class/net` for wlan interfaces.</li>
  <li><strong>Q: How do I force tools to use wlan1?</strong><br/>A: Use **Switch Interface** or the **Route Control** menu to set wlan1 as default.</li>
  <li><strong>Q: “No wireless interface found”.</strong><br/>A: Check <code>/sys/class/net</code> and ensure the dongle is detected (lsusb).</li>
  <li><strong>Q: Scan returns empty list.</strong><br/>A: Make sure the interface is up and not blocked by rfkill.</li>
  <li><strong>Q: “Device or resource busy”.</strong><br/>A: Another tool is using the interface (monitor mode, airodump, etc.).</li>
</ul>
