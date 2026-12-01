# RuangCerita BK

UI aplikasi bimbingan konseling untuk SMKN 1 Depok. Isinya halaman splash, login, beranda siswa, fitur-fitur siswa (SOS, mood, chat, janji konseling, kuis minat bakat, artikel), dan panel Guru BK.

Semua halaman dibuat sebagai file HTML terpisah, satu file satu halaman, supaya gampang di-import ke Figma pakai plugin HTML to Figma.

## Isi folder

```
ruangcerita-bk/
Γö£ΓöÇΓöÇ splash-figma.html          Splash statis (buat Figma)
Γö£ΓöÇΓöÇ splash.html                Splash responsif + animasi + auto lanjut ke login (buat coding)
Γöé
Γö£ΓöÇΓöÇ login-siswa.html           Login siswa (polos)
Γö£ΓöÇΓöÇ login-guru.html            Login guru BK (polos)
Γö£ΓöÇΓöÇ login-siswa-alt.html       Login siswa + elemen dekoratif
Γö£ΓöÇΓöÇ login-guru-alt.html        Login guru BK + elemen dekoratif
Γöé
Γö£ΓöÇΓöÇ beranda-siswa.html         Beranda siswa
Γöé
Γö£ΓöÇΓöÇ siswa-sos.html             Sheet laporan darurat (SOS)
Γö£ΓöÇΓöÇ siswa-mood.html            Mood board + ringkasan emosi
Γö£ΓöÇΓöÇ siswa-buku-harian.html     Dialog tulis catatan harian
Γö£ΓöÇΓöÇ siswa-pilih-guru.html      Pilih guru BK
Γö£ΓöÇΓöÇ siswa-chat.html            Chat dengan guru BK
Γö£ΓöÇΓöÇ siswa-janji-ajukan.html    Ajukan janji konseling
Γö£ΓöÇΓöÇ siswa-janji-riwayat.html   Riwayat pengajuan janji
Γö£ΓöÇΓöÇ siswa-kuis-minat.html      Kuis minat dan bakat
Γö£ΓöÇΓöÇ siswa-hasil-minat.html     Hasil asesmen
Γö£ΓöÇΓöÇ siswa-artikel.html         Artikel bimbingan
Γöé
Γö£ΓöÇΓöÇ guru-panel.html            Panel Guru BK (SOS prioritas, statistik, menu)
Γö£ΓöÇΓöÇ guru-data-siswa.html       Data siswa dan intake
Γö£ΓöÇΓöÇ guru-jadwal.html           Jadwal dan persetujuan konseling
Γö£ΓöÇΓöÇ guru-rekam.html            Dokumen dan rekam konseling
Γö£ΓöÇΓöÇ guru-monitoring.html       Monitoring mood dan diary siswa
ΓööΓöÇΓöÇ guru-pesan-masuk.html      Pesan masuk dari siswa
```

Total 23 file.

## Cara pakai

### Lihat di browser

Buka file HTML langsung di browser. Tiap halaman ukurannya tetap, jadi tampilannya ada di pojok kiri atas.

### Import ke Figma

1. Buka file HTML di browser (Chrome).
2. Jalankan plugin HTML to Figma dan import halamannya.
3. Satu file jadi satu frame **494 ├ù 1012** (Android Compact).

Biar teks nggak geser atau ke-fallback, install dulu font **Plus Jakarta Sans** di Figma.

Layout semua halaman sudah "diratakan": tiap elemen punya posisi dan ukuran pasti (tanpa flex atau gap), jadi plugin nggak perlu menebak layout.

### Splash versi coding

`splash.html` otomatis pindah ke `login-siswa.html` setelah **2,6 detik**. Lamanya bisa diubah lewat variabel `SPLASH_MS` di bagian bawah file. Layarnya juga bisa diketuk untuk langsung lanjut. Pastikan `splash.html` dan `login-siswa.html` ada di folder yang sama.

## Spek desain

### Frame dan grid

