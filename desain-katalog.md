# Desain Tampilan Katalog Produk Furnitur dan Dekorasi Rumah

Dokumen ini merancang tampilan katalog untuk pelanggan toko furnitur dan dekorasi rumah yang mayoritas mengakses lewat HP. Seluruh komponen disusun hanya dari lima data yang tersedia per produk (`thumbnail`, `title`, `category`, `price`, `stock`), mengutamakan teks yang mudah dibaca, tombol yang mudah ditekan di layar sentuh, serta selaras dengan identitas visual pada `index.html`.

---

## 1. Urutan Informasi di Kartu Produk

Setiap kartu menampilkan informasi dari atas ke bawah sesuai tingkat kepentingan bagi pelanggan saat memilih barang:

1. **Foto Produk (`thumbnail`)**
   - **Posisi:** Paling atas kartu, memenuhi lebar kartu dengan rasio seragam (misalnya kotak 1:1 atau 4:3) agar deretan kartu rapi.
   - **Alasan:** Pembeli furnitur dan dekorasi rumah menilai kesesuaian bentuk, warna, dan gaya ruangan secara visual terlebih dahulu sebelum membaca detail lainnya.
2. **Nama Produk (`title`)**
   - **Posisi:** Tepat di bawah foto dengan ukuran teks jelas (16–18 px, tebal sedang, maksimal 2 baris).
   - **Alasan:** Setelah tertarik melihat foto, pelanggan langsung memastikan nama dan jenis barang yang ditawarkan.
3. **Harga (`price`)**
   - **Posisi:** Tepat di bawah nama produk dengan ukuran tebal dan kontras paling kuat di area teks.
   - **Alasan:** Harga adalah penyaring keputusan tercepat bagi pelanggan di HP agar segera tahu apakah produk sesuai anggaran.
4. **Kategori (`category`)**
   - **Posisi:** Di bawah harga dalam bentuk label pil kecil yang ringkas.
   - **Alasan:** Membantu pelanggan mengenali kelompok produk (misalnya furnitur atau dekorasi) saat memindai daftar, tanpa merebut perhatian dari foto, nama, dan harga.
5. **Ketersediaan Stok (`stock`)**
   - **Posisi:** Di bagian bawah kartu sebagai baris status singkat (misalnya jumlah tersedia, peringatan jika stok tinggal sedikit, atau tanda habis jika bernilai 0). Jika ada tombol lihat detail atau pilih produk di dasar kartu, tingginya dibuat minimal 44 px agar mudah ditekan ibu jari.
   - **Alasan:** Pelanggan membutuhkan kepastian stok sebelum memutuskan membeli, tetapi status ini berfungsi sebagai penguat keputusan akhir setelah mereka tertarik pada model dan harganya.

---

## 2. Letak Pencarian dan Filter

- **Kotak Pencarian:** Diletakkan di bagian paling atas area katalog (tepat di bawah header halaman) dan tetap menempel di atas layar saat halaman digulir di HP, dengan tinggi kotak minimal 44–48 px dan ukuran teks minimal 16 px.
  - **Alasan:** Pengunjung di HP sering mencari barang spesifik secara langsung; posisi menempel memudahkan pencarian ulang tanpa perlu menggulir kembali ke atas, dan ukuran teks minimal 16 px mencegah layar HP melakukan perbesaran otomatis saat mengetik.
- **Filter Kategori (`category`) dan Ketersediaan (`stock`):** Diletakkan tepat di bawah kotak pencarian dalam bentuk deretan tombol pil yang bisa digeser ke samping di HP dan berjajar rapi ke baris berikutnya di desktop. Setiap tombol pil dibuat setinggi minimal 44 px dengan jarak antar-tombol minimal 8 px.
  - **Alasan:** Di layar HP yang sempit, panel filter di sisi kiri akan memakan ruang atau tersembunyi di balik menu tambahan. Deretan tombol pil tepat di bawah pencarian lebih cepat terlihat, mudah dijangkau satu tangan, dan mencegah salah sentuh.

---

