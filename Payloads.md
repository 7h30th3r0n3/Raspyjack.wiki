<div align="center">

# 🧩 Payloads

</div>

---

## 💡 What Are Payloads?
Payloads are **standalone Python scripts** stored in `payloads/`. RaspyJack scans this folder at runtime and builds the **Payload** menu automatically.

**Anyone can add a payload**:
1. Create a new `.py` file in `payloads/`.
2. Use the LCD + buttons like the examples (see `example_show_buttons.py`).
3. It will appear automatically in the Payload menu.

---

## 🧪 How to Create Your Own (Step by Step)
<ol>
  <li>Copy <code>payloads/example_show_buttons.py</code> and rename it.</li>
  <li>Keep the <code>KEY3</code> exit behavior (clean return to RaspyJack).</li>
  <li>Draw on the LCD with <code>LCD_1in44</code> + PIL (Image/ImageDraw).</li>
  <li>Test manually: <code>python3 payloads/your_payload.py</code>.</li>
  <li>Restart RaspyJack to refresh the Payload menu.</li>
</ol>

---

## 🧰 Minimal Template (Copy/Paste)
```python
#!/usr/bin/env python3
import os, sys, time, signal
sys.path.append(os.path.abspath(os.path.join(__file__, '..', '..')))

import RPi.GPIO as GPIO
import LCD_1in44, LCD_Config
from PIL import Image, ImageDraw, ImageFont

KEY3_PIN = 16
GPIO.setmode(GPIO.BCM)
GPIO.setup(KEY3_PIN, GPIO.IN, pull_up_down=GPIO.PUD_UP)

LCD = LCD_1in44.LCD()
LCD.LCD_Init(LCD_1in44.SCAN_DIR_DFT)
WIDTH, HEIGHT = 128, 128
font = ImageFont.load_default()

running = True
def cleanup(*_):
    global running
    running = False

signal.signal(signal.SIGINT, cleanup)
signal.signal(signal.SIGTERM, cleanup)

while running:
    if GPIO.input(KEY3_PIN) == 0:
        break
    img = Image.new("RGB", (WIDTH, HEIGHT), "black")
    d = ImageDraw.Draw(img)
    d.text((6, 6), "Hello Payload", font=font, fill="#00FF00")
    LCD.LCD_ShowImage(img, 0, 0)
    time.sleep(0.1)
```

---

