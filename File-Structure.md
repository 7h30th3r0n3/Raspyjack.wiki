<div align="center">

# 🗂 File Structure

</div>

---

## Project Tree (Key Files)
```
Raspyjack/
├── raspyjack.py
├── install_raspyjack.sh
├── gui_conf.json
├── LCD_1in44.py
├── LCD_Config.py
├── discord_webhook.txt
├── Icons/
├── img/
├── github-img/
├── payloads/
│   ├── autoNmapScan.py
│   ├── auto_update.py
│   ├── deauth.py
│   ├── fast_wifi_switcher.py
│   ├── wardriving.py
│   └── ...
├── wifi/
│   ├── wifi_manager.py
│   ├── wifi_lcd_interface.py
│   ├── wifi_switch.py
│   ├── raspyjack_integration.py
│   ├── route_control.py
│   └── profiles/
├── DNSSpoof/
│   ├── captures/
│   └── sites/
├── loot/
│   ├── MITM/
│   └── Nmap/
└── Responder/
```

---

## Notes
<ul>
  <li><code>payloads/</code> is scanned at runtime to build the Payload menu.</li>
  <li><code>loot/</code> stores scan results and captures.</li>
  <li><code>DNSSpoof/sites/</code> contains phishing templates.</li>
  <li><code>Responder/</code> is bundled and writes logs to <code>Responder/logs/</code>.</li>
</ul>