## 3. Jumlah Kolom di HP dan di Desktop

- **Tampilan HP (layar di bawah 640 px): 1 kolom**
  - **Alasan:** Satu kolom memberi ruang lebar penuh bagi foto furnitur agar detailnya terlihat jelas, teks nama dan harga cukup besar untuk dibaca nyaman tanpa terpotong, serta tombol di dalam kartu cukup lebar untuk ditekan tanpa salah ketuk.
- **Tampilan Tablet (layar 640–1023 px): 2 kolom**
  - **Alasan:** Memanfaatkan lebar layar menengah untuk membandingkan dua produk berdampingan tanpa mengorbankan ukuran gambar dan keterbacaan teks.
- **Tampilan Desktop (layar 1024 px ke atas): 3 kolom** (dalam area konten maksimal sekitar 980 px, selaras dengan tata letak pada `index.html`)
  - **Alasan:** Pada lebar desktop, 3 kolom menjaga ukuran tiap kartu tetap lega (sekitar 300 px per kartu dengan jarak antar-kartu 18 px) sehingga halaman terasa terstruktur dan tidak penuh sesak.

---

## 4. Warna dan Font (Senada dengan `index.html`)

### Pilihan Font
- **Font Judul & Harga (`title`, `price`, judul bagian):** Bricolage Grotesque (cadangan: Arial, sans-serif), ketebalan 500 hingga 800.
  - **Alasan:** Memberi karakter tegas dan modern yang sama dengan judul di `index.html`, sekaligus membuat nama produk dan harga cepat tertangkap mata.
- **Font Teks Pendukung & Kontrol (`category`, `stock`, kolom pencarian, tombol filter):** Figtree (cadangan: Arial, sans-serif), ketebalan 400 hingga 600, ukuran minimal 14–16 px dengan jarak antar-baris longgar (sekitar 1,65).
  - **Alasan:** Figtree memiliki bentuk huruf terbuka yang sangat jelas dibaca di layar HP berukuran kecil dan menjaga kesatuan visual dengan `index.html`.

### Palet Warna Mode Terang (Utama)

| Peran Elemen | Kode Hex | Alasan Penggunaan |
| :--- | :--- | :--- |
| Latar belakang halaman | `#f3f6f7` | Abu-abu kebiruan lembut yang ringan di mata dan sama dengan latar utama `index.html`. |
| Permukaan kartu & kotak pencarian | `#ffffff` | Putih bersih agar foto produk furnitur dan dekorasi tampil menonjol dan akurat warnanya. |
| Garis batas kartu & kotak input | `#d6e0e3` | Pembatas halus yang memisahkan kartu dan bidang pencarian tanpa terasa berat. |
| Teks utama (`title`, `price`) | `#10222b` | Kontras sangat tinggi di atas latar putih sehingga tetap jelas dibaca di HP meski di luar ruangan. |
| Teks sekunder (`stock`, teks petunjuk) | `#55686f` | Membedakan informasi pendukung dari judul dan harga sambil tetap nyaman dibaca. |
| Warna aksen utama (tombol & filter aktif) | `#0a8fb5` | Biru teal utama dari `index.html` untuk menandai aksi utama secara konsisten. |
| Teks di atas warna aksen | `#ffffff` | Memberi kontras terang di atas tombol berwarna `#0a8fb5`. |
| Latar label kategori & filter pasif | `#def1f7` | Biru muda lembut untuk membedakan chip `category` dan tombol filter tanpa mengganggu gambar. |
| Teks di atas label kategori & filter pasif | `#064e63` | Kontras gelap yang tajam dan serasi di atas chip `#def1f7`. |
| Penanda fokus & sorotan khusus | `#ffc83d` | Kuning hangat dari `index.html` untuk garis fokus aksesibilitas atau sorotan stok terbatas. |
| Latar header / spanduk atas katalog | `#08414f` | Biru tua yang memberi bingkai pembuka tegas seperti bagian atas `index.html`. |

### Palet Warna Mode Gelap (Pendukung, jika tema gelap diaktifkan)