## 📋 Built-in Payloads (Detailed)
<table>
  <tr><th>Payload</th><th>Description</th><th>Notes / Requirements</th></tr>
  <tr><td>Breakout.py</td><td>Classic Breakout arcade game for the LCD HAT.</td><td>Joystick + KEY1/KEY3</td></tr>
  <tr><td>game_Breakout.py</td><td>Alternate Breakout implementation.</td><td>Joystick + KEY1/KEY3</td></tr>
  <tr><td>snake.py</td><td>Snake game with joystick movement.</td><td>KEY3 quits</td></tr>
  <tr><td>game_snake.py</td><td>Alternate Snake implementation.</td><td>KEY3 quits</td></tr>
  <tr><td>game_tetris.py</td><td>Tetris on LCD.</td><td>Rotate/move/drop, KEY3 quits</td></tr>
  <tr><td>game_2048.py</td><td>2048 puzzle game on LCD.</td><td>Joystick controls</td></tr>
  <tr><td>example_show_buttons.py</td><td>Shows joystick/buttons on LCD.</td><td>Best template for new payloads</td></tr>
  <tr><td>autoNmapScan.py</td><td>On-demand or periodic Nmap scans.</td><td>Saves to <code>loot/Nmap/</code></td></tr>
  <tr><td>auto_update.py</td><td>Backup + update RaspyJack, restart service.</td><td>Internet required</td></tr>
  <tr><td>badusb_detector.py</td><td>Alerts on suspicious USB keyboard/storage.</td><td>Needs pyudev/evdev</td></tr>
  <tr><td>bt_keyboard_picker.py</td><td>Scan/pair/connect Bluetooth keyboard.</td><td>Bluetooth stack required</td></tr>
  <tr><td>deauth.py</td><td>WiFi deauth multi-target tool.</td><td>Monitor-mode dongle</td></tr>
  <tr><td>exfiltrate_discord.py</td><td>Zip loot + Responder logs to Discord.</td><td>Edit webhook URL</td></tr>
  <tr><td>fast_wifi_connect.py</td><td>Auto-connect to strongest saved WiFi.</td><td>Uses profiles</td></tr>
  <tr><td>fast_wifi_switcher.py</td><td>Quick wlan0/wlan1 switching UI.</td><td>WiFi system required</td></tr>
  <tr><td>honeypot.py</td><td>Simple honeypot mode.</td><td>Lab use only</td></tr>
  <tr><td>interface_status.py</td><td>Live eth0/eth1 status.</td><td>LCD split view</td></tr>
  <tr><td>keyboard_tester.py</td><td>Shows USB keyboard key presses.</td><td>Requires <code>python3-evdev</code></td></tr>
  <tr><td>rogue_dhcp_wpad.py</td><td>Rogue DHCP with WPAD option.</td><td>Lab use only</td></tr>
  <tr><td>shell.py</td><td>Micro shell on LCD with USB keyboard.</td><td>Requires <code>python3-evdev</code></td></tr>
  <tr><td>silent_bridge.py</td><td>Stealth L2 bridge + capture + counters.</td><td>2 active interfaces</td></tr>
  <tr><td>smb_probe.py</td><td>Scan subnet for SMB (445).</td><td>Saves to <code>loot/SMB/</code></td></tr>
  <tr><td>wardriving.py</td><td>WiFi discovery with optional GPS logging.</td><td>scapy + gpsd optional</td></tr>
  <tr><td>wifi_manager_payload.py</td><td>Launch full WiFi LCD manager.</td><td>WiFi system required</td></tr>
</table>

---

## 📌 Payload Details (Usage + When + How)

### Breakout.py
<ul>
  <li><strong>Usage:</strong> Launch from Payload menu. Joystick moves paddle, KEY1 starts/resets, KEY3 exits.</li>
  <li><strong>When to use:</strong> Test LCD graphics, joystick, and refresh rate.</li>
  <li><strong>How it works:</strong> Renders frames with PIL on a 128x128 canvas in a loop.</li>
</ul>

### game_Breakout.py
<ul>
  <li><strong>Usage:</strong> Same controls as Breakout.py.</li>
  <li><strong>When to use:</strong> Alternate Breakout variant or fallback.</li>
  <li><strong>How it works:</strong> Independent Breakout implementation using LCD + GPIO.</li>
</ul>

### snake.py
<ul>
  <li><strong>Usage:</strong> Joystick moves the snake, KEY3 exits.</li>
  <li><strong>When to use:</strong> Quick input/graphics test.</li>
  <li><strong>How it works:</strong> Grid-based game loop, draws blocks with PIL.</li>
</ul>

### game_snake.py
<ul>
  <li><strong>Usage:</strong> Same as snake.py.</li>
  <li><strong>When to use:</strong> Alternate Snake version.</li>
  <li><strong>How it works:</strong> Separate Snake implementation using LCD + GPIO.</li>
</ul>

### game_tetris.py
<ul>
  <li><strong>Usage:</strong> LEFT/RIGHT move, UP rotate, DOWN soft drop, KEY1 hard drop, KEY3 exit.</li>
  <li><strong>When to use:</strong> Demo of more complex LCD rendering.</li>
  <li><strong>How it works:</strong> Tetris engine draws the board and pieces each tick.</li>
</ul>

### game_2048.py
<ul>
  <li><strong>Usage:</strong> Joystick controls moves, KEY3 exits.</li>
  <li><strong>When to use:</strong> Low-speed UI test and puzzle gameplay.</li>
  <li><strong>How it works:</strong> 4x4 grid state rendered with PIL.</li>
