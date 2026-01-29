<div align="center">

# Discord Webhook

</div>

---

## Overview
RaspyJack can post Nmap scan results to Discord as a file attachment.

---

## Setup
<ol>
  <li>Create a Discord webhook in your server.</li>
  <li>Paste the URL into <code>/root/Raspyjack/discord_webhook.txt</code>.</li>
  <li>Restart RaspyJack.</li>
</ol>

---

## What You Receive
<ul>
  <li>Scan type and target network</li>
  <li>Interface used</li>
  <li>Timestamp</li>
  <li>Full scan output as a text attachment</li>
</ul>



You need to delete all the content of the file or it not gonna work.
---

## FAQ
<strong>Q: I don’t receive messages.</strong><br/>
A: Check the webhook URL is correct and that the Pi has internet access.

<strong>Q: Are scans still saved locally?</strong><br/>
A: Yes, scans are always saved in <code>loot/Nmap/</code>.

<br/><br/>
<strong>Q: “Webhook failed: 404/401”.</strong><br/>
A: The URL is invalid or revoked. Generate a new webhook and update the file.

<br/><br/>
<strong>Q: I get timeouts.</strong><br/>
A: Check DNS/internet connectivity on the Pi and firewall rules.
