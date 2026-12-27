# TMDBIndo CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![Shortcode](https://img.shields.io/badge/Shortcode-tmdbindo-10B981?style=for-the-badge)
![Bahasa](https://img.shields.io/badge/Subtitle-Indonesia-EF4444?style=for-the-badge)
![Kualitas](https://img.shields.io/badge/Kualitas-Hingga%204K-8B5CF6?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-tmdbindo-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin/stargazers)
[![Lapor Bug & Request](https://img.shields.io/badge/Lapor%20Bug%20%26-Request-EC4899?style=for-the-badge)](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin/issues/new/choose)

Ekstensi **TMDB** terpadu (**TMDBIndo**) untuk **CloudStream** yang menyediakan film, serial TV, drama Asia, dan anime **Subtitle Indonesia** dari 5 sumber paralel (**BlurayUFR**, **IDLIX**, **LK21**, **PusatFilm21**, dan **Otakudesu**).

> **Repositori CloudStream Lainnya:** **[TMDBStream](https://github.com/streamcraftlabs/cloudstream-plugin)** (`tmdbhub` — Katalog Global, Asia & Anime hingga 4K Multi-Sub) · **[TMDBKids](https://github.com/streamcraftlabs/cloudstream-kids-plugin)** (`tmdbkids` — Katalog Keluarga & Anak `G/PG/PG-13`) · **[IndoSub CloudStream](https://github.com/streamcraftlabs/indosub-cloudstream-plugin)** (`subindocs` — Ekstensi mandiri Subtitle Indonesia)

---

## Dukung Proyek Ini

Jika **TMDBIndo** bermanfaat dan membantu Anda menonton dengan nyaman, mohon beri **⭐ Star** pada repository GitHub ini agar lebih mudah ditemukan pengguna lain.

### Kartu / E-Wallet / Google Pay / PayPal (Instan)

[![Dukung via SociaBuzz](https://img.shields.io/badge/Dukung-Kartu%20%2F%20E--Wallet%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/support)

Dukung secara instan melalui **E-Wallet / Kartu / Google Pay / Apple Pay / PayPal** *(tanpa perlu bikin akun)*: **[sociabuzz.com/craftlabdigital/support](https://sociabuzz.com/craftlabdigital/support)**

### Crypto (BTC / USDT)

| Jaringan | Aset | Alamat Wallet | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |

---

## Cara Install di CloudStream

**Cara 1 — 1-Click Install (untuk HP Android & Tablet):**

[![Install di CloudStream](https://img.shields.io/badge/1--Click%20Install-CloudStream-2563EB?style=for-the-badge)](https://streamcraftlabs.github.io/cloudstream-tmdbindo-plugin/)

**Cara 2 — Install Manual (Android TV & HP):**

1. Buka aplikasi **CloudStream** di Android (HP, Tablet, atau Android TV).
2. Masuk ke **Settings** → **Extensions** → **Add repository**.
3. Masukkan **Shortcode** berikut:

```text
tmdbindo
```

*(Atau tempel URL repository lengkap secara langsung:)*

```text
https://raw.githubusercontent.com/streamcraftlabs/cloudstream-tmdbindo-plugin/builds/repo.json
```

4. Buka repository **TMDBIndo CloudStream**, lalu install **TMDBIndo**.
5. Ekstensi akan mendapatkan pembaruan otomatis melalui CI setiap kali versi baru dirilis.

---

## Daftar Sumber

Seluruh sumber yang cocok dijalankan secara paralel di dalam **TMDBIndo** dengan pencocokan judul, tahun, serta season/episode otomatis terhadap katalog TMDB (`en-US`).

| Sumber | Kategori | Subtitle |
|---|---|---|
| **BlurayUFR** | Movie, TV Series | Indonesia |
| **IDLIX** | Movie, TV Series | Indonesia |
| **LK21** | Movie, TV Series | Indonesia |
| **PusatFilm21** | Movie, TV Series | Indonesia |
| **Otakudesu** | Anime *(TMDB → AniList)* | Indonesia |

---

## Fitur Utama

- **Katalog TMDB Terpadu (`en-US`):** Menyediakan 21 kategori beranda (`Popular Movies`, `Popular Series`, `Top Movies`, `Top Series`, `Action`, `Comedy`, `Crime`, `Family`, `Horror`, `Music`, `Sci-Fi`, `Thriller`, `Animation`, `Korean Movies`, `Korean Series`, `Japanese Movies`, `Japanese Series`, `Chinese Movies`, `Chinese Series`, `Indonesian Movies`, `Anime`, serta `Search`).
- **Filter Digital Releases Only:** Aktif secara default di Beranda dan Pencarian untuk memprioritaskan film yang sudah rilis digital/fisik dan serial yang sudah tayang.
- **Pencocokan TMDB & AniList Otomatis:** Menilai kecocokan judul, judul alternatif, tahun, dan season/episode serta mendukung pemetaan cour AniList untuk anime multi-season.
- **Pipeline Subtitle Bawaan:** Melampirkan subtitle bawaan yang sudah dinormalisasi hanya dari sumber aktif dalam format `[Source] Language` (`*` untuk sumber prioritas) dan otomatis membaca preferensi **Settings → Subtitles** CloudStream.
- **Filter Kualitas & Deduplikasi:** Menjaga resolusi **2160p**, **1080p**, **720p**, **480p**, dan **Auto** tanpa link atau resolusi ganda.
- **Cloud Sync Antar Perangkat (Enkripsi End-to-End):** Sinkronisasi bawaan terenkripsi **AES-256-GCM** khusus untuk sesama **TMDBIndo** (semua perangkat memakai **TMDBIndo**). Sinkronkan riwayat tontonan, posisi lanjut nonton, library, pengaturan **TMDBIndo**, pengaturan CloudStream, dan akun tersimpan antar HP, tablet, & Android TV memakai **Sync Key** singkat (`XXXX-XXXX-XXXX`), **QR Code**, atau **kode pairing TV 8 digit** (tanpa perlu buat akun). Pengaturan UI & layout perangkat selalu disimpan lokal agar tampilan HP dan TV tidak bentrok.

---

## Pengaturan Opsional

Di **CloudStream → Settings → Extensions → TMDBIndo CloudStream → TMDBIndo (ikon Settings)**, Anda dapat mengatur:
- **Cloud Sync:** Buat **Sync Key** singkat (`XXXX-XXXX-XXXX`), masukkan key yang sudah ada, atau hubungkan Android TV dengan scan **QR Code** / kode 8 digit. Atur toggle kategori secara terpisah (*Riwayat & Library*, *Pengaturan TMDBIndo*, dan *Pengaturan CloudStream & Login*).
- **Digital Releases Only:** Aktif/nonaktifkan filter rilis digital di Beranda & Pencarian *(aktif secara default; muat ulang beranda setelah mengubah)*.
- **Auto-Select Subtitle Priority:** Prioritaskan subtitle dengan mode `Auto` *(mengikuti sumber video teratas)*, sumber pilihan, atau `None`.
- **Custom Mirror URL:** Ubah domain default untuk **BlurayUFR**, **IDLIX**, **LK21**, **PusatFilm21**, dan **Otakudesu** apabila terblokir operator.

---

## Tips & Troubleshooting

- **Gagal Update (`DigestException` / SHA-256 mismatch):** CloudStream menyimpan cache daftar plugin sekitar ~15 menit. Jika muncul error saat langsung memperbarui, tunggu ~15 menit atau lakukan **Force Stop → Clear Cache** pada aplikasi CloudStream lalu coba update lagi.
- **Domain Terblokir ISP:** Atur domain mirror aktif di menu Settings plugin atau aktifkan DNS Pribadi (`dns.adguard-dns.com` / `1dot1dot1dot1.cloudflare-dns.com`) di perangkat Anda.
- **Lapor Bug / Request:** Menemukan judul bermasalah atau link mati? Silakan laporkan melalui halaman [Issues](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin/issues).
