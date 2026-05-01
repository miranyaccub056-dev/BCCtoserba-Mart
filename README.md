# 🛒 BCCtoserba Mart - Sistem POS Terintegrasi

**Website Jualan + APK Kasir + Backend API yang Terintegrasi**

---

## 📋 Daftar Isi
1. [Tentang Project](#tentang-project)
2. [Fitur Utama](#fitur-utama)
3. [Tech Stack](#tech-stack)
4. [Struktur Folder](#struktur-folder)
5. [Cara Setup](#cara-setup)
6. [Dokumentasi API](#dokumentasi-api)
7. [Kontribusi](#kontribusi)

---

## 🎯 Tentang Project

**BCCtoserba Mart** adalah sistem toko serba ada yang terintegrasi penuh:
- 🌐 **Website** untuk customer berbelanja online
- 📱 **APK Kasir** untuk transaksi di toko fisik
- 🔌 **Backend API** yang menghubungkan semuanya
- 💾 **Database** terpusat untuk semua data

**Contoh alur:**
1. Kasir scan barcode di APK → transaksi tercatat
2. Data transaksi langsung ke backend
3. Website customer melihat stok berkurang otomatis
4. Admin bisa lihat laporan penjualan real-time

---

## ✨ Fitur Utama

### 🌐 Website Customer
- ✅ Lihat daftar produk dengan foto
- ✅ Filter & cari produk
- ✅ Lihat stok real-time
- ✅ Lihat promo & diskon
- ✅ Checkout & pembayaran
- ✅ Tracking order

### 📊 Admin Panel
- ✅ Dashboard (total penjualan, stok)
- ✅ Manajemen produk (tambah, edit, hapus)
- ✅ Lihat semua transaksi
- ✅ Kelola user (admin/kasir)
- ✅ Report & analisis penjualan
- ✅ Kelola promo & diskon

### 📱 APK Kasir (Di Toko)
- ✅ Input barang / scan barcode
- ✅ Lihat harga otomatis
- ✅ Hitung total belanja
- ✅ Pilih metode pembayaran
- ✅ Print struk
- ✅ Sinkronisasi ke backend

### 🔌 Backend API
- ✅ API produk (CRUD)
- ✅ API transaksi (create, read)
- ✅ API user (login, register)
- ✅ API laporan
- ✅ Database integration

---

## 🛠️ Tech Stack

| Komponen | Teknologi |
|----------|-----------|
| Backend | Node.js + Express |
| Database | PostgreSQL / MySQL |
| Website | React.js |
| APK Kasir | Flutter |
| Deployment | Heroku / AWS / Digital Ocean |
| Version Control | Git & GitHub |

---

## 📁 Struktur Folder

```
BCCtoserba-Mart/
│
├── backend/                    # API Backend (Otak Sistem)
│   ├── src/
│   │   ├── controllers/        # Logic aplikasi
│   │   ├── models/             # Database models
│   │   ├── routes/             # API endpoints
│   │   ├── middleware/         # Auth, validation, dll
│   │   └── config/             # Konfigurasi
│   ├── database/
│   │   └── schema.sql          # Database structure
│   ├── package.json            # Dependencies
│   ├── .env.example            # Environment variables template
│   ├── server.js               # Entry point
│   └── README.md               # Backend docs
│
├── website/                    # Frontend Website (Customer)
│   ├── src/
│   │   ├── components/         # React components
│   │   ├── pages/              # Halaman-halaman
│   │   ├── services/           # API calls
│   │   ├── assets/             # Gambar, icon, dll
│   │   └── App.js              # Main app
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   ├── .env.example
│   └── README.md
│
├── kasir-apk/                  # Mobile App (Kasir)
│   ├── lib/
│   │   ├── screens/            # Halaman-halaman
│   │   ├── models/             # Data models
│   │   ├── services/           # API integration
│   │   ├── widgets/            # Custom widgets
│   │   └── main.dart           # Entry point
│   ├── pubspec.yaml            # Dependencies (Flutter)
│   ├── android/                # Android native config
│   ├── ios/                    # iOS native config
│   └── README.md
│
├── database/                   # Database Schema & Migration
│   ├── schema.sql              # Struktur database
│   ├── seed.sql                # Data awal (sample)
│   └── README.md
│
├── docs/                       # Dokumentasi
│   ├── API.md                  # API documentation
│   ├── DATABASE.md             # Database design
│   ├── SETUP.md                # Cara setup
│   └── FLOW.md                 # Alur sistem
│
├── .gitignore                  # File yang diabaikan git
├── LICENSE                     # Lisensi project
└── README.md                   # File ini
```

---

## 🚀 Cara Setup

### Prasyarat
- Git sudah terinstall
- Node.js v14+ (untuk backend)
- Database (PostgreSQL/MySQL)
- Text editor (VS Code, Sublime, dll)

### Step 1: Clone Repository
```bash
git clone https://github.com/miranyaccub056-dev/BCCtoserba-Mart.git
cd BCCtoserba-Mart
```

### Step 2: Setup Backend
```bash
cd backend
npm install
cp .env.example .env
# Edit .env dengan database config Anda
npm start
```

Backend akan running di: `http://localhost:5000`

### Step 3: Setup Website
```bash
cd ../website
npm install
npm start
```

Website akan running di: `http://localhost:3000`

### Step 4: Setup APK Kasir
```bash
cd ../kasir-apk
flutter pub get
flutter run
```

---

## 📚 Dokumentasi API

### Base URL
```
http://localhost:5000/api
```

### Endpoint Utama

#### 1. **Produk**
```
GET    /products              - Lihat semua produk
POST   /products              - Tambah produk (admin)
GET    /products/:id          - Lihat detail produk
PUT    /products/:id          - Edit produk (admin)
DELETE /products/:id          - Hapus produk (admin)
```

#### 2. **Transaksi**
```
POST   /transactions          - Buat transaksi baru (dari kasir)
GET    /transactions          - Lihat semua transaksi
GET    /transactions/:id      - Lihat detail transaksi
```

#### 3. **User**
```
POST   /auth/register         - Daftar user baru
POST   /auth/login            - Login
GET    /users                 - Lihat semua user (admin)
PUT    /users/:id             - Edit user (admin)
```

---

## 📖 Dokumentasi Lengkap

Untuk dokumentasi detail, lihat folder `docs/`:
- `docs/API.md` - Dokumentasi lengkap API
- `docs/DATABASE.md` - Database design & schema
- `docs/SETUP.md` - Panduan setup lengkap
- `docs/FLOW.md` - Alur sistem dari awal hingga akhir

---

## 🎯 Roadmap

- [x] Setup project structure
- [ ] Backend API development
- [ ] Website development
- [ ] APK Kasir development
- [ ] Database integration
- [ ] Testing
- [ ] Deployment
- [ ] AI Features (promo generator, chatbot)
- [ ] Automation (n8n integration)

---

## 💬 Kontak & Support

- 📧 Email: support@bcctoserba.com
- 📱 WhatsApp: [Link WhatsApp]
- 🌐 Website: [Website Anda]

---

**Made with ❤️ by BCCtoserba Mart Team**

Last updated: 2026-05-01
