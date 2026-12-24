# UPI QR Generator

Generate a scannable UPI payment QR from your own UPI ID, with optional amount and note, plus a downloadable 1080x1350 counter poster PNG.

**Live demo:** https://ezsites-upi-qr-generator.vercel.app

## Features

- UPI ID format validation with friendly Hinglish errors
- Standard `upi://pay` link (pa/pn/am/cu/tn) + copy-to-clipboard
- Live poster preview and downloadable poster PNG (canvas-rendered)
- 100% client-side: the UPI ID is never sent to or stored on any server
- No prefilled UPI ID — placeholder text only

## Tech stack

- Single self-contained `index.html` — vanilla HTML, CSS and JavaScript
- Google Fonts (Archivo / Inter / Fraunces as applicable)
- No backend, no build step, no API keys; everything runs client-side

## How to run

Open `index.html` in any modern browser. That's it — no install, no server needed.

## Author

Built by **Pushkar Mishra · Ezsites** — freelance web developer from Patna, building websites and tools for local businesses.
Portfolio: https://pushkar-portfolio-six.vercel.app
