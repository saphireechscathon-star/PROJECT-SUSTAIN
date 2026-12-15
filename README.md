# Jalan Kaki di Jatinangor

Situs landing page Tugas Besar **WI1103 Pengantar Prinsip Keberlanjutan** (Kelompok 14, kelas K-39): analisis prinsip keberlanjutan pada permasalahan fasilitas pejalan kaki di Jalan Raya Jatinangor.

Isi situs:

- **Beranda**: masalah utama, aspek SDG 11 dan SDG 13, serta simulasi pelican crossing interaktif yang bisa dibandingkan dengan zebra cross biasa.
- **Temuan & Masalah**: hasil survei 53 responden tentang Jalan A (depan Griya) dan Jalan B (depan ITB).
- **Perumusan Solusi**: pelican crossing sebagai solusi utama, model 3D interaktif (`model3d.html`), usulan JPO, dan pembenahan koridor pejalan kaki.
- **About Us**: anggota kelompok.

## Struktur berkas

| Berkas | Keterangan |
| --- | --- |
| `index.html` | Halaman utama |
| `model3d.html` | Model 3D pelican crossing (Three.js), juga ditampilkan di halaman utama |
| `*.jpg` | Foto dan peta yang dipakai di halaman |
| `three.min.js`, `OrbitControls.js` | Three.js r128 (lisensi MIT, lihat `three-LICENSE.txt`) untuk model 3D; jika tidak ada, model 3D otomatis memuat dari CDN |

## Menjalankan secara lokal

Buka `index.html` langsung di peramban, atau jalankan server sederhana:

```bash
python3 -m http.server 8000
```

lalu buka <http://localhost:8000>.

## Publikasi

Situs ini dipublikasikan melalui GitHub Pages dari cabang `main` (folder root).
