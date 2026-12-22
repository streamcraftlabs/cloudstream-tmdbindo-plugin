# TMDBIndo CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![Shortcode](https://img.shields.io/badge/Shortcode-tmdbindo-10B981?style=for-the-badge)
![Subtitles](https://img.shields.io/badge/Subtitles-Indonesian-10B981?style=for-the-badge)
![Quality](https://img.shields.io/badge/Quality-Up%20to%204K-8B5CF6?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-tmdbindo-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin/stargazers)

Unified **TMDB** extension (**TMDBIndo**) for **CloudStream** providing Movies, TV Series, Asian Dramas, and Anime with Indonesian subtitles from 5 concurrent sources (**IDLIX**, **LK21**, **BlurayUFR**, **Rebahin**, and **Otakudesu**).

> **Other CloudStream Repositories:** **[TMDBStream](https://github.com/streamcraftlabs/cloudstream-plugin)** (`tmdbhub` — Global, Asian & Anime Original-Voice up to 4K) · **[TMDBKids](https://github.com/streamcraftlabs/cloudstream-kids-plugin)** (`tmdbkids` — Family & Kids `G/PG/PG-13`) · **[IndoSub CloudStream](https://github.com/streamcraftlabs/indosub-cloudstream-plugin)** (`subindocs` — Standalone Indonesian subtitle extensions)

---

## Support This Project

If you find **TMDBIndo** useful, please consider giving this repository a **⭐ Star** on GitHub so more users can discover it!

You can also support ongoing development and maintenance via Crypto (**BTC / USDT**):

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |
| **Solana** | `USDT` | `HfRDYtX3VFFBDc2pp4YPX3Pfpd1HeCyisJ2nLe4J6S4P` | <img src="assets/usdt-solana-qr.png" alt="USDT Solana QR Code" width="140"> |

---

## Installation in CloudStream

**Option 1 — 1-Click Install (Android phones & tablets):**

[![Install in CloudStream](https://img.shields.io/badge/1--Click%20Install-CloudStream-2563EB?style=for-the-badge)](https://streamcraftlabs.github.io/cloudstream-tmdbindo-plugin/)

**Option 2 — Manual Install (Android TV & Mobile):**

1. Open the **CloudStream** app on your Android phone, tablet, or Android TV.
2. Go to **Settings** → **Extensions** → **Add repository**.
3. Enter the **Shortcode**:

```text
tmdbindo
```

*(Or paste the full repository URL directly:)*

```text
https://raw.githubusercontent.com/streamcraftlabs/cloudstream-tmdbindo-plugin/builds/repo.json
```

4. Open the **TMDBIndo CloudStream** repository and install **TMDBIndo**.
5. Updates are built and published automatically via CI whenever a new version is released.

---

## Included Sources

All matching sources run concurrently inside **TMDBIndo** with automatic title, year, and season/episode matching against TMDB (`en-US` catalog).

| Source | Media Types | Subtitles |
|---|---|---|
| **IDLIX** | Movies, TV Series, Anime | Softsub (Multi-language / ID) |
| **LK21** | Movies, TV Series | Hardsub (Indonesian) |
| **BlurayUFR** | Movies, TV Series | Softsub / Hardsub (ID) |
| **Rebahin** | Movies, TV Series | Softsub / Hardsub (ID) |
| **Otakudesu** | Anime *(TMDB → AniList)* | Hardsub (Indonesian) |

---

## Key Features

- **Unified TMDB Catalog (`en-US`):** Uses the same 21 curated home categories (`Popular Movies`, `Popular Series`, `Top Movies`, `Top Series`, `Action`, `Comedy`, `Crime`, `Family`, `Horror`, `Music`, `Sci-Fi`, `Thriller`, `Animation`, `Korean Movies`, `Korean Series`, `Japanese Movies`, `Japanese Series`, `Chinese Movies`, `Chinese Series`, `Indonesian Movies`, `Anime`, plus `Search`).
- **Digital Releases Only Filter:** Enabled by default across Home and Search to prioritize released Movies and aired Series.
- **Smart TMDB Matching & Caching:** Scores title, year, and season/episode numbers with alternative-title support and lightweight AniList cour resolution for multi-season anime.
- **Native Softsub Pipeline:** Attaches normalized soft subtitles from active sources only in `[Source] Language` format (with `*` for the priority source) and reads CloudStream's **Settings → Subtitles** preferences automatically.
- **Smart Quality Filtering & Deduplication:** Keeps **2160p**, **1080p**, **720p**, **480p**, and **Auto** with zero duplicate sources or resolutions.
- **In-App IDLIX Token Refresh:** Automatically refreshes expiring IDLIX session tokens without interfering with streams from the other 4 sources.

---

## Optional Settings

In **CloudStream → Settings → Extensions → TMDBIndo CloudStream → TMDBIndo (Settings icon)**, you can optionally configure:
- **Digital Releases Only:** Toggle on/off across both Home and Search *(enabled by default; refresh Home after changing)*.
- **Auto-Select Subtitle Priority:** Prioritize subtitles from `Auto` *(match top active source)*, `IDLIX`, `BlurayUFR`, `Rebahin`, or `None`.
- **Custom Mirror URLs:** Override default domains for **IDLIX**, **LK21**, **BlurayUFR**, **Rebahin**, and **Otakudesu** if blocked by your ISP.
- **Optional IDLIX Account:** Enter username/email and password if required for playback verification.

---

## Troubleshooting & Community

- **Update Cache / SHA-256 Mismatch:** CloudStream caches extension manifests for ~15 minutes. If you see a `DigestException` right after a new release, wait ~15 minutes or go to Android **App Info → CloudStream → Force Stop → Clear Cache** and update again.
- **ISP Domain Blocks:** Set a working mirror domain inside the plugin's Settings dialog if a source is blocked by your network.
- **Bug Reports & Requests:** Encountered a broken title or stream error? Feel free to open an issue on the [Issues page](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin/issues).
