# Catatan Pembaruan (Changelog Publik) — DigiSeller

## [v2.1.3] — 30 Desember 2026

Pembaruan ini mengubah jendela desktop menjadi **Native 2D murni** (tanpa WebView dan tanpa driver OpenGL/GPU), sehingga pemakaian RAM turun sangat drastis ke kisaran **~15–35 MB** baik di **Windows** maupun **Ubuntu Desktop**, lengkap dengan **icon khusus DigiSeller** dan ukuran jendela yang lebih ringkas.

### Apa yang Berubah? (Dulu vs Sekarang)

- **RAM Super Hemat (~15–35 MB) di Windows & Ubuntu Desktop**:
  - **Dulu**: Tampilan desktop masih memuat mesin grafis OpenGL/Mesa yang memakan ~80–125 MB RAM.
  - **Sekarang**: Tampilan desktop digambar secara Native 2D murni (Win32 GDI di Windows, X11 2D di Ubuntu) sehingga sangat ringan dan responsif — seluruh fitur **Console Log Live (Request/Response IN & OUT)**, **Form Settings**, serta tombol **Buka Dashboard** tetap tersedia penuh, dan Dashboard Web tetap 100% bisa diakses dari browser.

- **Icon Resmi DigiSeller & Ukuran Jendela Lebih Ringkas**:
  - **Sekarang**: File `.exe`, jendela desktop, taskbar, dan tab browser sudah menampilkan icon khusus **DigiSeller (DS)** bernuansa biru & oranye, dengan ukuran awal jendela yang lebih ringkas (`780×480`).

*Tidak ada perubahan konfigurasi manual yang diperlukan — cukup ganti file aplikasi lalu jalankan kembali.*

---

## [v2.1.2] — 30 Desember 2026

Pembaruan ini mengoptimalkan pemakaian memori (RAM) versi Desktop secara drastis — **turun dari ~200 MB menjadi hanya ~20–35 MB** — serta tidak lagi membutuhkan install `libwebkit2gtk` di Ubuntu Desktop. Seluruh Dashboard Web tetap 100% bisa dibuka dari browser seperti biasa, dan saldo serta alur transaksi tidak berubah.

### Apa yang Berubah? (Dulu vs Sekarang)

- **Jendela Desktop Jauh Lebih Ringan (~20–35 MB RAM) & Tanpa WebKit di Ubuntu**:
  - **Dulu**: Jendela desktop membuka mesin browser internal (WebView2 / WebKitGTK) sehingga memakan RAM hampir 200 MB, dan di Ubuntu Desktop pengguna harus meng-install paket `libwebkit2gtk-4.1-0` terlebih dahulu.
  - **Sekarang**: Jendela desktop dibangun menggunakan tampilan native yang sangat ringan (~20–35 MB RAM) dan langsung jalan di Windows maupun Ubuntu Desktop tanpa perlu install WebKit lagi. Untuk halaman manajemen lengkap (Regex, Test Transaksi, IP Whitelist, Inbox/Outbox), cukup klik tombol **Buka Dashboard di Browser** di pojok kanan atas.

- **Live Console Log & Form Settings Langsung di Jendela Desktop**:
  - **Sekarang**: Begitu aplikasi dibuka, jendela desktop langsung menampilkan **Console Log Real-Time** untuk seluruh **Request IN/OUT** dan **Response IN/OUT** (lengkap dengan filter cepat, pencarian, tombol Pause, Copy All, Clear, dan klik baris untuk melihat isi pesan lengkap), serta tab **Settings** untuk mengatur koneksi supplier (**TigaPutri** / **Atrilinks**), Digiflazz, dan port langsung dari jendela desktop.

*Tidak ada perubahan konfigurasi manual yang diperlukan — cukup ganti file aplikasi lalu jalankan kembali.*

---

## [v2.1.1] — 30 Desember 2026

Pembaruan ini menambahkan **Transaction Tester** untuk menguji transaksi langsung ke SW Supplier dari dashboard serta **Live Stream Log** untuk memantau lalu lintas pesan masuk/keluar secara real-time. Saldo & cara kerja transaksi produksi tetap aman seperti biasa.

### Apa yang Berubah? (Dulu vs Sekarang)

