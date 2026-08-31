<div align="center">

# 🛠 Installation

</div>

---

## 🧱 Part 1: Setup OS (Raspberry Pi Imager)
<em>These steps are copied from the original README, with the same images.</em>

<div align="center">

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto1.png" width="400" />

Install Raspberry Pi Imager

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto2.png" width="400" />

Select Raspberry Pi Zero 2 W

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto3.png" width="400" />

Go in Raspberry Pi OS (other)

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto4.png" width="400" />

Select Raspberry Pi OS Lite (32-bit)

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto5.png" width="400" />

Select your SD card

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto6.png" width="400" />

Change settings to configure user and enable SSH

---

<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto7.png" width="400" /><br/>
<img src="https://github.com/7h30th3r0n3/Raspyjack/blob/main/github-img/img-tuto/tuto8.png" width="400" />

Set username and password and enable SSH

</div>

You can now connect via SSH:
```bash
ssh raspyjack@<IP>
```

---

## 🛠 Part 2: Install RaspyJack
Run as root (RaspyJack expects `/root/Raspyjack`).

```bash
sudo apt install git
sudo su
cd /root
git clone https://github.com/7h30th3r0n3/raspyjack.git
mv raspyjack Raspyjack
cd Raspyjack
chmod +x install_raspyjack.sh
sudo ./install_raspyjack.sh
sudo reboot
```

The installer will ask which LCD screen you have:
- **1) ST7735_128** — Waveshare 1.44" 128x128 (original)
- **2) ST7789_240** — Waveshare 1.3" 240x240

You can change the screen type later from the LCD menu: **Payload → Utilities → display_selector**

Note: depending on how the repo is downloaded, the folder name can differ. Make sure the directory is `/root/Raspyjack`.

---

## 🔄 Update
⚠️ Back up your loot before updating.

```bash
sudo su
cd /root
rm -rf Raspyjack
git clone https://github.com/7h30th3r0n3/raspyjack.git
mv raspyjack Raspyjack
sudo reboot
```

---

## 📡 Part 3: WiFi Attack Setup (Optional)
**WiFi attacks require a USB WiFi dongle (monitor mode).**

1. Plug in USB WiFi dongle (see hardware requirements).
2. Run **WiFi Manager** from the RaspyJack menu.
3. Configure WiFi profiles for auto-connect.
4. Test interface switching between wlan0/wlan1.
5. Run deauth attacks on target networks.

Quick test:
```bash
cd /root/Raspyjack/payloads
python3 fast_wifi_switcher.py
```
