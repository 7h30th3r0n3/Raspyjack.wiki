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

## How to Create Your Own
<ul>
  <li>Start from <code>payloads/example_show_buttons.py</code>.</li>
  <li>Handle KEY3 to exit cleanly back to the UI.</li>
  <li>Use LCD_1in44 + PIL to draw your UI.</li>
  <li>Keep your script self-contained.</li>
</ul>

---

## Built-in Payloads (Detailed)

### Breakout.py
Classic Breakout arcade game for the LCD HAT. Joystick controls paddle, KEY1 starts/resets, KEY3 exits.

### game_Breakout.py
Alternate Breakout implementation with the same LCD controls.

### snake.py
Snake game using the joystick for movement and KEY3 to quit.

### game_snake.py
Alternate Snake implementation.

### game_tetris.py
Tetris on the LCD. LEFT/RIGHT move, UP rotate, DOWN soft drop, KEY1 hard drop, KEY3 exit.

### game_2048.py
2048 puzzle game on the LCD with joystick controls.

### example_show_buttons.py
Shows joystick and button presses on the LCD. This is the **best template** to start new payloads.

### autoNmapScan.py
On-demand or periodic Nmap scans from the LCD (KEY1 to run now, KEY2 to toggle periodic). Saves to `loot/Nmap/`.

### auto_update.py
Backs up `/root/Raspyjack`, pulls latest GitHub changes, restarts the service. LCD shows progress. KEY1 to run, KEY3 to exit.

### badusb_detector.py
Monitors USB insertions. Raises a red alert if a keyboard starts sending keystrokes quickly or if removable storage mounts.

### bt_keyboard_picker.py
Scans, pairs, trusts, and connects a Bluetooth keyboard using the LCD UI (no terminal needed).

### deauth.py
WiFi deauth attack tool with multi-target selection. Requires monitor mode on a USB WiFi dongle.

### exfiltrate_discord.py
Zips everything in `loot/` plus `Responder/logs/` and uploads to a Discord webhook.

### fast_wifi_connect.py
Auto-connects to the strongest **saved** WiFi profile in range. Suggests WiFi Manager if none found.

### fast_wifi_switcher.py
Fast LCD UI for switching between wlan0 and wlan1.

### honeypot.py
Simple honeypot mode with LCD status output (lab use only).

### interface_status.py
Split-screen live status for eth0 and eth1 (operstate, IP, RX/TX bytes).

### keyboard_tester.py
Shows keys pressed on a USB keyboard. Requires `python3-evdev`.

### rogue_dhcp_wpad.py
Rogue DHCP server with WPAD option 252. Displays status on LCD. Lab use only.

### shell.py
Micro shell on the LCD driven by a USB keyboard (PTY + bash). KEY1/KEY2 zoom, KEY3 exit.

### silent_bridge.py
Creates a stealth L2 bridge between two active interfaces, captures traffic with tcpdump, and shows live protocol counts.

### smb_probe.py
Scans local subnet for SMB (TCP 445) and saves results to `loot/SMB/`.

### wardriving.py
Passive WiFi discovery with optional GPS logging and exports (JSON/CSV/KML). Uses scapy and gpsd when available.

### wifi_manager_payload.py
Launches the full WiFi LCD management interface.

---

## Dependencies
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
