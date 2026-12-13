> **Crypto Tracker 2.0.18 and later: GPL-3.0-or-later.** Releases up to 2.0.17 stay under their original (proprietary) terms. The `LICENSE`, `LEGAL.md` and `THIRD_PARTY_NOTICES.md` files are attached to each release.

<!-- lang:fr -->
# Mentions légales — Crypto Tracker

**Copyright © 2026 Mr-Aurevo-X.**

Crypto Tracker est un **logiciel libre** sous licence **GPL-3.0-or-later** (GNU General Public License v3 ou ultérieure) : vous pouvez l’utiliser, l’étudier, le modifier et le redistribuer selon les conditions de cette licence (texte officiel : fichier `LICENSE` ; résumé non officiel : `LICENSE.fr.md`). Les versions publiées jusqu’à la 2.0.17 incluse restent sous leur licence d’origine (propriétaire). Les noms « Mr-Aurevo-X », « Crypto Tracker » et l’icône : `TRADEMARK.md`. Composants tiers : `THIRD_PARTY_NOTICES.md`.

## Conditions d’utilisation (CGU)

1. Crypto Tracker est une application **locale** de suivi de portefeuille crypto (FIFO, watchlist, alertes).
2. Le logiciel est fourni « en l’état », **sans garantie** (disponibilité des prix, exactitude, absence de bugs), dans la mesure permise par la loi (articles 15 et 16 de la GPL).
3. **Ce n’est pas un conseil en investissement, fiscal ou juridique.** Les PnL (FIFO) sont indicatifs. Vous êtes seul responsable de vos opérations et déclarations.
4. Les cours viennent de services tiers (CoinGecko, Binance) : leurs conditions s’appliquent. Mr-Aurevo-X n’est pas affilié.
5. Si vous activez le chiffrement et perdez le mot de passe, le portefeuille est irrécupérable. Gardez vos propres sauvegardes.
6. Texte complet : `TERMS.md`. Droit belge, sous réserve des règles impératives de protection des consommateurs de votre pays.

## Vie privée (RGPD)

Mr-Aurevo-X **ne collecte aucune donnée personnelle**. Pas de compte, pas de télémétrie, pas de publicité, pas de revente, aucun serveur de l’éditeur.

- Stockage local uniquement : `~/.local/share/crypto-tracker/` (portefeuille, sauvegarde `.bak`, version chiffrée `.enc`, cache, logos, logs, mises à jour).
- Pas de traitement par l’éditeur : suppression = désinstaller et effacer ce dossier.
- **Réseau** (HTTPS uniquement, liste fermée d’hôtes) :
  - Prix : `api.coingecko.com` et `api.binance.com`. Sont envoyés les identifiants des cryptos suivies (pas les quantités ni les montants), la devise, les dates des transactions sans prix, et le texte de recherche. Ces opérateurs voient l’IP selon **leur** politique.
  - Logos des cryptos détenues / suivies : CDN CoinGecko (`assets.coingecko.com`, `coin-images.coingecko.com`), mis en cache localement.
  - Mises à jour (**désactivées par défaut**, à activer dans Paramètres ou bouton « Vérifier ») : HTTPS vers GitHub (`api.github.com`, dépôt public `linux-flatpak-releases` ; téléchargement via `github.com` et son CDN `*.githubusercontent.com`). GitHub peut voir l’IP et le User-Agent.
- Pas de cookies. Détail complet : `PRIVACY.md`.

Sécurité : `SECURITY.md`. Contact : Mr-Aurevo-X (canal public GitHub `linux-flatpak-releases`).

<!-- lang:en -->
# Legal notice — Crypto Tracker

**Copyright © 2026 Mr-Aurevo-X.**

Crypto Tracker is **free software** under **GPL-3.0-or-later** (GNU General Public License v3 or later): you may use, study, change and redistribute it under the conditions of that license (file `LICENSE`). Releases up to and including 2.0.17 remain under their original proprietary license. The names “Mr-Aurevo-X”, “Crypto Tracker” and the icon: `TRADEMARK.md`. Third-party components: `THIRD_PARTY_NOTICES.md`.

## Terms of use

1. Crypto Tracker is a **local** crypto portfolio app (FIFO, watchlist, alerts).
2. The software is provided “as is”, **without warranty** (price availability, accuracy, or fitness), to the extent permitted by law (sections 15 and 16 of the GPL).
3. **This is not investment, tax or legal advice.** Profit and loss figures (FIFO) are indicative. You are solely responsible for your trades and returns.
4. Market data comes from third parties (CoinGecko, Binance); their terms apply. Mr-Aurevo-X is not affiliated.
5. If you turn on encryption and lose the password, the portfolio cannot be recovered. Keep your own backups.
6. Full text: `TERMS.md`. Belgian law, subject to the mandatory consumer protection rules of your country.

## Privacy (GDPR)

Mr-Aurevo-X **collects no personal data**. No account, no telemetry, no ads, no resale, no publisher server.

- Local storage only: `~/.local/share/crypto-tracker/` (portfolio, `.bak` backup, encrypted `.enc`, cache, logos, logs, updates).
- No processing by the publisher: uninstall and delete that folder.
- **Network** (HTTPS only, closed list of hosts):
  - Prices: `api.coingecko.com` and `api.binance.com`. Sent: the IDs of the coins you follow (not quantities or amounts), the currency, the dates of transactions without a price, and search text. Those operators may see your IP under **their** policy.
  - Logos of held / watched coins: the CoinGecko CDN (`assets.coingecko.com`, `coin-images.coingecko.com`), cached locally.
  - Updates (**off by default**; enable in Settings or use “Check for updates”): HTTPS to GitHub (`api.github.com`, public `linux-flatpak-releases`; download via `github.com` and its CDN `*.githubusercontent.com`). GitHub may see IP and User-Agent.
- No cookies. Full details: `PRIVACY.md`.

Security: `SECURITY.md`. Contact: Mr-Aurevo-X (public GitHub channel `linux-flatpak-releases`).
