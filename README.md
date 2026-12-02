# 📸 TamaCamera.id

**TamaCamera.id** adalah aplikasi kamera web berbasis HTML yang menghadirkan pengalaman fotografi digital dengan tampilan modern, efek lensa, fitur kamera, serta kontrol interaktif menggunakan gerakan tangan.

Dibuat oleh **Tama-ID**.

---

## ✨ Fitur Utama

- 📷 **Kamera Real-Time** — Menggunakan kamera perangkat secara langsung.
- 🔄 **Kamera Depan & Belakang** — Beralih kamera sesuai kebutuhan.
- 🪞 **Mode Cermin** — Mengatur tampilan kamera dan gerakan tangan.
- 🎨 **7 Efek Lensa** — MONO, KONTRAS, FILM, GARIS, AMBANG, DITHER, dan NEGATIF.
- ✋ **Hand Tracking** — Deteksi gerakan tangan menggunakan MediaPipe.
- ✏️ **Mode Gambar** — Menggambar menggunakan gerakan tangan.
- 📸 **Tombol Shutter** — Mengambil foto langsung dari tampilan kamera.
- 🖼️ **Galeri Foto** — Menyimpan hasil foto di galeri dalam browser.
- ⬇️ **Unduh Foto** — Mengunduh foto yang telah disimpan.
- 🗑️ **Pengelolaan Galeri** — Melihat, menghapus, dan membersihkan foto.
- 🛠️ **Debug Mode** — Menampilkan informasi deteksi untuk membantu pemeriksaan.
- 📱 **Responsive Design** — Tampilan menyesuaikan layar smartphone maupun desktop.
- 🌌 **Modern Camera UI** — Antarmuka kamera dengan gaya glassmorphism dan tampilan futuristik.

---

## 🚀 Cara Menggunakan

1. Buka halaman TamaCamera.id melalui browser.
2. Tekan tombol mulai kamera.
3. Izinkan akses kamera ketika browser meminta izin.
4. Pilih efek lensa yang tersedia.
5. Gunakan tombol kamera untuk mengambil foto.
6. Buka galeri untuk melihat hasil foto.
7. Unduh atau hapus foto sesuai kebutuhan.

---

## 📂 Struktur Repository

```text
tamacamera.id/
├── index.html
├── README.md
├── logo.jpg
└── manifest.json
```

| File | Keterangan |
|---|---|
| `index.html` | Halaman utama aplikasi kamera |
| `README.md` | Dokumentasi proyek |
| `logo.jpg` | Logo aplikasi |
| `manifest.json` | Konfigurasi aplikasi web |

---

## 🌐 Deployment

Aplikasi ini dapat dijalankan menggunakan **GitHub Pages**.

Langkah-langkah:

1. Buka repository GitHub.
2. Masuk ke **Settings**.
3. Pilih menu **Pages**.
4. Pada bagian Build and deployment, pilih branch `main`.
5. Pilih folder `/root`.
6. Tekan **Save**.
7. Tunggu hingga GitHub Pages selesai melakukan deployment.

Pastikan repository memiliki file `index.html` di direktori utama.

---

## 📷 Izin Kamera

TamaCamera.id membutuhkan izin kamera agar dapat berfungsi.

Kamera umumnya hanya dapat digunakan pada:
- Website dengan koneksi HTTPS.
- `localhost` untuk pengembangan lokal.

Jika kamera tidak muncul, pastikan izin kamera browser sudah diberikan dan kamera tidak sedang digunakan oleh aplikasi lain.

---

## ⚠️ Catatan

- Kualitas gambar bergantung pada kamera perangkat dan dukungan browser.
- Fitur deteksi tangan membutuhkan koneksi internet untuk memuat library dan model MediaPipe.
- Foto galeri disimpan secara lokal pada browser/perangkat yang digunakan.
- Menghapus data browser atau penyimpanan situs dapat menghapus foto yang tersimpan.
- Aplikasi tidak menjamin kualitas kamera melebihi kemampuan perangkat yang digunakan.

---

## 👨‍💻 Developer

**Tama-ID**

Project: **TamaCamera.id**

© Tama-ID. All rights reserved.
