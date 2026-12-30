# DigiSeller — Panduan Pengguna (Windows & Ubuntu Desktop)

**DigiSeller** adalah aplikasi penghubung transaksi pascabayar (PLN, PDAM, BPJS, Internet, Multifinance, TV, PBB, dll.) antara **Digiflazz** dan **server biller** Anda.

Kini hadir dalam **1 file aplikasi siap pakai** — sangat ringan (sekitar 6 MB, hemat RAM), tampil langsung seperti aplikasi desktop saat dibuka, tetap bisa diakses lewat browser, dan **tidak perlu lagi install Node.js, Nginx, maupun SQL Server**.

> **Jaminan Operasional**: Alur transaksi pascabayar (cek tagihan, bayar tagihan, cek status, serta callback otomatis saat biller terlambat membalas) berjalan persis sama seperti sebelumnya. Proteksi anti-transaksi ganda tetap aktif sehingga **aman dari potong saldo dobel**.

---

## Keunggulan Versi Terbaru

- **Cukup 1 File Program, Langsung Jalan**: Tidak perlu repot install runtime tambahan atau setting Nginx. Klik dua kali file program, jendela dashboard langsung terbuka.
- **Port Transaksi & Port Dashboard Terpisah (Lebih Aman)**:
  - **Port Transaksi Eksternal** (bawaan `2155`) khusus menerima kiriman transaksi dari Digiflazz dan callback dari biller.
  - **Port Dashboard Admin** (bawaan `2156`, hanya lokal `127.0.0.1`) khusus untuk halaman pengaturan Anda. Jadi saat port `2155` dibuka ke internet, **halaman dashboard Anda tetap aman dan tidak ikut terbuka ke publik**.
- **Whitelist IP Terpisah & Bisa Diatur dari Dashboard**: IP yang boleh mengirim transaksi (Digiflazz/biller) dan IP yang boleh membuka dashboard kini dipisahkan dan bisa ditambah/dihapus kapan saja langsung dari menu **IP Whitelist**, tanpa perlu edit kode atau restart.
- **Pindah Data Lama Sangat Mudah**: Sudah tersedia tombol **Tarik SQL Server** dan **Import / Export JSON** di Dashboard untuk memindahkan seluruh pola balasan (*regex*) dari DigiSeller versi lama dalam hitungan detik.
- **100% Bisa Jalan Tanpa Internet untuk Tampilan Dashboard**: Seluruh tampilan dashboard sudah tertanam di dalam aplikasi tanpa bergantung pada server luar.

---

## Cara Menjalankan Aplikasi

