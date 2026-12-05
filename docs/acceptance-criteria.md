
# Acceptance Criteria KantinKita

## 1. Pendahuluan

Dokumen ini berisi kriteria penerimaan untuk memastikan fitur KantinKita berjalan sesuai kebutuhan pengguna.

## 2. Acceptance Criteria

### AC-01 — Kasir Dapat Masuk ke Sistem
**Referensi Issue:** Kasir dapat masuk ke sistem.

- Kasir dapat memasukkan username dan password.
- Sistem memeriksa kecocokan akun.
- Jika data benar, kasir diarahkan ke halaman utama kasir.
- Jika data salah, sistem menampilkan pesan kesalahan.
- Pengguna yang belum terdaftar tidak dapat masuk.

### AC-02 — Mahasiswa Dapat Membuat Preorder
**Referensi Issue:** Mahasiswa dapat membuat preorder.

- Mahasiswa dapat melihat daftar menu yang tersedia.
- Mahasiswa dapat memilih menu dan jumlah pesanan.
- Sistem memeriksa ketersediaan stok.
- Mahasiswa dapat mengirim pesanan.
- Sistem menyimpan pesanan dan memberikan informasi bahwa pesanan berhasil dibuat.
- Pesanan yang gagal disimpan harus disertai pesan kesalahan.

### AC-03 — Sistem Menghitung Total Transaksi
**Referensi Issue:** Sistem menghitung total transaksi.

- Kasir dapat memilih menu yang dibeli.
- Kasir dapat memasukkan jumlah setiap menu.
- Sistem menghitung subtotal setiap menu.
- Sistem menjumlahkan seluruh subtotal secara otomatis.
- Total yang ditampilkan harus sesuai dengan harga dan jumlah barang.
- Sistem tidak menerima jumlah pembelian nol atau negatif.

## 3. Kesimpulan

Acceptance criteria digunakan sebagai pedoman pengujian untuk memastikan fitur utama KantinKita memenuhi kebutuhan yang telah ditentukan.
