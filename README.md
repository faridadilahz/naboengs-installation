# Naboengs — Halaman Unduhan & Panduan Instalasi

> **Landing Page Resmi Distribusi Aplikasi Mobile Naboengs (Android APK)**

---

## 1. Ringkasan Proyek

Repositori ini berisi halaman web statis ringan (*landing page*) yang berfungsi sebagai pusat distribusi dan panduan pemasangan aplikasi **Naboengs** (`naboengs.apk`) untuk perangkat Android. Halaman ini dibangun menggunakan **HTML5**, **Bootstrap**, dan **CSS3** kustom sehingga tampil responsif di berbagai ukuran layar serta siap di-deploy langsung melalui layanan static hosting seperti GitHub Pages, Vercel, atau Netlify.

### Identitas Visual
- **Primary Green**: `#2EA98F`
- **Background**: `#FDFFFF` / `#FFFFFF`
- **Aset Utama**: `naboengslogo.png` & paket installer rilis `naboengs.apk` (`arm64-v8a`)

---

## 2. Struktur Proyek

```text
naboengs-installation/
├── assets/
│   ├── css/
│   │   └── styles.css          # Stylesheet kustom tambahan di atas Bootstrap
│   └── img/
│       └── naboengslogo.png    # Logo resmi aplikasi Naboengs
├── index.html                  # Halaman utama (memuat Bootstrap CDN, informasi, & tombol unduh)
├── LICENSE                     # Lisensi proyek
└── naboengs.apk                # File installer aplikasi Naboengs untuk Android
```

---

## 3. Cara Menjalankan & Deploy

### Pratinjau Lokal
Karena proyek ini berupa web statis (Bootstrap dimuat melalui CDN), kamu bisa langsung membuka `index.html` di browser atau menjalankan *local server* sederhana:

```bash
# Menggunakan Python
python -m http.server 8000

# Atau menggunakan ekstensi Live Server di VS Code
```

### Deployment (GitHub Pages / Vercel / Netlify)
1. Pastikan file rilis terbaru sudah diperbarui dengan nama `naboengs.apk` di direktori root.
2. Push seluruh perubahan ke repositori GitHub.
3. Aktifkan **GitHub Pages** pada branch utama (`main` / `root`) atau hubungkan repositori ke Vercel/Netlify untuk langsung mendapatkan tautan unduhan publik.

---

## 4. Panduan Instalasi di Perangkat Android

Karena aplikasi diunduh langsung dalam format `.apk` di luar Google Play Store, pengguna perlu melakukan langkah berikut saat pertama kali memasang:

1. Unduh file **`naboengs.apk`** melalui tombol unduh di halaman utama.
2. Buka file hasil unduhan melalui *File Manager* atau panel notifikasi browser.
3. Jika muncul peringatan keamanan *"Demi keamanan, ponsel Anda tidak diizinkan menginstal aplikasi yang tidak dikenal dari sumber ini"*, pilih **Setelan (Settings)** lalu aktifkan **Izinkan dari sumber ini** (*Allow from this source*).
4. Ketuk **Instal (Install)** dan tunggu hingga proses selesai.
5. *(Opsional - Khusus Perangkat Xiaomi/MIUI/HyperOS)*: Agar pengingat tabungan harian berjalan tepat waktu, buka **Info Aplikasi Naboengs → Penghemat Baterai**, lalu pilih **Tidak ada pembatasan**.