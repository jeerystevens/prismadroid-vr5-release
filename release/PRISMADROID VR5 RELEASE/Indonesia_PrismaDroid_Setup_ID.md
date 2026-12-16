# WAJIB DIBACA --- Panduan Setup PrismaDroid 6.2.17

**Bahasa: Indonesia**\
**Dokumen:** Setup akun lokal, aktivasi floating windows, dan Opsi
Pengembang

> Panduan ini ditulis untuk PrismaDroid 6.2.17. Nama menu Android dapat
> sedikit berbeda menurut merek/versi ROM. Ikuti wizard dan status yang
> ditampilkan PrismaDroid; jangan mengubah opsi sistem lain yang tidak
> disebutkan di panduan ini.

## 1. Sebelum mulai

-   Pastikan PrismaDroid terpasang dan dapat dibuka.
-   Untuk floating windows, perangkat harus menjalankan **Android 10
    atau lebih baru**.
-   Siapkan koneksi Wi-Fi untuk mengaktifkan Shizuku melalui Wireless
    debugging.
-   Pasang aplikasi **Shizuku** dari sumber resminya:
    https://shizuku.rikka.app/
-   Aktifkan Wi-Fi dan jangan gunakan jaringan publik yang tidak
    tepercaya saat melakukan pairing.
-   Simpan password akun lokal dengan aman.

## 2. Setup akun lokal PrismaDroid

Saat pertama kali membuka PrismaDroid, ikuti setup/welcome wizard.

### Langkah 1 --- Informasi akun

Isi kolom berikut:

-   **Full name / Nama lengkap:** nama tampilan pengguna.
-   **Username / Nama pengguna:** 2--24 karakter; hanya huruf Inggris,
    angka, titik (`.`), tanda hubung (`-`) atau garis bawah (`_`).
-   **Password / Kata sandi:** minimal 4 karakter.
-   **Confirm password / Konfirmasi kata sandi:** masukkan password yang
    sama.

Jika username atau password tidak memenuhi ketentuan, wizard akan
menampilkan pesan dan meminta perbaikan.

### Langkah 2 --- PIN (opsional)

-   PIN dapat dilewati.
-   Jika ingin memakai PIN, masukkan 4--8 digit angka lalu konfirmasi.
-   Setelah lima percobaan PIN yang salah, desktop menerapkan jeda
    sebelum percobaan berikutnya.

### Langkah 3 --- Personalisasi

Pilih tema, aksen, bahasa/region, keyboard, nama perangkat, serta
preferensi yang tersedia. Pengaturan ini dapat diubah lagi dari
Settings.

### Langkah 4 --- Selesaikan setup

Tekan tombol berikutnya hingga layar persiapan selesai. Jangan tutup
aplikasi saat layar **Just a moment / Sedang menyiapkan** berjalan.

PrismaDroid menyimpan preferensi, membuat akun lokal, menerapkan tema,
lalu menandai setup selesai. Setelah layar **Everything is ready /
Semuanya siap**, tekan **Enter Desktop / Masuk Desktop**.

### Catatan akun lokal

Akun PrismaDroid adalah akun lokal di perangkat, bukan akun cloud.
Password dan PIN diproses sebagai hash dengan salt; jangan bagikan
password atau PIN kepada orang lain.

## 3. Aktifkan Opsi Pengembang Android

Opsi Pengembang diperlukan untuk Wireless debugging dan aktivasi
Shizuku.

1.  Buka **Pengaturan Android**.
2.  Masuk ke **Tentang ponsel** (atau About phone).
3.  Temukan **Nomor bentukan / Build number**. Pada beberapa perangkat,
    lokasinya ada di Informasi perangkat lunak.
4.  Ketuk **Nomor bentukan** sebanyak 7 kali.
5.  Masukkan PIN/pola perangkat jika diminta.
6.  Kembali ke Pengaturan, buka **Sistem** (jika ada), lalu **Opsi
    Pengembang / Developer options**.

Jika Opsi Pengembang sudah aktif, tidak perlu mengetuk Build number
lagi.

## 4. Aktifkan Wireless debugging dan jalankan Shizuku

1.  Hubungkan ponsel ke Wi-Fi.
2.  Buka **Opsi Pengembang**.
3.  Aktifkan **Wireless debugging / Debugging nirkabel**.
4.  Konfirmasi dialog izin jika muncul.
5.  Buka aplikasi **Shizuku**.
6.  Pilih **Start via Wireless debugging / Mulai melalui debugging
    nirkabel**.
7.  Jika diminta pairing:
    -   Di halaman Wireless debugging Android, pilih **Pair device with
        pairing code / Pasangkan perangkat dengan kode pairing**.
    -   Catat kode pairing yang ditampilkan Android.
    -   Masukkan kode tersebut di notifikasi/dialog pairing Shizuku.