| Peran Elemen | Kode Hex | Alasan Penggunaan |
| :--- | :--- | :--- |
| Latar belakang halaman | `#0e1a22` | Gelap kebiruan nyaman untuk penggunaan HP di malam hari, senada dengan mode gelap `index.html`. |
| Permukaan kartu & kotak pencarian | `#152630` | Sedikit lebih terang dari latar halaman agar batas kartu tetap terlihat jelas. |
| Garis batas kartu & kotak input | `#25404d` | Memberi pemisah antar-elemen yang rapi tanpa menyilaukan mata. |
| Teks utama (`title`, `price`) | `#e8f1f4` | Putih kebiruan lembut agar kontras tetap tinggi tanpa efek silau berlebihan. |
| Teks sekunder (`stock`, teks petunjuk) | `#9bb0b8` | Menjaga hierarki informasi pendukung di mode gelap. |
| Warna aksen utama (tombol & filter aktif) | `#3cc3e8` | Biru cerah dengan kontras baik di atas permukaan gelap, dipasangkan dengan teks `#072029`. |
| Latar & teks label kategori | `#1d3a47` / `#bfe9f6` | Menjaga tampilan chip `category` tetap lembut namun jelas terbaca di mode gelap. |
| Latar header / spanduk atas | `#0a2230` | Menjaga keselarasan transisi antara bagian kepala halaman dan daftar produk. |

---

## 5. Standar Keterbacaan dan Kenyamanan Sentuh di HP

- **Area sentuh minimum:** Semua elemen interaktif (kotak pencarian, pil filter, dan tombol di kartu) memiliki tinggi minimal 44 px serta jarak antar-tombol minimal 8 px agar mudah ditekan ibu jari tanpa salah pencet.
- **Ukuran huruf aman:** Teks di kartu tidak ada yang lebih kecil dari 14 px; nama produk minimal 16 px dan harga minimal 18 px agar langsung terbaca sekilas.
- **Ruang napas kartu:** Jarak dalam kartu minimal 16–20 px dan jarak antar-kartu 16–18 px agar tampilan tetap bersih dan tidak melelahkan mata saat menggulir di HP.

---

## 6. Tampilan dan Kalimat untuk Berbagai Kondisi

Bagian ini menjelaskan apa yang dilihat pelanggan dan langkah lanjutan yang bisa mereka lakukan pada kondisi khusus, menggunakan bahasa sehari-hari yang jelas serta tetap menjaga kenyamanan sentuh di HP.

### 1. Produk Sedang Dimuat

- **Apa yang dilihat pelanggan:**
  - Di atas area daftar muncul tulisan singkat berwarna `#55686f`.
  - Di bawahnya tampil beberapa bingkai kartu tiruan berlatar `#ffffff` dengan kotak-kotak abu-abu lembut (`#d6e0e3`) yang berkedip pelan di posisi foto, judul, dan harga, mengikuti jumlah kolom layar (1 kolom di HP, 3 kolom di desktop).
- **Kalimat yang ditampilkan:**
  - *"Sedang menyiapkan daftar furnitur dan dekorasi untuk Anda..."*
- **Apa yang bisa dilakukan pelanggan berikutnya:**
  - Pelanggan cukup menunggu sejenak hingga produk tampil tanpa merasa halaman macet, atau sudah bisa mengetik nama barang yang dicari di kotak pencarian di bagian atas.

### 2. Gagal Memuat Produk

- **Apa yang dilihat pelanggan:**
  - Di tengah area katalog muncul kotak pemberitahuan berlatar `#ffffff` dengan garis tepi `#d6e0e3`, ikon pemberitahuan sederhana berwarna `#ffc83d` atau `#0a8fb5`, judul, penjelasan singkat, serta satu tombol besar berwarna `#0a8fb5` dengan teks `#ffffff` setinggi minimal 44 px.
- **Kalimat yang ditampilkan:**
  - **Judul:** *"Daftar produk belum bisa ditampilkan"*
  - **Penjelasan:** *"Sepertinya koneksi internet sedang kurang stabil atau ada gangguan sementara. Silakan coba muat ulang sebentar lagi."*
  - **Teks tombol:** *"Coba Muat Ulang"*
