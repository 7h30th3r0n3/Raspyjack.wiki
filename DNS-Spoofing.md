<div align="center">

# 🧪 DNS Spoofing

</div>

---

## Overview
DNS spoofing redirects victim requests to a local phishing page. RaspyJack uses Ettercap's `dns_spoof` plugin and runs a PHP server for the selected template.

---

## Tools Used
- **ettercap** (dns_spoof plugin + ARP MITM)
- **php** (built-in web server)

---

## How It Works
<ul>
  <li>Rewrites <code>/etc/ettercap/etter.dns</code> to point spoofed domains to the Pi IP.</li>
  <li>Starts a PHP web server from the selected template in <code>DNSSpoof/sites/</code>.</li>
  <li>Runs Ettercap in ARP MITM mode with <code>dns_spoof</code>.</li>
</ul>

---

## Setup / Requirements
- `ettercap-text-only` and `php` installed by the installer.
- An active interface with network access.

---

## Templates (Sites)
Templates are stored in:
- `DNSSpoof/sites/<site_name>/`

Add a new site by:
1. Creating a folder in `DNSSpoof/sites/`.
2. Adding its name to `SITES` in `raspyjack.py`.

---

## Captures
Captured data is stored in:
- `DNSSpoof/captures/`

---

## ❓ FAQ

<ul>
  <li><strong>Q: The phishing page doesn’t load on the victim.</strong><br/>A: Ensure the victim is on the same LAN, the interface is correct, and DNS spoofing is running. Also confirm port 80 is reachable.</li>
  <li><strong>Q: Can I customize a template?</strong><br/>A: Yes, edit the HTML/PHP files in the selected site folder.</li>
  <li><strong>Q: “php: Address already in use”.</strong><br/>A: Another PHP server is running. Stop it or reboot before starting again.</li>
  <li><strong>Q: Ettercap fails to start.</strong><br/>A: Ensure <code>ettercap-text-only</code> is installed and the interface is up.</li>
  <li><strong>Q: Captures folder stays empty.</strong><br/>A: The phishing page must receive form submissions; test with a lab client.</li>
</ul>
