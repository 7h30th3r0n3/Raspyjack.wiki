<div align="center">

# Payloads

</div>

---

## What Are Payloads?
Payloads are **standalone Python scripts** stored in `payloads/`. RaspyJack scans this folder at runtime and builds the **Payload** menu automatically.

**Anyone can add a payload**:
1. Create a new `.py` file in `payloads/`.
2. Use the LCD + buttons like the examples (see `example_show_buttons.py`).
3. It will appear automatically in the Payload menu.

---

## How to Create Your Own (Step by Step)
<ol>
  <li>Copy <code>payloads/example_show_buttons.py</code> and rename it.</li>
  <li>Keep the <code>KEY3</code> exit behavior (clean return to RaspyJack).</li>
  <li>Draw on the LCD with <code>LCD_1in44</code> + PIL (Image/ImageDraw).</li>
  <li>Test manually: <code>python3 payloads/your_payload.py</code>.</li>
  <li>Restart RaspyJack to refresh the Payload menu.</li>
</ol>

---

## Minimal Template (Copy/Paste)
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

## Built-in Payloads (Detailed)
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

## Dependencies (Common)
Some payloads require extra packages or hardware:
<ul>
  <li><code>python3-evdev</code> for keyboard input</li>
  <li><code>python3-scapy</code> for wardriving</li>
  <li><code>gpsd</code> + <code>gpsd-py3</code> for GPS logging</li>
  <li>USB WiFi dongle for deauth/wardriving</li>
</ul>

---

## Payload FAQ
<strong>Q: My payload doesn’t appear in the menu.</strong><br/>
A: It must be a `.py` file inside `payloads/`. Restart the UI after adding it.

<strong>Q: How do I exit a payload safely?</strong><br/>
A: Handle KEY3 and SIGTERM like the example payloads.

<strong>Q: Can I add non-Python payloads?</strong><br/>
A: The menu executes Python scripts; use Python wrappers to launch other tools.

<br/><br/>
<strong>Q: “No module named LCD_1in44 / RPi.GPIO”.</strong><br/>
A: You are not on a Pi or the dependencies are missing. Install with the installer.

<br/><br/>
<strong>Q: My payload freezes the UI.</strong><br/>
A: Ensure you handle KEY3/SIGTERM and avoid infinite loops without input checks.

<br/><br/>
<strong>Q: How do I add a dependency?</strong><br/>
A: Install it via apt/pip and document it at the top of your payload.
