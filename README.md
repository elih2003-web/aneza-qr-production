# ANEZA QR Production V3 — Mobile

## Publikasi
1. Buat repository khusus di GitHub, atau gunakan hosting HTTPS perusahaan. Upload seluruh isi ZIP ke root repository/folder aplikasi (bukan ZIP itu sendiri).
2. Untuk GitHub Pages, aktifkan Settings > Pages, pilih Deploy from a branch, branch main, folder / (root), jika tersedia untuk repository/plan Anda. Tunggu URL diberikan GitHub dan buka URL itu di HP. Jangan upload PDF draft atau data internal ke repo publik.
3. Android Chrome: menu Tambahkan ke layar utama/Instal aplikasi jika tersedia. iPhone Safari: Bagikan > Tambah ke Layar Utama. Setelah kunjungan online pertama dan cache berhasil, generator dapat bekerja offline; halaman pelanggan tetap perlu hosting dan akses internet.

## Produksi
Isi enam informasi label serta URL HTTPS halaman LOT/kardus yang benar. Generate; scan preview dengan HP lain, periksa halaman publik dan release QC, centang konfirmasi, kemudian cetak atau unduh PNG 300 DPI. Cetak via aplikasi printer thermal dengan ukuran yang sama, tanpa crop, skala 100%. Print dari browser tergantung dukungan perangkat. Jumlah salinan adalah label identik, bukan nomor kardus baru. Riwayat perangkat lokal bukan database resmi; ekspor CSV dan simpan ke sistem traceability perusahaan.

## Halaman pelanggan
Panel opsional menerima enam PDF yang telah disahkan, total maksimum 20 MB. Isi data teknis dan bukti aktual, ekspor HTML, lalu upload ke URL yang dicantumkan. Uji akses publik dan unduhan PDF dari HP sebelum cetak. QR hanya memuat URL, bukan PDF. Tidak ada upload otomatis, server, autentikasi, sinkronisasi perangkat atau validasi sertifikasi otomatis. Jangan mengganti halaman historis dengan data LOT berbeda.

## Verifikasi
Uji digital Chromium pada viewport 390 px: tiga ukuran label berhasil diekspor dan QR didekode, metadata PNG 300 DPI, dua salinan dua halaman cetak; enam PDF contoh berhasil ditampilkan sebagai tautan lihat/unduh pada HTML pelanggan. Belum diuji dengan printer fisik, Android/iPhone asli, atau hosting GitHub Pages aktual.

QR engine: QRCode for JavaScript, Kazuhiko Arase (2009), MIT.
