# Rencana Penyesuaian Katalog Furnitur & Dekorasi Rumah

Dokumen ini disusun sebagai panduan bertahap bagi pemula untuk menyesuaikan `katalog.html` (berbasis React dan struktur awal DummyJSON dalam satu file HTML) menjadi katalog daring sederhana untuk toko furnitur dan dekorasi rumah, tanpa fitur login, keranjang belanja, maupun pembayaran daring.

---

## 1. Masalah Pelanggan

Pelanggan yang sedang menata rumah, kos, atau apartemen kesulitan menemukan dan membandingkan furnitur serta dekorasi berdasarkan jenis barang dan harga karena toko masih mengirimkan foto produk satu per satu lewat WhatsApp.

---

## 2. Fitur dan Alasan Tiap Fitur

1. **Daftar Produk**
   - **Alasan:** Menggantikan kebiasaan mengirim foto satu per satu lewat chat. Pelanggan dapat melihat seluruh pilihan furnitur dan dekorasi lengkap dengan foto, nama, jenis barang, dan harga dalam satu halaman yang rapi.
2. **Pencarian**
   - **Alasan:** Membantu pelanggan yang sudah tahu barang apa yang ingin dibeli (misalnya meja belajar, rak sepatu, atau lampu meja) agar langsung menemukannya tanpa harus menggulir seluruh daftar atau bertanya lagi ke admin.
3. **Filter (Jenis Barang dan Harga)**
   - **Alasan:** Menjawab kebiasaan utama pelanggan yang menata rumah, kos, atau apartemen—yaitu mencari barang sesuai kebutuhan jenis furnitur/dekorasi dan menyesuaikan pilihan dengan anggaran belanja mereka.
4. **Tombol Pesan WhatsApp**
   - **Alasan:** Menjaga alur transaksi tetap sederhana dan akrab bagi pelanggan maupun pemilik UMKM. Setelah cocok dengan produk di katalog, pelanggan langsung terhubung ke WhatsApp toko dengan informasi produk yang sudah jelas, tanpa perlu sistem keranjang atau pembayaran yang rumit.
5. **Satu Keputusan Bisnis Terpilih**
   - **Alasan:** Memberikan kejelasan tambahan yang paling penting bagi operasional toko (dipilih pada bagian 4), agar percakapan di WhatsApp menjadi lebih cepat berujung transaksi dan tetap mudah dikelola oleh pemula dalam satu file HTML.

---

## 3. Urutan Pengerjaan (Satu Fitur per Langkah)

Urutan ini dirancang agar pemula dapat mengerjakan satu bagian hingga berjalan baik sebelum lanjut ke bagian berikutnya, semuanya di dalam satu file `katalog.html`.

1. **Langkah 1 — Daftar Produk**
   Menyesuaikan tampilan daftar produk yang sudah ada agar menampilkan informasi utama toko furnitur dan dekorasi (foto produk, nama produk, jenis barang, dan harga) dengan data produk milik toko sebagai pengganti data contoh awal. Pastikan halaman tampil rapi baik di layar HP maupun komputer.
2. **Langkah 2 — Pencarian**
   Menambahkan kotak pencarian di bagian atas katalog agar daftar produk otomatis tersaring mengikuti kata kunci yang diketik pelanggan. Uji coba dengan beberapa nama barang untuk memastikan pencarian bekerja lancar dan menampilkan keterangan yang jelas jika barang tidak ditemukan.
3. **Langkah 3 — Filter**
   Menambahkan pilihan filter berdasarkan jenis barang (kategori furnitur dan dekorasi) serta rentang harga. Pastikan filter dapat digunakan bersamaan dengan kotak pencarian tanpa menimbulkan bentrok hasil tampilan.
4. **Langkah 4 — Tombol Pesan WhatsApp**
   Menambahkan tombol pesan pada setiap produk yang langsung membuka aplikasi WhatsApp menuju nomor toko, lengkap dengan teks pesan otomatis berisi nama dan harga produk yang diklik agar admin langsung tahu barang mana yang ditanyakan.
5. **Langkah 5 — Penerapan Satu Keputusan Bisnis**
   Menerapkan satu keputusan bisnis yang Anda pilih dari bagian 4 ke dalam tampilan atau informasi produk, lalu melakukan uji coba menyeluruh mulai dari membuka katalog, mencari barang, menyaring harga, hingga menekan tombol WhatsApp dari ponsel.

---

## 4. Tiga Pilihan Keputusan Bisnis

Untuk melengkapi empat fitur utama di atas tanpa menambah kerumitan teknis, silakan pilih **satu** keputusan bisnis berikut yang paling sesuai dengan kondisi toko Anda saat ini:

### Pilihan 1: Menampilkan Harga Pasti Secara Terbuka (dengan Catatan Ongkir Dibahas di WhatsApp)
Setiap produk menampilkan nominal harga jual pasti, disertai keterangan singkat bahwa pengiriman atau perakitan dikonfirmasi lewat WhatsApp.
- **Kelebihan:**
  - Pelanggan kos dan apartemen yang memiliki anggaran ketat bisa langsung menyaring dan memutuskan sebelum menghubungi admin.
  - Pesan WhatsApp yang masuk lebih siap beli sehingga menghemat waktu admin membalas pertanyaan seputar harga dasar.
- **Kekurangan:**
  - Pesaing lebih mudah melihat dan membandingkan harga toko Anda.
  - Jika harga bahan baku atau promo sering berubah, pemilik toko harus rutin memperbarui angka harga di dalam file katalog.

### Pilihan 2: Menampilkan Status Ketersediaan Barang (Siap Kirim atau Pre-Order)
Setiap produk diberi tanda status apakah barang tersedia siap kirim atau harus dibuat terlebih dahulu dengan estimasi waktu tertentu.
- **Kelebihan:**
  - Mengurangi kekecewaan pelanggan yang butuh barang cepat (misalnya baru pindah kos atau apartemen) dan memangkas pertanyaan berulang soal stok di WhatsApp.
  - Membantu menjaga kepercayaan pelanggan karena ekspektasi waktu kirim sudah jelas sejak awal.
- **Kekurangan:**
  - Menuntut kedisiplinan pemilik toko untuk rajin mengubah status di dalam file HTML setiap kali stok habis atau antrean produksi berubah.
  - Jika lupa diperbarui, pelanggan bisa kecewa karena di katalog tertulis siap kirim tetapi di chat ternyata kosong.

### Pilihan 3: Menambahkan Penanda Kecocokan Tipe Hunian (Kos, Apartemen, atau Rumah)
Setiap produk dilengkapi label atau penanda ruangan/hunian yang paling cocok (misalnya ringkas untuk kos, pas untuk apartemen, atau ukuran keluarga untuk rumah).
- **Kelebihan:**
  - Membantu pelanggan yang bingung memperkirakan kecocokan ukuran atau fungsi barang dengan huniannya tanpa harus bertanya panjang lebar di chat.
  - Menjadi nilai pembeda dibanding toko furnitur umum karena terasa lebih memahami kebutuhan pelanggan yang sedang menata tempat tinggalnya.
- **Kekurangan:**
  - Pemilik toko perlu meluangkan waktu di awal untuk menentukan label hunian yang tepat bagi setiap produk.
  - Ada kemungkinan pelanggan melewatkan produk yang sebenarnya mereka butuhkan hanya karena label huniannya berbeda dengan tempat tinggal mereka saat ini.
