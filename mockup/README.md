[![Live Mockup](https://img.shields.io/badge/mockup-live-brightgreen)](https://rushing-to-freedom.github.io/autonomi-pointer-escrow/mockup/)

# UI Mockup

Static HTML/CSS/JS mockup of the Autonomi Escrow wallet interface.

## What it shows

- **Wallet** — ANT balances in Arbitrum and Autonomi, quick actions, active deals
- **Offers** — incoming ("For you") and outgoing ("Your offers") offers, offer details, create offer form
- **Deals** — full deal list, deal details with pointer chain, buyer verifications, deal progress

## How to open

Just open `index.html` in any modern browser — no build step, no dependencies.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

Or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Status

🟢 **Design preview** — all data is hardcoded, all actions are simulated with `setTimeout`. This is not connected to any real contract or network.

## Notes

- All amounts are in **ANT** (Autonomi token)
- All addresses are placeholder (`0xYou...beef`, `ptr:9f4c...a12b`)
- Tooltips (`?` icons) explain each field — hover to see them
```