- **Transaction Tester & Pantau Live Log (Real-Time)**:
  - **Dulu**: Untuk mengetes apakah koneksi ke SW Supplier sudah jalan dan balasan terbaca benar, admin harus menunggu transaksi sungguhan dari Digiflazz lalu me-refresh halaman log secara manual.
  - **Sekarang**: Tersedia menu **Transaction Test** untuk menyimulasikan transaksi penuh seperti dari Digiflazz (`inq-pasca`, `pay-pasca`, `checkstatus`) langsung ke SW Supplier aktif, lengkap dengan panel **Live Stream** (tersedia di Transaction Test maupun tab **Live Stream** di menu **Inbox / Outbox**) yang menampilkan lalu lintas **Request IN/OUT** dan **Response IN/OUT** seketika secara real-time tanpa perlu refresh. *(Terdapat dialog konfirmasi khusus sebelum mengirim `pay-pasca` agar aman dari ketidaksengajaan potong saldo.)*

*Tidak ada perubahan konfigurasi manual yang diperlukan pada server yang sudah menjalankan v2.1.0 — cukup ganti file aplikasi lalu jalankan kembali.*

---

## [v2.1.0] — 30 Desember 2026

Pembaruan ini menambah dukungan koneksi ke supplier **Atrilinks** serta memindahkan seluruh pengaturan koneksi ke halaman **Settings** di dalam aplikasi — **tidak perlu lagi mengedit file `config.json` secara manual**. Saldo & pengaman anti-transaksi ganda tetap bekerja seperti biasa.

### Apa yang Berubah? (Dulu vs Sekarang)

- **Dukungan Format Supplier Atrilinks (`/h2h/trx/json`)**:
  - **Dulu**: DigiSeller hanya mendukung pengiriman transaksi ke server biller berformat **TigaPutri**.
  - **Sekarang**: Anda dapat memilih format koneksi supplier antara **TigaPutri (bawaan)** atau **Atrilinks (`/h2h/trx/json`)** langsung dari menu **Settings**. Untuk Atrilinks, jenis transaksi Inquiry & Payment (`jenistrx`) dapat diatur sesuai kebutuhan, kode bayar (`kodebayar`) dari hasil cek tagihan otomatis tersimpan dan ikut dikirim saat pembayaran, dan bila Atrilinks membalas `pending`, DigiSeller langsung mengembalikan status `menunggu (RC 05)` ke Digiflazz lalu meneruskan hasil akhir saat callback masuk.

- **Semua Pengaturan Disimpan di Database & Bisa Diubah dari Dashboard**:
  - **Dulu**: Mengubah alamat biller, PIN, password, prefix produk, atau API Key Digiflazz mengharuskan admin membuka file `config.json` secara manual lalu me-restart aplikasi.
  - **Sekarang**: File `config.json` tidak lagi digunakan. Seluruh pengaturan tersimpan rapi di dalam database internal (`digiseller.db`) dan dapat diubah lewat menu **Settings** di dashboard. Perubahan koneksi supplier, biaya admin/fee, dan kredensial Digiflazz **langsung aktif seketika tanpa perlu restart aplikasi** *(hanya perubahan nomor Port dan Log Level yang memerlukan restart)*.

### Langkah yang Perlu Dilakukan pada Server yang Sedang Berjalan (Production)

1. Jika sebelumnya Anda sudah memiliki file `config.json` di samping file program, **Anda tidak perlu mengetik ulang pengaturan** — saat v2.1.0 dijalankan pertama kali, seluruh isi `config.json` lama akan otomatis disalin sekali ke dalam database `digiseller.db`.
2. Setelah masuk ke dashboard (`http://127.0.0.1:2156`), buka menu **Settings** untuk memastikan pengaturan koneksi supplier (**TigaPutri** atau **Atrilinks**) sudah sesuai, lalu klik **Simpan Pengaturan**.
3. Jika Anda menggunakan **Atrilinks**, isi kolom **URL Callback Biller (`urlcallback`)** dengan alamat publik endpoint `/api/callback` Anda (misal `https://domain-anda.com:2155/api/callback`) dan pastikan IP server Atrilinks sudah didaftarkan di menu **IP Whitelist → External API**.

---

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