### 1. Di Windows (Windows 10 / 11)
1. Unduh file **`digiflazz-seller-api-windows-desktop.exe`** dari halaman **Releases**.
2. Simpan ke folder khusus (misalnya `C:\DigiSeller\`), lalu klik dua kali untuk menjalankan.
3. Saat pertama kali dijalankan, aplikasi otomatis membuat:
   - `config.json` (file pengaturan)
   - `digiseller.db` (database internal otomatis)
   - folder `logs/` (catatan error harian)
4. Jika lisensi belum terdaftar, akan muncul jendela berisi **Software ID** beserta tombol **Copy** — kirimkan kode tersebut untuk aktivasi lisensi, lalu buka ulang aplikasi.
5. Jika lisensi sudah aktif, jendela **DigiSeller Admin Suite** langsung terbuka. Anda juga bisa membukanya lewat browser di alamat `http://127.0.0.1:2156`.

*(Catatan: Menutup jendela aplikasi dengan tombol `X` akan mematikan layanan secara bersih. Jika Anda ingin menjalankan di background tanpa jendela desktop, jalankan lewat Command Prompt/PowerShell dengan perintah `digiflazz-seller-api-windows-desktop.exe --headless`.)*

### 2. Di Ubuntu Desktop (Ubuntu 22.04 / 24.04)
1. Unduh file **`digiflazz-seller-api-ubuntu-desktop`** dari halaman **Releases**.
2. Pastikan komponen tampilan bawaan sudah terpasang (cukup sekali saja):
   ```bash
   sudo apt update && sudo apt install -y libwebkit2gtk-4.1-0
   ```
3. Beri izin jalankan lalu buka aplikasinya:
   ```bash
   chmod +x digiflazz-seller-api-ubuntu-desktop
   ./digiflazz-seller-api-ubuntu-desktop
   ```
*(Untuk Ubuntu Server tanpa layar/GUI, gunakan file **`digiflazz-seller-api-ubuntu-headless`** dari halaman Releases.)*

---

## Pengaturan Koneksi (Menu Settings — Tanpa `config.json`)

Mulai versi **v2.1.0**, Anda **tidak perlu lagi mengedit file `config.json`**. Seluruh pengaturan tersimpan otomatis di dalam database internal `digiseller.db` dan dapat diatur langsung dari dashboard:

1. Buka aplikasi DigiSeller (atau buka `http://127.0.0.1:2156` di browser).
2. Masuk ke menu **Settings**.
3. Pilih format koneksi supplier Anda:
   - **TigaPutri (Default)**: isi Base URL, Kode Reseller, PIN, Password, dan Prefix Inquiry/Payment.
   - **Atrilinks (`/h2h/trx/json`)**: isi Base URL Atrilinks, User ID, PIN, Password, pilih Jenis Trx Inquiry (bawaan `3 - Cek PPOB`) & Jenis Trx Payment (bawaan `4 - Bayar Tagihan`), serta isi **URL Callback Biller (`urlcallback`)**.
4. Isi kredensial Digiflazz (`Username`, `API Key`, `Admin`, `Fee`), lalu klik **Simpan Pengaturan**. Perubahan langsung aktif tanpa restart *(kecuali jika Anda mengubah nomor Port atau Log Level)*.

*(Jika Anda beralih dari versi lama yang masih memiliki file `config.json`, sistem otomatis menyalin pengaturan lama Anda ke database saat pertama kali dijalankan.)*

---

## Cara Memindahkan Data Pola Balasan dari Versi Lama

Anda **tidak perlu mengetik ulang** aturan balasan biller yang sudah susah payah dibuat sebelumnya:
1. Buka Dashboard DigiSeller yang baru.
2. Klik tombol **Tarik SQL Server** di kanan atas tabel.
3. Masukkan alamat server, username, password, dan nama database SQL Server lama Anda (misal `digiseller`), lalu klik **Mulai Tarik Data**.
4. Seluruh pola balasan Anda otomatis tersalin rapi ke aplikasi baru. *(Catatan: Proses ini hanya membaca data dari SQL Server lama — tidak mengubah atau menghapus data lama Anda.)*

---

## Daftar Menu di Dashboard

- **Dashboard**: Ringkasan jumlah pola balasan, pencarian cepat, Export/Import JSON, dan Tarik Data dari SQL Server lama.
- **Add Data**: Tambah atau ubah pola balasan biller lengkap dengan template otomatis untuk 10 kategori produk pascabayar.
- **Regex Test**: Uji pola pembacaan balasan biller secara langsung sebelum disimpan.
- **Response Test**: Simulasi hasil balasan akhir yang akan diterima Digiflazz.
- **Inbox / Outbox**: Pantau seluruh lalu lintas permintaan dan balasan (Digiflazz & Biller) lengkap dengan filter tanggal, pencarian, auto-refresh 5 detik, dan tombol salin data. *(Hanya menampilkan catatan, tidak menyentuh transaksi/saldo.)*
- **IP Whitelist**: Kelola daftar IP yang diizinkan untuk **External API** dan **Internal Dashboard** secara terpisah, serta membuka blokir IP bila diperlukan.
- **API Docs**: Panduan ringkas alamat endpoint dan contoh format transaksi.
