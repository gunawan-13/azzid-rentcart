# 🚗 PRESTIGE — Luxury Car Rentals

Website sewa mobil mewah lengkap dengan Admin Dashboard terintegrasi.

## 🌐 Live Demo
> Deploy ke GitHub Pages → `https://username.github.io/prestige-luxury/`

---

## 📁 Struktur Project

```
prestige-project/
├── index.html              ← File utama (website + admin dashboard)
├── README.md               ← Dokumentasi ini
├── .gitignore              ← File yang diabaikan Git
├── .github/
│   └── workflows/
│       └── deploy.yml      ← Auto-deploy ke GitHub Pages
└── assets/
    ├── css/                ← (opsional) CSS tambahan
    ├── js/                 ← (opsional) JS tambahan
    └── images/             ← (opsional) gambar lokal
```

---

## 🔐 Kredensial Login

### Admin Dashboard
| Email | Password |
|-------|----------|
| `admin@prestige.com` | `prestige123` |

### User / Pelanggan
| Email | Password | Nama |
|-------|----------|------|
| `user@prestige.com` | `user123` | Pelanggan Demo |
| `budi@email.com` | `budi123` | Budi Santoso |
| `siti@email.com` | `siti123` | Siti Rahayu |

> ⚠️ **Ganti kredensial sebelum deploy ke production!**
> Edit variabel `ADMIN_CREDENTIALS` dan `USER_ACCOUNTS` di dalam `index.html`

---

## 🚀 Cara Deploy ke GitHub Pages

### Manual
1. Push semua file ke GitHub
2. Settings → Pages → Branch: `main` → Save
3. Akses: `https://username.github.io/prestige-luxury/`

### Otomatis (sudah tersedia)
Setiap kali push ke branch `main`, website otomatis update via GitHub Actions.

---

## ✨ Fitur Website

- 🏎️ Koleksi 9 unit armada mewah
- 🔍 Search, filter, sort koleksi
- ❤️ Wishlist & bandingkan 2 unit
- 🧮 Kalkulator biaya sewa + promo
- 📅 Cek konflik booking otomatis
- 💳 Checkout + salin nomor rekening
- ⭐ Ulasan pelanggan + rating bintang
- 📱 Responsif mobile

## 🛠️ Fitur Admin Dashboard

- 📊 Dashboard statistik real-time
- 📋 Manajemen pesanan + pagination
- 🚗 Manajemen armada
- 👥 Data pelanggan
- 🎫 Promo & diskon
- 📅 Kalender sewa visual
- 💰 Laporan keuangan + export CSV
- 📎 Verifikasi bukti transfer
- ⭐ Kelola ulasan
- 📝 Log aktivitas
- ⚙️ Pengaturan sistem

---

## ⚙️ Teknologi

- **Frontend**: HTML5, Tailwind CSS (CDN), Vanilla JavaScript
- **Font**: Google Fonts (Inter + Noto Serif)
- **Icons**: Material Symbols (Google)
- **Data**: In-memory (tidak butuh database)
- **Hosting**: GitHub Pages (gratis)

---

## 📞 Kontak
- WhatsApp: +62 812-9166-3498
- Email: info@prestige.com

---

*© 2025 PT Prestige Rentals Indonesia. Excellence Redefined.*