</ul>

### example_show_buttons.py
<ul>
  <li><strong>Usage:</strong> Press buttons and see labels on screen.</li>
  <li><strong>When to use:</strong> Template for creating new payloads.</li>
  <li><strong>How it works:</strong> Reads GPIO states and prints text to LCD.</li>
</ul>

### autoNmapScan.py
<ul>
  <li><strong>Usage:</strong> KEY1 runs a scan now, KEY2 toggles periodic scans, KEY3 exits.</li>
  <li><strong>When to use:</strong> Automated recon in a lab network.</li>
  <li><strong>How it works:</strong> Spawns `nmap` on a timer and saves outputs to `loot/Nmap/`.</li>
</ul>

### auto_update.py
<ul>
  <li><strong>Usage:</strong> KEY1 to update, KEY3 to exit.</li>
  <li><strong>When to use:</strong> Update RaspyJack from GitHub on-device.</li>
  <li><strong>How it works:</strong> Creates a backup archive, runs git pull, restarts systemd service.</li>
</ul>

### badusb_detector.py
<ul>
  <li><strong>Usage:</strong> Launch and leave running; KEY3 exits.</li>
  <li><strong>When to use:</strong> Detect suspicious USB HID/Storage insertion.</li>
  <li><strong>How it works:</strong> Uses pyudev + evdev to watch USB devices and key events.</li>
</ul>

### bt_keyboard_picker.py
<ul>
  <li><strong>Usage:</strong> Scan and select a keyboard from the LCD UI.</li>
  <li><strong>When to use:</strong> Pair a Bluetooth keyboard without the terminal.</li>
  <li><strong>How it works:</strong> Calls Bluetooth tools (bluetoothctl) and shows status on LCD.</li>
</ul>

### deauth.py
<ul>
  <li><strong>Usage:</strong> Scan networks, select targets, start/stop deauth. KEY3 exits.</li>
  <li><strong>When to use:</strong> WiFi testing with a monitor-mode dongle.</li>
  <li><strong>How it works:</strong> Enables monitor mode, uses airodump-ng + aireplay-ng.</li>
</ul>

### exfiltrate_discord.py
<ul>
  <li><strong>Usage:</strong> Edit webhook URL, then run the payload.</li>
  <li><strong>When to use:</strong> Export loot/logs quickly to Discord.</li>
  <li><strong>How it works:</strong> Zips `loot/` + `Responder/logs/` and posts via requests.</li>
</ul>

### fast_wifi_connect.py
<ul>
  <li><strong>Usage:</strong> Launch and it auto-connects to the best saved profile.</li>
  <li><strong>When to use:</strong> Quick connection without scanning menu.</li>
  <li><strong>How it works:</strong> Loads profiles from `wifi/profiles/` and connects to strongest SSID.</li>
</ul>

### fast_wifi_switcher.py
<ul>
  <li><strong>Usage:</strong> LCD menu to toggle wlan0/wlan1 quickly.</li>
  <li><strong>When to use:</strong> Switch between internal and USB WiFi dongles.</li>
  <li><strong>How it works:</strong> Uses RaspyJack WiFi integration to set active interface.</li>
</ul>

### honeypot.py
<ul>
  <li><strong>Usage:</strong> Launch and leave running; KEY3 exits.</li>
  <li><strong>When to use:</strong> Lab honeypot testing on a controlled network.</li>
  <li><strong>How it works:</strong> Async servers simulate common services (HTTP/SSH/Telnet/FTP/SMTP).</li>
</ul>

### interface_status.py
<ul>
  <li><strong>Usage:</strong> Live view of eth0/eth1 stats; KEY3 exits.</li>
  <li><strong>When to use:</strong> Quick sanity check of link and traffic.</li>
  <li><strong>How it works:</strong> Reads `/sys/class/net` for operstate and RX/TX bytes.</li>
