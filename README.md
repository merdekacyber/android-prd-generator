# Android PRD Generator v2.4

**[Buka aplikasi di GitHub Pages →](https://merdekacyber.github.io/android-prd-generator/)**

Susun *Product Requirements Document* (PRD) dan prompt AI untuk aplikasi Android langsung di browser. Mulai dari template, tentukan fitur versi pertama, lalu bagikan spesifikasi dengan tim desain dan pengembangan. Aplikasi dapat digunakan tanpa instalasi atau login GitHub.

## Cara menggunakan

1. Buka [Android PRD Generator](https://merdekacyber.github.io/android-prd-generator/) dan pilih **Template Preset** yang paling sesuai.
2. Ganti contoh bawaan dengan kebutuhan proyek Anda. Lengkapi kelima bagian di bawah ini.
3. Tinjau pratinjau dokumen. Di HP, ketuk **Lihat Hasil**.
4. Pilih **Download .md** untuk menyimpan PRD dalam format Markdown. Anda juga dapat mencetak dokumen atau menyimpannya sebagai PDF melalui dialog cetak browser.
5. Untuk bantuan implementasi, buka bagian **Prompt AI**, pilih target AI, lalu salin prompt ke alat yang Anda gunakan.

## Isi dokumen

| Tahap | Keputusan yang dicatat |
| --- | --- |
| 1. Identitas dan masalah | Nama aplikasi, target pengguna, masalah, solusi, dan metrik keberhasilan |
| 2. Fitur dan cakupan | Fitur inti, user stories, autentikasi, notifikasi, serta fitur yang ditunda setelah MVP |
| 3. Teknis dan antarmuka | Arsitektur, skema data, navigasi, pencadangan, serta tampilan saat memuat, kosong, atau gagal |
| 4. Monetisasi dan keamanan | Model bisnis, iklan, privasi, keamanan API, dan penyimpanan lokal |
| 5. Distribusi dan pengujian | Build rilis, signing, R8/ProGuard, dan kriteria penerimaan untuk QA |

## Pilihan template

Tersedia 10 kategori yang dapat disesuaikan.

| Template 1–5 | Template 6–10 |
| --- | --- |
| 1. Keuangan | 6. Gaya hidup, kesehatan, dan ibadah |
| 2. E-commerce | 7. Komunitas dan sosial |
| 3. Berita dan RSS | 8. Media, hiburan, dan streaming |
| 4. Edukasi dan pembelajaran | 9. Perjalanan, peta, dan direktori |
| 5. Utilitas dan produktivitas | 10. Game kasual dan kuis |

### Contoh pengisian

Untuk aplikasi pencatat pengeluaran, pilih **Keuangan**. Tetapkan pencatatan transaksi dan ringkasan bulanan sebagai fitur inti. Tunda sinkronisasi antarperangkat hingga versi berikutnya. Tambahkan kriteria uji yang konkret, misalnya “Setelah pengguna mencatat pengeluaran Rp50.000, total bulan berjalan bertambah Rp50.000 dan tetap tersimpan setelah aplikasi dibuka kembali.”

## Penyimpanan dan privasi

Draf tersimpan otomatis di `localStorage` browser yang digunakan. Draf tidak tersinkron antarperangkat dan dapat hilang saat data situs dihapus. Unduh salinan sebelum berpindah perangkat atau melakukan reset. Gunakan data contoh untuk kredensial dan periksa informasi internal sebelum membagikan prompt ke layanan AI.

## Menjalankan secara lokal

Unduh atau clone repositori ini, lalu buka `index.html` di browser. Aplikasi menggunakan HTML, JavaScript, Tailwind CSS melalui CDN, dan Google Fonts. Koneksi internet diperlukan untuk memuat aset eksternal.

GitHub Pages menerbitkan isi folder utama (`/`) dari branch `main`. Untuk memperbarui aplikasi, edit `index.html` dan periksa [status deployment](https://github.com/merdekacyber/android-prd-generator/actions).

[Laporkan masalah atau usulkan fitur](https://github.com/merdekacyber/android-prd-generator/issues)
