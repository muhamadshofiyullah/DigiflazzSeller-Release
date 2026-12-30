# Catatan Pembaruan (Changelog Publik) — DigiSeller

## [v2.0.0] — 30 Desember 2026

Pembaruan besar DigiSeller kini hadir jauh lebih ringan, lebih aman, dan lebih praktis dijalankan di server maupun komputer operasional Anda. **Saldo & cara transaksi tidak berubah** — seluruh pengaman anti-transaksi ganda (cek `ref_id` / `tr_id`) tetap aktif penuh sehingga transaksi Anda aman dari potong saldo dobel.

---

### Apa yang Berubah? (Dulu vs Sekarang)

- **Tidak Perlu Install Node.js, Nginx, maupun SQL Server Lagi**:
  - **Dulu**: Untuk menjalankan DigiSeller, admin harus meng-install Node.js, menyiapkan dan merawat Microsoft SQL Server, serta mengatur Nginx jika ingin menampilkan dashboard dengan rapi. Jika SQL Server berat atau bermasalah, transaksi bisa ikut terhambat.
  - **Sekarang**: Seluruh sistem (mesin transaksi, database, dan tampilan dashboard) sudah menyatu dalam **1 file aplikasi** berukuran sekitar **6 MB** dengan pemakaian RAM sangat hemat. Database otomatis tersimpan rapi di file lokal `digiseller.db` — cukup klik dua kali, langsung jalan.

- **Tampilan Desktop App + Tetap Bisa Dibuka dari Browser**:
  - **Dulu**: Aplikasi hanya berjalan di layar hitam (terminal) dan admin harus membuka browser secara manual untuk melihat dashboard.
  - **Sekarang**: Saat file aplikasi dibuka di Windows maupun Ubuntu Desktop, jendela **DigiSeller Admin Suite** langsung muncul seperti aplikasi desktop biasa, dan tetap bisa dibuka lewat browser kapan saja.

- **Port Transaksi & Port Dashboard Kini Terpisah (Keamanan Lebih Ketat)**:
  - **Dulu**: Endpoint transaksi dari luar dan halaman dashboard admin berjalan di 1 port yang sama (`2155`). Ketika port `2155` dibuka ke internet agar Digiflazz bisa mengirim transaksi, halaman dashboard ikut berada di port yang sama.
  - **Sekarang**: Jalur transaksi luar (`2155`) dan jalur dashboard admin (`2156`, default hanya bisa dibuka dari komputer lokal `127.0.0.1`) sudah dipisahkan sepenuhnya. Saat Anda membuka port `2155` untuk Digiflazz/biller, **dashboard admin tetap tertutup rapat dari akses luar**.

- **Whitelist IP Terpisah & Bisa Diatur Langsung dari Dashboard**:
  - **Dulu**: Daftar IP yang diizinkan (seperti IP Digiflazz atau IP biller) harus diubah dari dalam kode program, dan tidak dipisahkan antara akses transaksi dengan akses dashboard.
  - **Sekarang**: Tersedia menu khusus **IP Whitelist** di dashboard dengan 2 tab terpisah (**External API** dan **Internal / Dashboard**). Anda bisa menambah IP biller/Digiflazz, menghapus IP, atau membuka blokir IP yang sempat terkena blokir otomatis 3x langsung dari layar tanpa bongkar kode. Aplikasi juga otomatis mencegah Anda tidak sengaja menghapus IP sendiri di tab dashboard agar tidak terkunci.

- **Pindah Data Pola Balasan Lama Jadi Hitungan Detik**:
  - **Dulu**: Memindahkan atau mencadangkan aturan pembacaan balasan biller (`setJawaban`) harus dilakukan manual lewat SQL Server Management Studio.
  - **Sekarang**: Di halaman Dashboard tersedia tombol **Export JSON**, **Import JSON**, dan **Tarik SQL Server**. Anda bisa langsung menarik seluruh pola balasan dari database SQL Server lama ke versi baru tanpa mengetik ulang. *Proses ini hanya membaca data lama — catatan dan database lama Anda tetap utuh.*

- **Perbaikan Template Produk HP (Payment)**:
  - **Dulu**: Saat membuat aturan baru untuk pembayaran produk **HP (Telepon)**, template otomatis sempat tidak muncul karena salah ketik internal.
  - **Sekarang**: Template otomatis untuk produk HP (Inquiry maupun Payment) langsung muncul normal saat dipilih.

- **Pembersihan Jalur Pembayaran Lama**:
  - Jalur lama `/payment` yang sudah tidak terpakai telah dihapus. Seluruh transaksi pascabayar (cek tagihan, bayar, cek status) kini fokus penuh di jalur resmi `/pascabayar`.

---

### Langkah yang Perlu Dilakukan pada Server yang Sedang Berjalan (Production)

Karena server Anda yang sudah aktif sebelumnya masih memakai file `config.json` versi lama (belum memiliki pengaturan port dashboard terpisah dan lokasi database lokal), lakukan langkah berikut saat beralih ke v2.0.0:

1. **Buka file `config.json`** yang berada di samping file program utama DigiSeller Anda.
2. **Tambahkan 3 baris pengaturan berikut** di dalam kurung kurawal `{ ... }` (pastikan tanda koma `,` di akhir baris sebelumnya tetap rapi):
   ```json
   "adminHost": "127.0.0.1",
   "adminPort": 2156,
   "dbPath": "./digiseller.db",
   ```
3. **Penjelasan singkat pilihan nilai**:
   - `"adminHost": "127.0.0.1"` : dashboard hanya bisa dibuka dari komputer/server ini sendiri *(paling aman)*. Ubah ke `"0.0.0.0"` hanya jika Anda memang ingin membuka dashboard dari komputer lain di jaringan lokal/VPN (lalu daftarkan IP komputer tersebut di menu **IP Whitelist → Internal / Dashboard**).
   - `"adminPort": 2156` : nomor port khusus untuk membuka dashboard admin (terpisah dari `"port": 2155` untuk transaksi luar).
   - `"dbPath": "./digiseller.db"` : lokasi file database lokal baru yang menyimpan transaksi, pola balasan, log inbox/outbox, dan daftar IP whitelist.
4. **Catatan Keamanan (Default Bawaan)**:
   - Jika Anda belum sempat menambahkan 3 baris di atas ke `config.json`, **aplikasi tetap aman dan tidak akan error** — sistem akan otomatis mengisi nilai bawaan (`adminHost: "127.0.0.1"`, `adminPort: 2156`, `dbPath: "./digiseller.db"`) dan menyimpannya ke `config.json` saat aplikasi dijalankan.
5. **Restart Aplikasi**:
   - Setelah menyimpan `config.json`, tutup lalu jalankan ulang file program DigiSeller agar pengaturan baru langsung berlaku.
6. **Tarik Pola Balasan Lama (Sekali Saja)**:
   - Buka dashboard di `http://127.0.0.1:2156`, klik tombol **Tarik SQL Server** di halaman Dashboard, masukkan kredensial SQL Server lama Anda, lalu klik **Mulai Tarik Data** agar semua pola balasan biller langsung aktif di versi baru.