</ul>

### keyboard_tester.py
<ul>
  <li><strong>Usage:</strong> Press keys on a USB keyboard, KEY3 exits.</li>
  <li><strong>When to use:</strong> Verify USB HID input on the Pi.</li>
  <li><strong>How it works:</strong> Uses evdev to read key events and displays them on LCD.</li>
</ul>

### rogue_dhcp_wpad.py
<ul>
  <li><strong>Usage:</strong> Select interface, start rogue DHCP, KEY3 stops.</li>
  <li><strong>When to use:</strong> Lab testing of WPAD (option 252).</li>
  <li><strong>How it works:</strong> Generates a dnsmasq config and runs dnsmasq in foreground.</li>
</ul>

### shell.py
<ul>
  <li><strong>Usage:</strong> USB keyboard required; KEY1/KEY2 zoom, KEY3 exits.</li>
  <li><strong>When to use:</strong> Mini terminal on the LCD without SSH.</li>
  <li><strong>How it works:</strong> Runs /bin/bash in a PTY and renders output to LCD.</li>
</ul>

### silent_bridge.py
<ul>
  <li><strong>Usage:</strong> Requires 2 active interfaces; KEY3 stops.</li>
  <li><strong>When to use:</strong> Transparent MITM capture without IP on the bridge.</li>
  <li><strong>How it works:</strong> Creates `br0`, attaches interfaces, runs tcpdump + tshark stats.</li>
</ul>

### smb_probe.py
<ul>
  <li><strong>Usage:</strong> Run and wait for scan completion; KEY3 exits.</li>
  <li><strong>When to use:</strong> Identify hosts with SMB (TCP 445).</li>
  <li><strong>How it works:</strong> Uses `nmap -p 445 --open` and parses output.</li>
</ul>

### wardriving.py
<ul>
  <li><strong>Usage:</strong> Start scan; optional GPS for coordinates; KEY3 exits.</li>
  <li><strong>When to use:</strong> Passive WiFi discovery and mapping.</li>
  <li><strong>How it works:</strong> Sniffs WiFi beacons with scapy, logs to DB/CSV/JSON/KML.</li>
</ul>

### wifi_manager_payload.py
<ul>
  <li><strong>Usage:</strong> Launches the full WiFi manager UI.</li>
  <li><strong>When to use:</strong> Scan, connect, or manage saved networks.</li>
  <li><strong>How it works:</strong> Starts `wifi_lcd_interface.py` from the WiFi system.</li>
</ul>

---

## 📦 Dependencies (Common)
Some payloads require extra packages or hardware:
<ul>
  <li><code>python3-evdev</code> for keyboard input</li>
  <li><code>python3-scapy</code> for wardriving</li>
  <li><code>gpsd</code> + <code>gpsd-py3</code> for GPS logging</li>
  <li>USB WiFi dongle for deauth/wardriving</li>
</ul>

---

## ❓ Payload FAQ
<ul>
  <li><strong>Q: My payload doesn’t appear in the menu.</strong><br/>A: It must be a <code>.py</code> file inside <code>payloads/</code>. Restart the UI after adding it.</li>
  <li><strong>Q: How do I exit a payload safely?</strong><br/>A: Handle KEY3 and SIGTERM like the example payloads.</li>
  <li><strong>Q: Can I add non-Python payloads?</strong><br/>A: The menu executes Python scripts; use Python wrappers to launch other tools.</li>
  <li><strong>Q: “No module named LCD_1in44 / RPi.GPIO”.</strong><br/>A: You are not on a Pi or the dependencies are missing. Install with the installer.</li>
  <li><strong>Q: My payload freezes the UI.</strong><br/>A: Ensure you handle KEY3/SIGTERM and avoid infinite loops without input checks.</li>
  <li><strong>Q: How do I add a dependency?</strong><br/>A: Install it via apt/pip and document it at the top of your payload.</li>
</ul>