- **Apa yang bisa dilakukan pelanggan berikutnya:**
  - Pelanggan dapat langsung menekan tombol **"Coba Muat Ulang"** dengan ibu jari untuk mengambil ulang daftar produk, atau memeriksa sambungan internet di HP mereka terlebih dahulu sebelum mencoba kembali.

### 3. Hasil Pencarian Kosong

- **Apa yang dilihat pelanggan:**
  - Di area katalog muncul kotak pesan berlatar `#ffffff` dengan ikon kaca pembesar berwarna `#55686f`, pesan yang jelas, saran langkah berikutnya, dan dua tombol besar setinggi minimal 44 px yang disusun bertumpuk ke bawah di HP agar mudah ditekan.
- **Kalimat yang ditampilkan:**
  - **Judul:** *"Produk yang Anda cari belum ditemukan"*
  - **Penjelasan:** *"Coba gunakan kata yang lebih umum, periksa kembali ejaan Anda, atau lihat semua kategori yang tersedia."*
  - **Tombol utama (latar `#0a8fb5`, teks `#ffffff`):** *"Tampilkan Semua Produk"*
  - **Tombol kedua (latar `#def1f7`, teks `#064e63`):** *"Hapus Kata Pencarian"*
- **Apa yang bisa dilakukan pelanggan berikutnya:**
  - Pelanggan dapat menekan **"Tampilkan Semua Produk"** untuk membuka kembali seluruh pilihan barang, menekan **"Hapus Kata Pencarian"** untuk mengetik kata kunci baru, atau langsung memilih kategori lain pada deretan tombol pilihan di atas.

### 4. Stok Habis

- **Apa yang dilihat pelanggan:**
  - Kartu produk tetap ditampilkan agar pelanggan mengetahui toko menyediakan barang tersebut, tetapi tampilan fotonya sedikit diredupkan.
  - Pada bagian atas foto atau baris status terbawah muncul label penanda berlatar `#d6e0e3` dengan teks `#10222b` (atau teks `#55686f`), sementara tombol beli/pilih tidak ditampilkan aktif agar tidak mengecoh.
- **Kalimat yang ditampilkan:**
  - **Label penanda:** *"Stok Habis"*
  - **Keterangan stok:** *"Saat ini belum tersedia"*
  - **Pilihan lanjutan (tombol atau tautan tinggi minimal 44 px):** *"Lihat Produk Sejenis"*
- **Apa yang bisa dilakukan pelanggan berikutnya:**
  - Pelanggan langsung tahu barang tidak bisa dibeli saat ini tanpa harus membuka rinciannya satu per satu, lalu dapat menekan **"Lihat Produk Sejenis"** (atau memilih label kategori pada kartu) untuk melihat furnitur atau dekorasi lain yang masih tersedia.

### 5. Foto Produk Tidak Muncul

- **Apa yang dilihat pelanggan:**
  - Kotak foto di bagian atas kartu tidak dibiarkan kosong atau menampilkan lambang gambar rusak. Sebagai gantinya, muncul bidang rapi berlatar `#def1f7` (atau `#1d3a47` di mode gelap) dengan ikon perabot sederhana dan tulisan pendek di tengahnya berwarna `#064e63` (atau `#bfe9f6` di mode gelap).
  - Nama produk, harga, kategori, dan status stok tetap tampil lengkap seperti biasa di bawahnya.
- **Kalimat yang ditampilkan:**
  - **Di dalam kotak foto pengganti:** *"Foto produk sedang diperbarui"*
- **Apa yang bisa dilakukan pelanggan berikutnya:**
  - Pelanggan tetap dapat membaca nama barang, memeriksa kisaran harga, memastikan kategori serta ketersediaan stoknya, lalu menekan kartu jika ingin melihat keterangan lebih lanjut atau melanjutkan memilih produk lain yang fotonya sudah tersedia.
