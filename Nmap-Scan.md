<div align="center">

# 🛰️ Nmap Scan

</div>

---

## Overview
RaspyJack includes multiple Nmap profiles for fast reconnaissance. Results are saved in `loot/Nmap/` and can be posted to Discord as file attachments.

---

## Tools Used
- **nmap** (scan engine)
- **ip / netifaces** (target network discovery)
- **Discord webhook** (optional reporting)

---

## How It Works
1. RaspyJack selects the best interface (eth0 or wlanX) and lets you override.
2. It detects the local network and offers mask overrides (/24, /16, /8) when needed.
3. It runs Nmap with the chosen profile and saves output to a timestamped file.
4. If a webhook is configured, it sends the file to Discord asynchronously.

---

## Scan Profiles
<table>
  <tr><th>Label</th><th>Nmap Arguments</th></tr>
  <tr><td>Quick Scan</td><td>-T5</td></tr>
  <tr><td>Full Port Scan</td><td>-p-</td></tr>
  <tr><td>Service Scan</td><td>-T5 -sV</td></tr>
  <tr><td>Vulnerability</td><td>-T5 -sV --script vuln</td></tr>
  <tr><td>Full Vulns</td><td>-p- -sV --script vuln</td></tr>
  <tr><td>OS Scan</td><td>-T5 -A</td></tr>
  <tr><td>Intensive Scan</td><td>-O -p- --script vuln</td></tr>
  <tr><td>Stealth SYN Scan</td><td>-sS -T4</td></tr>
  <tr><td>UDP Scan</td><td>-sU -T4</td></tr>
  <tr><td>Ping Sweep</td><td>-sn</td></tr>
  <tr><td>Top100 Scan</td><td>--top-ports 100 -T4</td></tr>
  <tr><td>HTTP Enumeration</td><td>-p 80,81,443,8080,8443 -sV --script http-enum,http-title</td></tr>
</table>

---

## Setup / Requirements
- Nmap is installed by `install_raspyjack.sh`.
- An active interface with an IP is required.

---

## Output
- Files are written to `loot/Nmap/<scan_name>_<timestamp>.txt`.
- View from **Read file → Nmap**.

---

## ❓ FAQ

<ul>
  <li><strong>Q: Why does the scan show “No network”?</strong><br/>A: The selected interface has no IP. Connect ethernet or use WiFi Manager to connect a wlanX interface.</li>
  <li><strong>Q: Can I change the scan profiles?</strong><br/>A: Yes, edit the `SCANS` dict in `raspyjack.py` and restart the UI.</li>
  <li><strong>Q: Why is Discord empty?</strong><br/>A: Ensure `discord_webhook.txt` contains a valid URL and restart RaspyJack.</li>
  <li><strong>Q: I get “nmap: command not found”.</strong><br/>A: Run the installer or install manually: <code>sudo apt install nmap</code>.</li>
  <li><strong>Q: The scan takes forever or hangs.</strong><br/>A: Try a smaller subnet (/24) or use Ping Sweep to validate hosts first.</li>
  <li><strong>Q: “Failed to determine route” / “No route to host”.</strong><br/>A: Your interface has no default gateway. Use WiFi Manager or plug ethernet.</li>
</ul>
