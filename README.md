<div align="center">

# 📚 Poptusias — Koleksi Novel Fantasi

**Katalog buku afiliasi interaktif bergaya *Editorial Neobrutalism* dengan rak geser seluler dan arsitektur CMS statis tanpa server.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Kunjungi_Website-FFD23F?style=for-the-badge&logo=githubpages&logoColor=111111)](https://poptusias.github.io/novel/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111111)](#)

</div>

---

## 🎯 Latar Belakang & Masalah
Halaman utama *link-in-bio* (`poptusias.carrd.co`) memiliki keterbatasan jumlah elemen sehingga tidak mampu menampung seluruh rekomendasi buku beserta informasi edisi dan tautan toko secara terstruktur. Proyek ini dibangun sebagai halaman katalog khusus yang ringan, cepat dibuka dari peramban seluler, dan selaras secara visual dengan identitas merek **Poptusias**.

## ✨ Fitur Utama & Keputusan Desain
* **Rak Horizontal Responsif (*2-Card Mobile Shelf*):** Di layar ponsel, setiap penulis ditampilkan dalam baris horizontal berisi 2 kartu utuh berdampingan dengan efek geser menyamping (*horizontal scroll snap*) dan indikator progres, menghindari daftar vertikal yang terlalu panjang.
* **3 Tema Warna Dinamis:** Pengalih tema instan antara **Putih & Kuning**, **Hitam & Putih**, dan **Putih & Hitam** menggunakan *CSS Custom Properties* tanpa memuat ulang halaman.
* **Pencarian & Filter Instan:** Penyaringan real-time berdasarkan penulis (J.R.R. Tolkien, George R.R. Martin, C.S. Lewis, J.K. Rowling) maupun judul buku.
* **Arsitektur *Zero-Dependency* & CMS Lokal:** Dibangun murni dengan HTML, CSS, dan JavaScript tanpa *framework* eksternal. Pengelolaan konten dipisahkan menggunakan alat editor lokal (`editor.html`) yang mengekspor file statis bersih (`index.html`) agar aman di-hosting gratis di GitHub Pages tanpa eksposur panel admin.

## 📸 Pratinjau Antarmuka
> *Tip: Tarik atau unggah 2–3 tangkapan layar tampilan HP dan mode tema langsung ke area ini saat mengedit README di GitHub.*

## 🛠️ Struktur Proyek
```text
novel/
├── index.html      # Halaman katalog publik hasil ekspor (siap tayang di GitHub Pages)
└── README.md       # Dokumentasi & studi kasus proyek
