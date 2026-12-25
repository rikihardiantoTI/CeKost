<div align="center">

# CeKost

**Platform manajemen kost untuk pemilik dan penyewa.**

<p>
  <a href="https://cekost.my.id/login"><img src="https://img.shields.io/badge/Live-cekost.my.id-00B4D8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live" /></a>
  <a href="https://github.com/cekost-team"><img src="https://img.shields.io/badge/Source-cekost--team-0B1026?style=for-the-badge&logo=github&logoColor=white" alt="Source" /></a>
</p>

<img src="https://skillicons.dev/icons?i=react,vite,nodejs,express,mongodb" alt="Tech stack" />

</div>

> Repository ini adalah snapshot pribadi. Pengembangan aktif CeKost berjalan di
> organisasi **[cekost-team](https://github.com/cekost-team)**
> (`cekost-frontend` dan `cekost-backend`), dan aplikasi live dapat dibuka di
> **[cekost.my.id](https://cekost.my.id/login)**.

## Tentang

CeKost membantu pemilik kost mengelola kamar, penyewa, tagihan, dan pembayaran
dalam satu dashboard, sementara penyewa dapat melihat tagihan dan riwayat
pembayarannya sendiri. Sistem dirancang untuk dua peran utama:

- **Pemilik kost** — mengelola properti, kamar, penyewa, tagihan bulanan,
  pencatatan pembayaran, pengeluaran, dan laporan.
- **Penyewa** — melihat tagihan, status pembayaran, dan informasi kostnya.

## Fitur utama

- Manajemen kamar dan penyewa, termasuk pindah kamar dan checkout
- Tagihan bulanan otomatis dan pencatatan pembayaran manual
- Registrasi pemilik dengan verifikasi OTP email
- Reset password penyewa oleh pemilik
- Dashboard ringkasan, pencarian global, dan ekspor laporan
- Antarmuka responsif dengan mode terang dan gelap

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Database | MongoDB (Mongoose) |
| Autentikasi | JWT, OTP email |

## Struktur repository

```text
CeKost/
├── cekost-frontend/   # Aplikasi web React + Vite
└── cekost-backend/    # API Express + MongoDB
```

## Peran saya

**Backend 2 & Quality Control** — pengembangan fitur backend, pengujian alur
aplikasi (tagihan, pembayaran, OTP, peran pengguna), dan perbaikan bug
berdasarkan hasil pengujian.

## Menjalankan secara lokal

Versi terbaru dan panduan menjalankan aplikasi tersedia di repository tim:
[cekost-frontend](https://github.com/cekost-team/cekost-frontend) dan
[cekost-backend](https://github.com/cekost-team/cekost-backend).
