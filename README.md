# Laporan Stok Operasional (Stok Harian & Stok Gudang) - v13

Web dashboard interaktif untuk manajemen stok per tanggal 29 September 2026.

## Pembaruan di v13
- **Tambah Kategori Baru Langsung**: Form tambah kategori baru di modal **Kelola Kategori** (tersimpan otomatis di browser dan langsung muncul di filter kategori serta saran input barang baru).
- **Pilihan Unit Satuan pada Stok & Limit**: Setiap nilai Stok (Gudang / Bar) dan Limit Terendah dilengkapi dropdown satuan (`gr`, `ml`, `pcs`, serta satuan bawaan lainnya).
- **Kelola Unit Satuan (Tambah & Hapus)**: Tombol **Kelola Unit** memungkinkan menambah satuan baru maupun menghapus satuan yang tidak digunakan, dan tersimpan otomatis di browser (`localStorage`).
- **Tabel Terpisah per Kategori**: Saat menampilkan semua kategori, setiap kategori dirender sebagai tabel terpisah ke bawah lengkap dengan judul kategori dan jumlah item.
- **Fitur Sebelumnya Tetap Aktif**: Page terpisah **Stok Harian** (tanpa kolom Stok Gudang) dan **Stok Gudang**, edit kategori/nama barang di fitur, tambah/hapus item & kategori, serta export PNG utuh.

## Cara Deploy via GitHub Pages
1. Ekstrak file ZIP lalu unggah `index.html` baru ke repository GitHub Anda (timpa file lama).
2. Tunggu proses *deploy* GitHub Pages selesai, lalu *refresh* halaman di browser.
