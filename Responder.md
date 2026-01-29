<div align="center">

# 🪪 Responder

</div>

---

## Overview
Responder can be started and stopped from the RaspyJack menu. It performs LLMNR, NBT-NS, and MDNS poisoning to capture credentials on local networks.

---

## Tools Used
- **Responder** (bundled in `Responder/`)

---

## How It Works
- RaspyJack picks the best interface and launches:
```
python3 /root/Raspyjack/Responder/Responder.py -Q -I <interface>
```
- Responder listens for name-resolution requests and offers poisoned responses.

---

## Setup / Requirements
- Responder is included in the repository.
- An active interface with an IP is required.

---

## Logs
Logs are stored in:
- `Responder/logs/`

View them via **Read file → Responder**.

---

## ❓ FAQ

<ul>
  <li><strong>Q: Why am I not seeing hashes?</strong><br/>A: Responder needs clients to make LLMNR/NBT-NS/MDNS requests. Try a lab environment with known test hosts.</li>
  <li><strong>Q: Can I change Responder configuration?</strong><br/>A: Yes, edit `Responder/Responder.conf`.</li>
  <li><strong>Q: “Responder already running”.</strong><br/>A: Use **Responder OFF** or kill the process before starting again.</li>
  <li><strong>Q: “Permission denied” when binding ports.</strong><br/>A: Run RaspyJack as root (service runs as root by default).</li>
  <li><strong>Q: No files in Responder/logs.</strong><br/>A: Wait for clients to trigger name-resolution requests in a lab environment.</li>
</ul>