| Bagian | Ukuran |
| --- | --- |
| Frame | 494 ├ù 1012 |
| Margin kiri-kanan | 24 (lebar konten 446) |
| Top bar | mulai di y 52 |
| Area konten | mulai di y 112 |
| Navbar bawah | tinggi 88, 5 tab |

### Warna

Biru jadi warna utama. Kuning dan merah dipakai terbatas.

| Nama | Hex | Dipakai buat |
| --- | --- | --- |
| Biru utama | `#4A82B5` | Tombol, tab aktif, ikon, link |
| Biru tua | `#24507F` | Ilustrasi dan aksen gelap |
| Teks utama | `#1E3F66` | Judul dan teks isi |
| Teks sekunder | `#8393A8` | Subjudul dan keterangan |
| Biru muda | `#E6EFF8` | Chip, thumbnail, tab nonaktif |
| Kartu tint | `#EEF4FA` | Kartu mood, opsi terpilih |
| Field | `#F3F6FA` | Latar input |
| Kuning | `#FDC94E` | Aksen dan ilustrasi |
| Kuning muda | `#FBEBB5` | Strip demo, badge Menunggu |
| Merah SOS | `#FF1900` | Semua elemen SOS dan laporan darurat |
| Hijau | `#2E8B57` | Status Online dan Disetujui |

### Font

Plus Jakarta Sans (weight 500, 600, 700, 800).

| Elemen | Ukuran / weight |
| --- | --- |
| Judul login | 28 / 800 |
| Judul top bar dan seksi | 17 / 800 |
| Judul kartu dan list | 15 / 800 |
| Teks isi dan input | 14 / 500 |
| Chip, label field | 13 / 700 |
| Subjudul | 12 / 600 |
| Badge, label navbar | 11 / 800 dan 11 / 700 |

### Komponen

| Komponen | Spek |
| --- | --- |
| Tombol utama | tinggi 54, radius 27 (login 58, radius 29) |
| Tombol kecil | tinggi 38, radius 19 |
| Field input | tinggi 54, radius 18 |
| Kartu | radius 24, border 1.5 `#E3ECF5` |
| Chip | tinggi 38, radius 19 |
| Badge | tinggi 24, radius 12 |
| Bubble chat | maks 330 lebar, radius 20 |
| Ikon | 22, stroke 2, ujung bulat |

**Catatan:** di halaman list (Pilih Guru, Data Siswa, Jadwal, Rekam, Monitoring, Pesan Masuk, Artikel, Janji Riwayat), padding dan jarak antar item diskalakan sampai **1,35├ù** supaya komposisinya ngisi layar. Angka di tabel adalah ukuran dasarnya.

Gaya umum: flat tanpa gradasi, sudut bulat besar, banyak ruang putih, referensi app podcast. Satu-satunya bayangan ada di tombol utama.

## Catatan

- Semua halaman kecuali `splash.html` berukuran tetap 494 ├ù 1012 dan layout-nya absolut. Ini cocok buat Figma, tapi belum responsif untuk dipakai langsung sebagai halaman web atau app.
- Nama dan data di halaman (Ahmad Fauzi, Dra. Siti Rahayu, dan lainnya) adalah data contoh dari aplikasi referensi, ganti dengan data sendiri.
- Navigasi antar halaman belum dihubungkan, kecuali tab Siswa/Guru BK di halaman login dan redirect dari `splash.html`.
- Halaman yang belum dibuat: Form Rekam Kasus BK, dialog Detail Kasus SOS, Tambah Slot, Edit Data Siswa, Kelola Artikel Bimbingan, Atur Jadwal Tersedia, chat sisi guru, dan layar chat mode anonim.

### Kalau mau minta AI nyamain style

Kasih file HTML-nya ke AI agent, lalu minta samain dengan spek di atas (ukuran frame, warna, font, ukuran tombol, field, dan kartu). Panduan lengkap beserta contoh prompt ada di file `Panduan-Style-RuangCerita-BK.docx`.
