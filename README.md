# Template Disertasi LaTeX FMIPA UNP (Unofficial)

Selamat datang di repositori **Template Disertasi LaTeX FMIPA UNP**. Repositori ini dirancang untuk membantu rekan-rekan mahasiswa Program Doktor di FMIPA Universitas Negeri Padang dalam menyusun naskah disertasi dengan format yang lebih rapi, konsisten, dan profesional menggunakan sistem typesetting LaTeX.

## Mengapa Menggunakan Template Ini?

Penulisan disertasi seringkali terkendala oleh masalah teknis pemformatan yang memakan waktu. Dengan template ini, Anda dapat:
- **Fokus pada Konten**: Struktur bab dan layout sudah diatur sesuai standar umum FMIPA UNP.
- **Manajemen Sitasi Otomatis**: Menggunakan BibTeX untuk memastikan referensi Anda tertata dengan bibliografi yang akurat.
- **Kualitas Cetak Tinggi**: Menghasilkan dokumen PDF yang tajam dan presisi, khas kualitas LaTeX.

## Struktur Repositori

Untuk memudahkan navigasi, proyek ini disusun sebagai berikut:

- `main.tex`: Berkas utama yang mengatur konfigurasi dokumen dan memanggil seluruh bab.
- `front/`: Berisi halaman sampul dan dokumen awal (`judul.tex`).
- `chapters/`: Folder utama untuk isi disertasi (Bab I hingga Bab V) beserta lampiran-lampirannya.
- `side2.bib`: Database referensi Anda (BibTeX).
- `mydcu-rev.bst`: Berkas gaya bibliografi (APA-style) yang telah disesuaikan.

## Panduan Penggunaan Singkat

1. **Persiapan**: Unggah folder ini ke [Overleaf](https://www.overleaf.com) atau gunakan distribusi LaTeX lokal (seperti MikTeX/TeX Live) di komputer Anda.
2. **Identitas**: Perbarui data diri Anda pada berkas `front/judul.tex` dan `chapters/HalamanJudul.tex`.
3. **Penulisan**: Mulailah menulis di setiap berkas di dalam folder `chapters/`. Gunakan perintah `\cite{key}` untuk menyitasi sumber dari `side2.bib`.
4. **Kompilasi**: Jalankan proses *build* atau *compile* pada berkas `main.tex`.

Semoga template ini bermanfaat dan mempermudah perjalanan akademik Anda menuju gelar Doktor. Selamat menulis!

---
Dibuat oleh: **Irfan Ananda Ismail**



