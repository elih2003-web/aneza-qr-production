# HAIDAR QR Produksi

## Publikasi
1. Buat repository khusus di GitHub, atau gunakan hosting HTTPS perusahaan. Upload seluruh isi ZIP ke root repository/folder aplikasi (bukan ZIP itu sendiri).
2. Untuk GitHub Pages, aktifkan Settings > Pages, pilih Deploy from a branch, branch main, folder / (root), jika tersedia untuk repository/plan Anda. Tunggu URL diberikan GitHub dan buka URL itu di HP. Jangan upload PDF draft atau data internal ke repo publik.
3. Android Chrome: menu Tambahkan ke layar utama/Instal aplikasi jika tersedia. iPhone Safari: Bagikan > Tambah ke Layar Utama. Setelah kunjungan online pertama dan cache berhasil, generator dapat bekerja offline; halaman pelanggan tetap perlu hosting dan akses internet.

## Produksi
1. Isi model, ukuran, tanggal produksi, LOT, dan Qty. Untuk membedakan beberapa kardus dalam satu LOT, isi nomor kardus masing-masing.
2. Pilih QR data produk langsung atau tautan HTTPS halaman produk. Buat label, lalu verifikasi hasil pindai dan rilis QC.
3. Simpan riwayat, cetak, atau unduh PNG 300 DPI. Gunakan aplikasi printer thermal jika diperlukan dan pilih ukuran yang sama pada skala 100%. Salinan cetak adalah label identik.

## Riwayat dan Excel
Riwayat tersimpan pada browser dan alamat aplikasi yang digunakan. Pilih **Unduh Excel (.xlsx)** untuk mengarsipkan seluruh riwayat, termasuk saat pencarian sedang aktif. LOT dan nomor kardus disimpan sebagai teks agar nol di depan tetap ada. Simpan file secara berkala karena riwayat bergantung pada penyimpanan browser dan tidak tersinkron antarperangkat. Riwayat V3 akan terbaca jika berasal dari browser dan alamat situs yang sama.

## Halaman pelanggan
Panel opsional menerima enam PDF yang telah disahkan, total maksimum 20 MB. Isi data teknis dan bukti aktual, ekspor HTML, lalu upload ke URL yang dicantumkan. Uji akses publik dan unduhan PDF dari HP sebelum cetak. QR hanya memuat URL, bukan PDF. Tidak ada upload otomatis, server, autentikasi, sinkronisasi perangkat atau validasi sertifikasi otomatis. Jangan mengganti halaman historis dengan data LOT berbeda.

Master label dapat dilihat di [Canva](https://www.canva.com/d/UNEcSpJ15mn_V_f).

QR engine: QRCode for JavaScript, Kazuhiko Arase (2009), MIT.
