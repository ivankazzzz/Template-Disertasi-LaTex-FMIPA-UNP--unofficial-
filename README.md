# Template Disertasi LaTeX FMIPA UNP (Unofficial)

Selamat datang di repositori **Template Disertasi LaTeX FMIPA UNP**. Repositori ini dirancang untuk membantu rekan-rekan mahasiswa Program Doktor di FMIPA Universitas Negeri Padang dalam menyusun naskah disertasi dengan format yang lebih rapi, konsisten, dan profesional menggunakan sistem typesetting LaTeX. Format dalam template ini disusun sedapat mungkin mengacu pada **Pedoman Penulisan Disertasi Universitas Negeri Padang Tahun 2022**.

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

1. **Persiapan**: Gunakan distribusi LaTeX (seperti MikTeX/TeX Live) beserta editor pilihan Anda (seperti TeXstudio atau VS Code) di komputer Anda.
2. **Identitas**: Perbarui data diri Anda pada berkas `front/judul.tex` dan `chapters/HalamanJudul.tex`.
3. **Penulisan**: Mulailah menulis di setiap berkas di dalam folder `chapters/`. Gunakan perintah `\cite{key}` untuk menyitasi sumber dari `side2.bib`.
4. **Kompilasi**: Jalankan proses *build* atau *compile* pada berkas `main.tex`.

## Kontribusi dan Penyempurnaan

Kode ini bersifat terbuka dan dapat dimodifikasi sepenuhnya. Bantuan serta masukan dari Bapak/Ibu untuk menyempurnakan template ini sangat kami harapkan agar dapat menjadi standar yang semakin baik dan memudahkan civitas akademika FMIPA UNP. Jika Bapak/Ibu menemukan bagian yang perlu diperbaiki atau memiliki saran pengembangan, kontribusi dalam bentuk *feedback* maupun perubahan kode sangat diterima.

Semoga template ini bermanfaat dan mempermudah perjalanan akademik Bapak/Ibu menuju gelar Doktor. Selamat menulis!

---
Dibuat oleh: **Irfan Ananda Ismail**



