# NFC / EMV

The Cap CC1101+NFC HAT includes an ST25R3916 NFC frontend for 13.56 MHz contactless communication. The `cap_flipper_nfc` payload provides Flipper Zero-style NFC functionality.

## NFC Menu

| Mode | Description |
|------|-------------|
| **Read** | Detect and read any ISO14443A tag (MIFARE Classic, Ultralight, NTAG, DESFire) |
| **Saved** | Browse and manage saved NFC captures (Flipper .nfc format) |
| **Emulate** | Emulate a saved card's UID on the NFC field |
| **EMV** | Read contactless payment cards (Visa, Mastercard, CB, Amex, JCB) |
| **Write** | Write data to MIFARE Classic / Ultralight tags |
| **NDEF** | Read and write NDEF records (URL, Text, WiFi) |

## Supported Card Types

### MIFARE Classic (1K/4K)
- Read all sectors with default keys + custom key dictionary
- Write individual blocks
- Clone card to another blank
- Crypto1 authentication (3-pass with PRNG SWAPENDIAN)

### MIFARE Ultralight / NTAG
- Read all pages + GET_VERSION + signature + counters
- Write pages
- NDEF decode (URL, Text records displayed on read)
- NDEF write (URL, Text, WiFi credentials)

### EMV Contactless

Supported payment networks (46 known AIDs):
- Visa, Visa Electron, Visa V Pay
- Mastercard, Maestro
- CB (Cartes Bancaires) — French bank cards
- American Express
- JCB, Discover, UnionPay, Dankort

**EMV data extracted:**
- PAN (card number), expiry date, cardholder name
- AID and application label
- Country code, currency (ISO 3166/4217 resolved to names)
- AIP capabilities (SDA, DDA, CVM, TRM, CDA)
- PIN try counter, Application Transaction Counter
- Transaction logs (amount, date, currency)

**Multi-AID scan:** PPSE returns all applications on the card. If PPSE fails (some CB cards), falls back to direct AID probing (Visa → MC → CB → Amex → JCB → Discover).

### Card Emulation
- UID-only emulation (ISO14443A target mode)
- ST25R3916 target mode with anti-collision

## File Format

Captures are saved in Flipper Zero `.nfc` format for cross-compatibility:
```
Filetype: Flipper NFC device
Version: 4
Device type: MIFARE Classic
UID: AA BB CC DD
ATQA: 00 04
SAK: 08
Block 0: AA BB CC DD ...
```

## Files

- `payloads/nfc_rfid/cap_flipper_nfc.py` — Main NFC payload
- `payloads/_st25r_driver.py` — ST25R3916 SPI driver
- `payloads/_emv_reader.py` — EMV reader (PPSE, GPO, records, logs)
- `payloads/_iso14443_4.py` — ISO14443-4 transport (RATS/ATS, I-blocks)
- `payloads/_crypto1.py` — MIFARE Crypto1 implementation
- `payloads/_nfc_emulator.py` — NFC target mode emulation
- Captures saved in `loot/NFC/` as `.nfc` files
