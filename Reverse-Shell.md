<div align="center">

# 🐚 Reverse Shell

</div>

---

## Overview
RaspyJack can launch a reverse shell using `ncat` on port 4444.

---

## Tools Used
- **ncat** (Netcat from Nmap)

---

## How It Works
- **Default Reverse** picks the active interface, asks for the last IP octet, and connects to `<target_ip>:4444` with `/bin/bash`.
- **Remote Reverse** uses a hardcoded target (`192.168.1.30:4444`).

---

## Setup / Requirements
- `ncat` installed (via `install_raspyjack.sh`).
- A listener must be running on the target:
```bash
nc -lvnp 4444
```

---

## ❓ FAQ

<ul>
  <li><strong>Q: The reverse shell doesn’t connect. Why?</strong><br/>A: Confirm the listener is running, the target IP is correct, and there is network reachability.</li>
  <li><strong>Q: Can I change the port or target?</strong><br/>A: Yes, edit the reverse shell functions in `raspyjack.py`.</li>
  <li><strong>Q: “ncat: command not found”.</strong><br/>A: Install it with <code>sudo apt install ncat</code>.</li>
  <li><strong>Q: Connection refused.</strong><br/>A: The listener isn’t running or a firewall blocks port 4444.</li>
  <li><strong>Q: It connects then immediately closes.</strong><br/>A: The remote listener may be non-interactive or closes after receiving data.</li>
</ul>
