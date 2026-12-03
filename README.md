# Laporan Stok Harian Operasional (Gudang & Bar) - v7

Web dashboard interaktif untuk manajemen stok harian Gudang dan Bar per tanggal 29 September 2026.

## Pembaruan di v7
- **Nama Barang & Kategori Tidak Terpotong di HP**: Menambahkan batas lebar kolom minimum di layar ponsel (`col-cat`, `col-name`, `col-num`, `col-status`) pada wadah *scroll* horizontal agar nama barang seperti `Matcha`, `Coklat`, `Red Velvet`, atau `Cheese Cream` tidak terpotong di sisi kanan layar HP saat diedit langsung di tabel.
- **Edit Kategori & Nama Barang Langsung di Tabel**: Kedua kolom tetap berupa kotak *input* yang bisa diklik dan diubah langsung, dan saat *export* PNG otomatis tampil penuh tanpa terpotong.

## Cara Deploy via GitHub Pages
1. Ekstrak file ZIP lalu unggah `index.html` baru ke repository GitHub Anda (timpa file lama).
2. Tunggu proses *deploy* GitHub Pages selesai, lalu *refresh* halaman di browser.