8.  Kembali ke Shizuku dan tunggu status **Shizuku is running / Shizuku
    sedang berjalan**.

**Penting:** Wireless debugging hanya untuk proses aktivasi. Matikan
setelah selesai jika tidak sedang dibutuhkan, terutama saat memakai
jaringan yang tidak dikenal. Jangan membagikan kode pairing.

## 5. Aktifkan floating windows di PrismaDroid

1.  Buka PrismaDroid.
2.  Masuk ke **Settings / Pengaturan**.
3.  Buka bagian **Power / Daya** (atau halaman pengaturan floating
    windows yang tersedia).
4.  Pilih **Floating windows / Jendela mengambang** atau buka
    **Activation Center / Pusat Aktivasi**.
5.  Ikuti wizard aktivasi:
    -   Install/update Shizuku jika diminta. PrismaDroid memerlukan
        Shizuku versi 11 atau lebih baru.
    -   Pastikan Shizuku berstatus running.
    -   Saat Shizuku meminta izin untuk PrismaDroid, pilih **Allow /
        Izinkan**.
    -   Lanjutkan ke langkah **Turn on freeform windows / Nyalakan
        jendela freeform**.
6.  Jika PrismaDroid menawarkan tombol **Turn on freeform windows**,
    tekan tombol itu. PrismaDroid akan mencoba mengatur dukungan
    freeform Android dan aktivitas yang dapat diubah ukurannya melalui
    Shizuku.
7.  Jika wizard menyatakan **Everything is ready / Floating windows are
    active**, tekan **Finish / Selesai**.
8.  **Restart ponsel satu kali** agar Android menerapkan pengaturan
    sistem.
9.  Setelah restart, buka Shizuku dan jalankan kembali melalui Wireless
    debugging. Android biasanya menghentikan layanan Shizuku saat
    perangkat reboot.
10. Buka PrismaDroid dan aktifkan toggle floating windows jika belum
    aktif.

## 6. Opsi Pengembang yang terkait floating windows

PrismaDroid dapat mencoba mengatur opsi freeform melalui Shizuku. Jika
aktivasi otomatis gagal atau aplikasi tetap terbuka fullscreen, periksa
opsi berikut secara manual di **Opsi Pengembang**:

-   **Enable freeform windows / Aktifkan jendela berformat bebas** ---
    aktifkan jika opsi ini tersedia.
-   **Force activities to be resizable / Paksa aktivitas dapat diubah
    ukurannya** atau opsi serupa --- aktifkan jika tersedia. Pada
    beberapa ROM, teksnya berbeda.

Jangan mengubah opsi developer lain tanpa memahami fungsinya. Nama dan
ketersediaan kedua opsi di atas berbeda antarperangkat; sebagian ROM
menyembunyikannya atau tidak mendukung freeform.

## 7. Pemeriksaan dan pemecahan masalah

### Shizuku tidak running

-   Pastikan Wi-Fi tersambung.
-   Pastikan Wireless debugging aktif.
-   Buka Shizuku dan jalankan **Start via Wireless debugging** lagi.
-   Pair ulang jika Android meminta kode baru.

### PrismaDroid tidak muncul di Shizuku atau tidak mendapat izin

-   Pastikan versi PrismaDroid yang terpasang memiliki Shizuku
    connector/provider.
-   Buka Shizuku → Authorized applications dan izinkan PrismaDroid jika
    terdaftar.
-   Kembali ke PrismaDroid Activation Center, lalu pilih **Re-check /
    Periksa ulang**.
-   Jika koneksi lama macet, gunakan **Reset connection / Reset
    koneksi** atau restart PrismaDroid jika tersedia.

### Floating windows masih fullscreen

-   Pastikan Android 10+.
-   Pastikan Shizuku running dan PrismaDroid sudah diizinkan.
-   Pastikan freeform windows dan resizable activities aktif.
-   Restart ponsel setelah mengubah opsi sistem.
-   Beberapa aplikasi atau ROM memang tidak mendukung mode freeform.

### Shizuku berhenti setelah restart

Ini normal untuk metode Wireless debugging. Jalankan kembali Shizuku
setelah setiap reboot.

## 8. Privasi dan keamanan

-   Jangan bagikan password akun lokal, PIN, pairing code, atau
    screenshot yang menampilkan kode sensitif.
-   Matikan Wireless debugging ketika tidak diperlukan.
-   Gunakan Shizuku hanya untuk aplikasi yang kamu percaya.
-   Opsi Pengembang memberi akses pengujian tambahan; jangan aktifkan
    pengaturan yang tidak diperlukan.

------------------------------------------------------------------------

**Dokumen wajib dibaca sebelum menggunakan akun lokal dan fitur floating
windows PrismaDroid.**
