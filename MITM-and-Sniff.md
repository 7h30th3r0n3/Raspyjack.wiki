<div align="center">

# 🕵️ MITM and Sniff

</div>

---

## Overview
RaspyJack can launch an ARP-based MITM attack with traffic capture and save packets to a PCAP file.

---

## Tools Used
- **arp-scan** (host discovery)
- **arpspoof** (ARP poisoning)
- **tcpdump** (packet capture)

---

## How It Works
<ol>
  <li>Select the active interface (eth0 or wlanX).</li>
  <li>Detect local network and choose /24 or /16 if needed.</li>
  <li>Scan hosts using <code>arp-scan</code>.</li>
  <li>Start ARP poisoning between gateway and hosts.</li>
  <li>Enable IP forwarding and capture traffic with <code>tcpdump</code>.</li>
</ol>

---

## Setup / Requirements
- Tools installed by `install_raspyjack.sh`.
- Network with multiple hosts.

---

## Output
PCAP files are saved to:
- `loot/MITM/network_traffic_<timestamp>.pcap`

---

## ❓ FAQ

<ul>
  <li><strong>Q: Why does it say “No hosts found”?</strong><br/>A: The interface may not be connected to a LAN with other devices, or ARP scan is blocked.</li>
  <li><strong>Q: How do I open the PCAP?</strong><br/>A: Copy the file to a PC and open it in Wireshark.</li>
  <li><strong>Q: “arp-scan: command not found”.</strong><br/>A: Install it with <code>sudo apt install arp-scan</code> or rerun the installer.</li>
  <li><strong>Q: No traffic in the capture.</strong><br/>A: Ensure IP forwarding is enabled and victims are actually sending traffic.</li>
  <li><strong>Q: “Device or resource busy” on interface.</strong><br/>A: Another tool is using the interface. Stop it or choose a different interface.</li>
</ul>
