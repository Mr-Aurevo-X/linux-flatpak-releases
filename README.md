# linux-flatpak-releases

Public **Flatpak** releases of **Crypto Tracker**, a local crypto portfolio tracker for Linux by Mr-Aurevo-X.
This repository holds release files only; the app's source code lives in a private repository.

[![Latest release](https://img.shields.io/github/v/release/Mr-Aurevo-X/linux-flatpak-releases?filter=crypto-tracker-*&style=flat-square&label=&color=e53935)](https://github.com/Mr-Aurevo-X/linux-flatpak-releases/releases/latest)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue?style=flat-square)](LEGAL-Crypto-Tracker.md)
![Platform: Linux (Flatpak)](https://img.shields.io/badge/platform-Linux%20(Flatpak)-informational?style=flat-square)

![Crypto Tracker: the home tab](docs/crypto-tracker.webp)

| Transactions | Allocation | Charts |
| --- | --- | --- |
| ![Transactions tab](docs/crypto-tracker-transactions.webp) | ![Allocation tab](docs/crypto-tracker-allocation.webp) | ![Charts tab](docs/crypto-tracker-charts.webp) |

*The pictures are examples: the figures are made up.*

| App | Latest release | Package |
| --- | --- | --- |
| **Crypto Tracker** | [Release page](https://github.com/Mr-Aurevo-X/linux-flatpak-releases/releases/latest) | `org.mraurevox.CryptoTracker.flatpak` |

Releases are Flatpak only. The old binary and portable zips are no longer published.

## Install

You need [Flatpak and Flathub](https://flatpak.org/setup/). The app uses the `org.freedesktop.Platform//25.08` runtime, which Flatpak downloads from Flathub on first install.

```bash
curl -fL -o org.mraurevox.CryptoTracker.flatpak \
  https://github.com/Mr-Aurevo-X/linux-flatpak-releases/releases/latest/download/org.mraurevox.CryptoTracker.flatpak
sha256sum org.mraurevox.CryptoTracker.flatpak   # compare with the SHA-256 shown on the release page
flatpak install --user -y ./org.mraurevox.CryptoTracker.flatpak
flatpak run org.mraurevox.CryptoTracker
```

Then look for "Crypto Tracker" in your applications menu.

**Updating**: install the newer `.flatpak` the same way, or use **Settings → Check for updates** in the app. The check at startup is off by default.

**Uninstall**: `flatpak uninstall --user org.mraurevox.CryptoTracker`. Your portfolio stays in `~/.local/share/crypto-tracker/` until you delete it.

**Coming from an old binary or portable zip**: keep `~/.local/share/crypto-tracker/`, delete the old zip folder, then install the Flatpak above.

## Privacy

- No telemetry, no account, no analytics, no publisher server.
- Prices: HTTPS requests to `api.coingecko.com`, with `coins.llama.fi`, `api.binance.com`, `api.exchange.coinbase.com` and `api.kraken.com` as backups. Sent: the IDs of the coins you follow, the currency, the dates of transactions without a price, and search text. Never quantities or amounts. A CoinGecko "Demo" key, if you save one, goes to `api.coingecko.com` only.
- Coin logos: downloaded from the CoinGecko CDN, then kept on your computer.
- Updates: `api.github.com` and GitHub downloads, only when you check for updates or turn on the check at startup.
- Your data stays in `~/.local/share/crypto-tracker/`.

## License

Crypto Tracker **2.0.18 and later** is free software under **GPL-3.0-or-later**. See [LEGAL-Crypto-Tracker.md](LEGAL-Crypto-Tracker.md); the full `LICENSE`, `LEGAL.md` and `THIRD_PARTY_NOTICES.md` are attached to each release. Releases up to 2.0.17 stay under their original terms.

## Older releases

This repository also keeps older tags of apps that are no longer distributed here (`Gest_Linux_Pro-*`, `MrAurevoX-Kit-*`). Their legal texts are kept for reference in `LEGAL-Gest-Linux-Pro.md` and `LEGAL-UtilKit.md`.

© 2026 Mr-Aurevo-X.
