
# Ruang Lingkup Proyek KantinKita

## 1. Pendahuluan

Dokumen ini menjelaskan batasan pengembangan sistem KantinKita, termasuk fitur yang akan dikembangkan dan fitur yang tidak termasuk dalam ruang lingkup proyek.

## 2. Fitur yang Termasuk dalam Ruang Lingkup (In Scope)

### 2.1 Manajemen Pengguna
Sistem menyediakan akses berdasarkan peran pengguna, yaitu mahasiswa, kasir, pemilik stan, dan pengelola kantin.

### 2.2 Manajemen Menu
Pemilik stan dapat menambahkan, mengubah, dan mengelola informasi menu makanan dan minuman, termasuk harga dan ketersediaan stok.

### 2.3 Pemesanan dan Preorder
Mahasiswa dapat melihat menu, memilih makanan atau minuman, melakukan preorder, serta menentukan waktu pengambilan pesanan.

### 2.4 Pengelolaan Transaksi
Kasir dapat mencatat transaksi, menghitung total pembayaran, mencatat metode pembayaran, dan menghasilkan bukti transaksi.

### 2.5 Laporan Penjualan
Pengelola kantin dapat melihat laporan penjualan harian dan menyaring laporan berdasarkan tanggal.

## 3. Fitur yang Tidak Termasuk dalam Ruang Lingkup (Out of Scope)


### 3.1 Layanan Pengantaran Makanan

KantinKita tidak menyediakan layanan pengantaran makanan ke lokasi mahasiswa.

**Alasan dikecualikan:**

Fitur pengantaran makanan tidak dimasukkan ke dalam ruang lingkup karena fokus utama KantinKita adalah pemesanan dan pengambilan makanan secara langsung di stan kantin. Selain itu, layanan pengantaran membutuhkan pengelolaan kurir, biaya operasional, dan sistem pelacakan yang dapat meningkatkan kompleksitas pengembangan.

### 3.2 Integrasi dengan Aplikasi Pihak Ketiga

Sistem belum mencakup integrasi otomatis dengan aplikasi pesan antar atau platform eksternal lainnya.

**Alasan dikecualikan:**

Integrasi dengan platform eksternal membutuhkan kerja sama dan konfigurasi API dari pihak ketiga. Fitur tersebut belum menjadi kebutuhan utama pada tahap awal pengembangan KantinKita.

## 4. Batasan Proyek

1. Sistem difokuskan pada operasional kantin kampus.
2. Pemesanan dilakukan untuk pengambilan langsung di stan.
3. Pengelolaan transaksi dilakukan melalui sistem KantinKita.
4. Fitur yang tidak tercantum dalam ruang lingkup tidak menjadi prioritas pengembangan saat ini.

## 5. Kesimpulan

KantinKita berfokus pada pengelolaan menu, pemesanan, preorder, transaksi, stok, dan laporan penjualan. Batasan ruang lingkup dibuat agar pengembangan sistem lebih terarah dan sesuai kebutuhan pengguna.
