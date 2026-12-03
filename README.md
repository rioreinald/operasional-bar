# Laporan Stok Harian Operasional (Gudang & Bar) - v4

Web dashboard interaktif untuk manajemen stok harian Gudang dan Bar per tanggal 29 September 2026.

## Fitur Utama (v4)
- **Edit Bebas Semua Kolom**: Kategori, nama barang, stok gudang, stok bar, dan limit terendah dapat diubah secara bebas tanpa blokir teks kosong.
- **Kelola & Hapus Kategori**: Hapus kategori lama beserta seluruh item di dalamnya melalui tombol **Kelola / Hapus Kategori** atau **Hapus Kategori**.
- **Hapus Barang & Tambah Barang Baru**: Hapus item lama kapan saja atau tambahkan barang baru dengan kategori lama maupun kategori baru.
- **Limit Terendah per Item**: Setiap item memiliki kolom **Limit Terendah** yang bisa diedit dan otomatis menentukan status `Habis`, `Kritis`, atau `Aman`.
- **Export PNG & Cetak PDF**: Mengunduh tabel sebagai gambar PNG atau mencetak halaman.

## Cara Deploy via GitHub Pages
1. Ekstrak file ZIP lalu unggah `index.html` baru ke repository GitHub Anda (timpa file lama).
2. Buka **Settings** > **Pages**, pastikan branch dan folder aktif, lalu tunggu proses *deploy* selesai.
