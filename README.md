# Laporan Stok Operasional (Stok Harian & Stok Gudang) - v14

Web dashboard interaktif untuk manajemen stok per tanggal 29 September 2026.

## Pembaruan di v14
- **Data Stok Harian & Stok Gudang Terpisah Penuh**: Perubahan item, kategori, satuan, limit, maupun jumlah stok di **Page Stok Harian (Bar)** tidak akan memengaruhi atau mengubah data di **Page Stok Gudang**, dan sebaliknya.
- **Warna Status Kontras Tinggi (Cerah Strong)**:
  - **Aman**: Hijau terang cerah *strong* (`#00e676`) dengan teks gelap tebal.
  - **Kritis & Habis**: Merah *strong* sangat cerah (`#ff1744` & `#ff002b`) dengan teks putih tebal agar langsung mencolok.
- **Fitur Sebelumnya Tetap Aktif**: Kelola kategori, pilihan unit satuan (`gr`, `ml`, `pcs`, dll.), kelola unit satuan, tabel terpisah per kategori, edit kategori/nama barang, serta export PNG utuh.

## Cara Deploy via GitHub Pages
1. Ekstrak file ZIP lalu unggah `index.html` baru ke repository GitHub Anda (timpa file lama).
2. Tunggu proses *deploy* GitHub Pages selesai, lalu *refresh* halaman di browser.
