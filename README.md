# Portfolio Mahasiswa Manajemen Informatika

Portofolio statis dengan pendekatan mobile-first. Dibuat menggunakan HTML, CSS, dan JavaScript murni agar mudah dipahami, diubah, dan dipublikasikan tanpa proses build atau dependensi tambahan.

## Menyiapkan konten

1. Buka `js/config.js`.
2. Ganti `name` dengan nama lengkap.
3. Isi `email`, `linkedinUrl`, dan `githubUrl` jika sudah siap ditampilkan.
4. Isi `cvUrl` dengan lokasi file CV, misalnya `assets/cv.pdf`, setelah file PDF diletakkan di folder `assets`.
5. Periksa teks proyek di `index.html` agar sesuai dengan kontribusi dan status proyek yang sebenarnya.

Tautan kontak, GitHub, LinkedIn, dan unduh CV akan muncul setelah nilainya diisi. Tidak ada formulir palsu atau statistik GitHub tiruan.

## Menjalankan lokal

Buka `index.html` langsung di browser, atau jalankan server statis dari folder proyek:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Struktur

```text
portfolio-mahasiswa-mi/
├── index.html
├── README.md
├── css/
│   └── styles.css
├── js/
│   ├── config.js
│   └── main.js
├── public/
│   └── images/
│       ├── fotoku.jpeg
│       ├── web_portal_tambakrigadung.png
│       └── web_portal_tambakrigadung.webp
└── assets/
    └── (CV dan aset tambahan)
```

## Tahapan Agile yang disarankan

- **Sprint 0 — Konten dan kebutuhan:** lengkapi nama, kontak, tautan, foto, serta validasi deskripsi proyek.
- **Sprint 1 — Struktur dan visual:** finalisasi beranda, profil, palet warna, dan navigasi mobile.
- **Sprint 2 — Studi kasus proyek:** tambahkan gambar asli, peran, proses, tools, dan hasil untuk tiap proyek.
- **Sprint 3 — Uji dan rilis:** cek tampilan mobile/desktop, navigasi keyboard, tautan, kontras, dan publikasi.

## Catatan teknis

- Palet warna mengacu pada referensi: `#101820`, `#354B60`, `#7394AC`, `#B8D0DE`, dan `#F0F5F7`.
- Glass effect dibuat dengan transparansi, border tipis, dan `backdrop-filter`.
- Animasi reveal memakai `IntersectionObserver` dan dinonaktifkan untuk pengguna yang memilih `prefers-reduced-motion`.
- Proyek ini tidak memakai backend. Tautan email menggunakan aplikasi email melalui `mailto:`.


## Gambar proyek

- Hero menggunakan `public/images/fotoku.jpeg`.
- Kartu Portal Informasi Desa menggunakan preview terkompresi `public/images/web_portal_tambakrigadung.webp`.
- Klik gambar Portal Desa untuk membuka tangkapan layar PNG beresolusi penuh.
